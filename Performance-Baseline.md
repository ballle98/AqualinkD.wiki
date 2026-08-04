# Performance Baseline

Performance measurements for the PDA programming path on a Raspberry Pi and
the same live control panel. The original July 2026 v2.3.7 sample is retained
below, followed by comparable August 2026 measurements from
[`aqualinkd-validator`](https://github.com/ballle98/aqualinkd-validator).
These are reference values for the 3.1.x rebase tracked by
[`ballle98/AqualinkD#96`](https://github.com/ballle98/AqualinkD/issues/96).

## Test environment

| Parameter | Value |
|-----------|-------|
| **Versions** | ballle98 v2.3.7 (`dbfcb39`), upstream v3.1.0 (`7416dc6`), merge 3.1.x (`a928035`) |
| **Physical panel** | PDA-PS6 Combo, firmware PDA 7.1.0 |
| **Configured type** | PDA-8 Combo Pool/Spa on v2.3.7; PDA-6 Combo (Pool & Spa) on 3.x |
| **Device ID** | 0x60 |
| **Architecture** | arm64 |
| **Operating system** | Raspberry Pi OS / Debian 13 (trixie), kernel 6.18.34+rpt-rpi-v8 |
| **Dates** | Original sample: 2026-07-06; validator comparison: 2026-08-04 |

## Validator comparison

The validator ran `pda-live-awake` with `pda_sleep_mode = no` and
`pda-live-sleep` with `pda_sleep_mode = yes` in separate AqualinkD processes.
`Programmer` is the time from the `Init PDA` task becoming active until its
completion log. `Activation` is the preceding wait for the task to become
active after the panel probe. `Total` is their sum. Programmer time is the
best cross-version measure because probe and activation latency depend on the
panel's state after the preceding process exits.

### Cold PDA initialization

| Build | Awake activation | Awake programmer | Awake total | Sleep activation | Sleep programmer | Sleep total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ballle98 v2.3.7 (`dbfcb39`) | 1.804 sec | **17.814 sec** | 19.618 sec | 3.003 sec | **17.839 sec** | 20.842 sec |
| upstream v3.1.0 (`7416dc6`) | 0.608 sec | **18.042 sec** | 18.650 sec | 3.140 sec | **18.165 sec** | 21.305 sec |
| merge before fix (`5321cef`) | 0.816 sec | **23.570 sec** | 24.385 sec | 3.045 sec | **23.641 sec** | 26.686 sec |
| merge fixed (`a928035`) | 0.681 sec | **17.360 sec** | 18.041 sec | 2.917 sec | **17.344 sec** | 20.261 sec |

The pre-fix merge was 32.3% slower than v2.3.7 in both modes. Its final
Freeze Protect-to-Home unwind consumed four additional PDA command
opportunities and approximately 5.0 seconds. Removing that unnecessary
navigation, as documented in
[`ballle98/AqualinkD#105`](https://github.com/ballle98/AqualinkD/issues/105),
reduced programmer time by 26.3% awake and 26.6% in sleep mode. The fixed
merge is 2.5% faster than the v2.3.7 awake baseline and 2.8% faster than its
sleep baseline.

Upstream v3.1.0 appears close to v2.3.7 because it returns Home but does not
perform the full equipment scan. The merge performs the scan; after the fix,
it no longer pays for a redundant return Home as well.

### Natural sleep/wake cycle

| Build | Time asleep | Status refresh after wake | Awake after refresh | Full cycle | Awake / sleep duty cycle |
| --- | ---: | ---: | ---: | ---: | ---: |
| ballle98 v2.3.7 (`dbfcb39`) | 30.307 sec | 5.689 sec | 0.303 sec | 36.299 sec | 16.5% / 83.5% |
| upstream v3.1.0 (`7416dc6`) | 13.631 sec | 5.526 sec | 51.879 sec | 71.036 sec | 80.8% / 19.2% |
| merge before fix (`5321cef`) | 31.407 sec | 5.519 sec | 0.360 sec | 37.286 sec | 15.8% / 84.2% |
| merge fixed (`a928035`) | 30.087 sec | 5.512 sec | 0.362 sec | 35.961 sec | 16.3% / 83.7% |

The fixed merge's wake status refresh and duty cycle are consistent with
v2.3.7. The upstream v3.1.0 run spent another 51.879 seconds awake after its
status refresh, so its observed duty cycle is not equivalent to the legacy or
merge behavior even though its refresh itself took a similar 5.526 seconds.

### Live-suite operation durations

These are end-to-end validator case durations, including every programmer
operation and API-state convergence in the case. They are useful regression
indicators but vary with the PDA's starting menu and should not be treated as
isolated single-command latency.

| Build | Filter pump after init | Pool-heater controls | Filter pump from sleep |
| --- | ---: | ---: | ---: |
| ballle98 v2.3.7 (`dbfcb39`) | 10.213 sec | 14.187 sec | 4.273 sec |
| upstream v3.1.0 (`7416dc6`) | 7.312 sec | 25.190 sec | 3.581 sec |
| merge before fix (`5321cef`) | 3.541 sec | 24.790 sec | 1.335 sec |
| merge fixed (`a928035`) | 9.905 sec | 25.029 sec | 1.344 sec |

The Equipment Status reconciliation case is excluded from performance
comparison because all four tested builds exposed functional failures rather
than completing the same workload. The fixed merge completed a full
multi-page loop in 74.868 seconds but omitted `Pool_Heater`; cleanup time then
dominated the case. Treat that as correctness evidence, not a timing result.

## Original v2.3.7 log sample

The following measurements came from a single v2.3.7 debug log on 2026-07-06.
They remain useful historical context, but the validator tables above are the
controlled cross-version baseline.

## Programming thread durations

Measured via `grep "finished in" aqualinkd-debug.log`. Times are wall-clock from thread start to completion.

### Init PDA

| Thread | Duration |
|--------|----------|
| Init PDA | 17.885 sec |

### PDA init after wake

| Thread | Duration |
|--------|----------|
| PDA init after wake | 5.615 sec |

### Switch PDA device on/off

| Run | Duration |
|-----|----------|
| 1 | 1.176 sec |
| 2 | 0.212 sec |
| 3 | 0.394 sec |
| 4 | 0.140 sec |
| 5 | 1.414 sec |
| 6 | 5.951 sec |

Summary: median ~0.8 sec, range 0.140–5.951 sec. The 5.951 sec outlier likely indicates a menu navigation retry.

### Set Spa heater setpoint

| Run | Duration |
|-----|----------|
| 1 | 6.727 sec |
| 2 | 5.592 sec |

Summary: ~6 sec average.

## Observations

- **PDA sleep suppression**: When a websocket client is connected, the PDA sleep check fires every ~140 ms, logging `"PDA can't sleep as websocket is active"` at DEBUG level. This is expected behavior but generates significant log noise at debug verbosity.
- **Init PDA** takes ~18 sec on cold start. This is dominated by panel menu enumeration.
- **PDA init after wake** is much faster (~5.6 sec) since it only re-syncs device states.
- **Device on/off** is typically sub-second but can spike to ~6 sec when menu navigation hits retries.
- **Heater setpoint** programming consistently takes ~6 sec due to multi-step menu navigation.

## Raw log header

```
16:28:39.284 Notice:  AqualinkD: Aqualink Daemon v2.3.7 (rev dbfcb39)
16:28:39.284 Notice:  AqualinkD: Panel set to PDA-8 Combo Pool/Spa
16:28:39.284 Notice:  AqualinkD: Config log_level         = 7
16:28:39.284 Notice:  AqualinkD: Config device_id         = 0x60
16:28:39.284 Notice:  AqualinkD: Config rssa_device_id    = 0x00
16:28:39.284 Notice:  AqualinkD: Config extra_device_id   = 0x00
16:28:39.284 Notice:  AqualinkD: Config extra_device_prog = NO
16:28:39.284 Notice:  AqualinkD: Config serial_port       = /dev/ttyUSB0
16:28:39.284 Notice:  AqualinkD: Config socket_port       = 8080
16:28:39.284 Notice:  AqualinkD: Config web_directory     = /var/www/aqualinkd/
```

## Raw timing data

```
16:28:57.830 Debug:   Panl&Prog: Thread 17,0x55be64e4d0 (Init PDA) finished in 17.885 sec
16:29:18.717 Debug:   Panl&Prog: Thread 18,0x55be64e340 (PDA init after wake) finished in 5.615 sec
16:29:19.893 Debug:   Panl&Prog: Thread 12,0x7f94002660 (Switch PDA device on/off) finished in 1.176 sec
16:29:22.759 Debug:   Panl&Prog: Thread 12,0x7f94005b20 (Switch PDA device on/off) finished in 0.212 sec
16:29:23.629 Debug:   Panl&Prog: Thread 12,0x7f94008df0 (Switch PDA device on/off) finished in 0.394 sec
16:29:34.433 Debug:   Panl&Prog: Thread 12,0x7f94009770 (Switch PDA device on/off) finished in 0.140 sec
16:29:47.616 Debug:   Panl&Prog: Thread 12,0x7f9400a920 (Switch PDA device on/off) finished in 1.414 sec
16:29:54.344 Debug:   Panl&Prog: Thread 4,0x55be64e340 (Set Spa heater setpoint) finished in 6.727 sec
16:30:25.323 Debug:   Panl&Prog: Thread 12,0x7f94003590 (Switch PDA device on/off) finished in 5.951 sec
16:30:39.324 Debug:   Panl&Prog: Thread 4,0x55be64e340 (Set Spa heater setpoint) finished in 5.592 sec
```
