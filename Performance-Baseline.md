# Performance Baseline

Baseline performance numbers captured from v2.3.7 (rev `dbfcb39`) running on a Raspberry Pi with PDA-8 Combo Pool/Spa panel. These are reference values for comparing against the rebased upstream codebase (see [#96](https://github.com/ballle98/AqualinkD/issues/96)).

## Test environment

| Parameter | Value |
|-----------|-------|
| **Version** | v2.3.7 (rev `dbfcb39`) |
| **Panel** | PDA-8 Combo Pool/Spa |
| **Device ID** | 0x60 |
| **Architecture** | arm64 |
| **Date** | 2026-07-06 |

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
