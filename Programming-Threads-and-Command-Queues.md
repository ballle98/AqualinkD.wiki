# Programming Threads and Command Queues

This page documents how AqualinkD coordinates client requests, protocol-programming threads, the RS485 serial loop, and the panel menu state. It also records the synchronization lessons learned while reapplying the legacy PDA and no-polling changes tracked by [#96](https://github.com/ballle98/AqualinkD/issues/96).

The most important rule is that three events that happen close together are not interchangeable:

1. an RS485 packet arrived;
2. a programming command was transmitted;
3. the panel completed the menu transition caused by that command.

Confusing these events creates timing-dependent failures such as [#99](https://github.com/ballle98/AqualinkD/issues/99).

## High-level architecture

The serial loop owns RS485 reads and writes. Web, MQTT, scheduler, and other request paths update intent and start a detached programming worker when a multi-step protocol operation is required. The worker never owns the bus; it queues commands and waits for state changes produced by packets processed in the serial loop.

```mermaid
flowchart LR
    Client[Web, MQTT, scheduler] --> Request[Request handling]
    Request --> Dispatch[aq_programmer dispatch]
    Dispatch --> Worker[Detached programming worker]
    Worker --> Active[Single active programming slot]
    Worker --> Command[Programming command state]
    Command --> Serial[RS485 serial loop]
    Serial --> Panel[Physical control panel]
    Panel --> Serial
    Serial --> Parser[Protocol packet and menu parsers]
    Parser --> Model[Shared aqualinkdata and PDA menu model]
    Parser --> PacketEvent[Packet condition broadcast]
    PacketEvent --> Worker
    Model --> Worker
    Model --> Client
```

This keeps time-sensitive acknowledgements in the serial loop while allowing slower menu navigation to be expressed as sequential worker code.

## Programming-thread lifecycle

`aq_programmer()` selects the best protocol implementation for an operation and creates a detached worker for operations that cannot complete synchronously. Examples include PDA device control, heater setpoints, freeze protection, and light programming.

AqualinkD permits only one programming worker to be active at a time. A newly created worker calls `waitForSingleThreadOrTerminate()`, waits for the active slot, records its thread and programming type, performs its protocol operation, and finally calls `cleanAndTerminateThread()`.

```mermaid
stateDiagram-v2
    [*] --> Created: aq_programmer
    Created --> WaitingForSlot: another worker is active
    Created --> Active: slot is free
    WaitingForSlot --> Active: lifecycle condition
    WaitingForSlot --> Failed: lifecycle timeout
    Active --> QueueingCommand
    QueueingCommand --> WaitingForPacket: command transmitted
    WaitingForPacket --> QueueingCommand: next menu action
    WaitingForPacket --> CleaningUp: operation complete or failed
    CleaningUp --> [*]: clear active slot and broadcast lifecycle condition
    Failed --> [*]
```

Workers are detached, so their control structure is owned by the worker and freed during cleanup. Every success and error path must clean up exactly once. Leaving the active thread ID set blocks later programming; clearing it too early allows two workers to manipulate the same menu.

## Keep the condition domains separate

The no-polling design uses separate state, mutexes, and condition variables for separate predicates.

| Domain | Predicate being protected | Signaled by | Waited on by |
|---|---|---|---|
| Packet progress | A relevant protocol packet or menu update has arrived | Packet-processing path | Active programming worker |
| Worker lifecycle | The single active programming slot became free | Worker cleanup | A queued programming worker |
| Command lifecycle | Command state moved between idle, queued, sending, and idle | Command queue and serial write path | `send_cmd()` and queue-empty waits |

```mermaid
flowchart TB
    PacketMutex[Packet mutex and condition] --> PacketPredicate[Packet or parsed-menu predicate]
    LifecycleMutex[Lifecycle mutex and condition] --> LifecyclePredicate[active thread ID is clear]
    CommandMutex[Command mutex and condition] --> CommandPredicate[command state is IDLE]
```

Reusing the packet condition for worker cleanup is unsafe: an unrelated packet can wake a thread waiting for the active slot. Likewise, a command being removed from a queue is not proof that its bytes were written to the bus.

Condition variables are notifications, not stored events. Correct waits always:

- protect the associated predicate with its mutex;
- test the predicate in a loop;
- tolerate spurious and unrelated wakeups;
- use a bounded deadline;
- distinguish whether the current packet may satisfy the wait or a strictly newer packet is required.

## Programming-command transmission

AllButton and PDA programming commands can only be returned at the appropriate point in the controller exchange, normally in an acknowledgement associated with a panel `STATUS` packet. A programming worker therefore cannot write a key whenever it wants.

### Polling or non-blocking queue behavior

In the polling implementation, `send_cmd()` waits for the previous slot to empty, stores the new key, and returns before the key is transmitted. The serial loop later receives `STATUS`, removes the key, and writes it in the acknowledgement.

```mermaid
sequenceDiagram
    participant W as Programming worker
    participant Q as Command slot
    participant S as Serial loop
    participant P as Panel
    W->>Q: queue KEY_SELECT
    Q-->>W: return immediately
    W->>W: begin waiting for menu response
    P->>S: STATUS
    S->>Q: pop KEY_SELECT
    S->>P: ACK plus KEY_SELECT
    S-->>W: packet condition broadcast
```

The `STATUS` in this sequence authorized transmission; it was not caused by `KEY_SELECT` and must not be treated as the resulting menu response.

### No-polling behavior

The original work in [#8](https://github.com/ballle98/AqualinkD/issues/8) replaced busy polling with condition-variable waits. The current reapplication models a programming command as `IDLE`, `QUEUED`, or `SENDING` and does not complete `send_cmd()` until the serial path confirms the write.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> QUEUED: send_cmd stores key
    QUEUED --> SENDING: STATUS selects key
    SENDING --> IDLE: serial write completes
    QUEUED --> IDLE: timeout cancels unsent key
```

```mermaid
sequenceDiagram
    participant W as Programming worker
    participant Q as Command state
    participant S as Serial loop
    participant P as Panel
    W->>Q: send_cmd KEY_SELECT
    W->>Q: wait while state is not IDLE
    P->>S: STATUS
    S->>Q: QUEUED to SENDING
    S->>P: ACK plus KEY_SELECT
    S->>Q: confirm write, SENDING to IDLE
    Q-->>W: command condition broadcast
    W->>W: begin waiting for menu response
    P->>S: CLEAR and menu packets
    S-->>W: packet condition broadcasts
```

Signaling after the actual serial write is important. Signaling when the key is merely popped allows the worker to race ahead of the write it depends on.

## PDA menu navigation

The PDA sends a menu as a sequence rather than as one atomic object. A typical transition contains `CLEAR`, multiple long text messages, and a final highlight or status packet. `pda_menu.c` incrementally updates the cached menu and derives a `pda_menu_type` from its current contents.

```mermaid
sequenceDiagram
    participant W as PDA programming worker
    participant S as Serial loop
    participant M as Cached PDA menu
    participant P as PDA panel
    W->>P: menu key through command queue
    P->>S: CLEAR
    S->>M: clear old menu
    S-->>W: packet event
    loop Menu lines
        P->>S: MSG_LONG
        S->>M: update one line
        S-->>W: packet event
    end
    P->>S: HIGHLIGHT or STATUS
    S->>M: finalize selection or status
    S-->>W: packet event
    W->>M: verify requested menu and selection
```

Several consequences follow:

- A menu type observed during construction can be `UNKNOWN` or `BUILDING_HOME`.
- A `STATUS` packet may appear before `CLEAR`; it may be the packet used to transmit the command.
- `HIGHLIGHTCHARS` can represent a flashing device state and may arrive before the normal highlight.
- A status-style screen may have no highlight, so a confirmed menu-type change on `STATUS` can be a valid completion.
- A stuck check is valid only after the transition wait has had a chance to observe the complete response.

## The command-transmit STATUS race

Issue [#99](https://github.com/ballle98/AqualinkD/issues/99) exposed an interaction between the polling command queue and PDA menu navigation.

```mermaid
sequenceDiagram
    participant W as PDA worker
    participant S as Serial loop
    participant P as Panel
    W->>S: queue ENTER for EQUIPMENT ON/OFF
    W->>W: waitForPDAnextMenu starts
    P->>S: STATUS
    S->>P: ACK plus ENTER
    S-->>W: wake for STATUS
    W->>W: incorrectly accept STATUS as transition complete
    W->>W: cached menu is still HOME, report stuck
    P->>S: CLEAR
    P->>S: EQUIPMENT menu lines
    Note over W: worker has already aborted
```

The robust behavior works with either command-queue implementation:

1. Require a new packet after queuing a menu command.
2. If that packet is `STATUS` and the detected menu did not change, treat it as an intermediate transmit opportunity.
3. Continue waiting for `CLEAR`, a completed highlight, or a confirmed status-menu change.
4. Only then compare the previous and current menu types for lack of progress.

## Hardware state versus optimistic UI state

`device_pre_state` gives clients immediate feedback by changing the in-memory LED state before the controller confirms a request. That is useful for direct commands, but it conflicts with an asynchronous PDA worker that uses the same LED state to decide whether to press Select.

```mermaid
sequenceDiagram
    participant C as Client request
    participant D as Shared device state
    participant W as PDA worker
    participant M as Equipment menu
    C->>D: optimistically set requested state
    C->>W: start asynchronous operation
    W->>M: find device row
    W->>D: compare requested state
    D-->>W: already equal due to pre-state
    W->>W: incorrectly skip Select
```

PDA operations must compare against panel-derived state. The 3.x fix suppresses optimistic pre-state for PDA menu programming so that the Equipment menu remains the source of truth.

## Practical debugging checklist

For timing-sensitive programming failures, enable protocol and programming debug logs and reconstruct the event order:

1. Find the client request and selected programming type.
2. Find when the worker acquired the active slot.
3. Identify every queued key and the packet on which it was transmitted.
4. Separate the transmit-triggering `STATUS` from packets caused by the key.
5. Follow `CLEAR`, menu-line updates, and highlight packets until the menu is complete.
6. Confirm whether cleanup happened before late response packets arrived.
7. Compare requested device state with the text shown in the Equipment menu.

Useful log patterns include:

```text
Starting programming thread
Queue send
RS SEND
waitForPDAnextMenu
Received PDA packet type
PDA Menu Line
stuck on
not changing state, is same
finished in
```

Do not infer causality from adjacent log lines alone. A packet that wakes a waiter may have been the trigger that transmitted the command rather than its response.

## Design rules for future changes

- Keep all RS485 writes in the serial-loop response path.
- Serialize menu-based programming through one active worker.
- Give packet progress, worker lifecycle, and command completion separate predicates and synchronization objects.
- Complete a command only after its serial write succeeds.
- Wait on state transitions, not queue-length polling or arbitrary sleeps.
- Use absolute deadlines so unrelated packets do not extend a timeout forever.
- Make “current packet is acceptable” versus “must observe a newer packet” explicit at each call site.
- Treat PDA menus as incrementally built snapshots.
- Do not use optimistic client state as proof of panel state.
- Make every detached-worker error path release the active slot and owned memory.

## Related work

- [#8: replace busy polling with pthread_cond_wait](https://github.com/ballle98/AqualinkD/issues/8)
- [#38: PDA Device On/Off cannot find Equipment Control](https://github.com/ballle98/AqualinkD/issues/38)
- [#96: rebase and consolidate fork changes](https://github.com/ballle98/AqualinkD/issues/96)
- [#97: finish removing programmer command-queue polling](https://github.com/ballle98/AqualinkD/issues/97)
- [#98: add wall-clock timeouts to remaining programmer waits](https://github.com/ballle98/AqualinkD/issues/98)
- [#99: command-transmit STATUS consumed as transition response](https://github.com/ballle98/AqualinkD/issues/99)
- [Performance Baseline](Performance-Baseline)
