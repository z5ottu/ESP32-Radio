# Vendored ESP_VS1053_Library

`lib/ESP_VS1053_Library` is a local copy of
[baldram/ESP_VS1053_Library](https://github.com/baldram/ESP_VS1053_Library) @ 1.1.4
(sha 25b4725), carried in the repo so that one patch survives a `pio pkg update`.
It is therefore no longer listed in `platformio.ini`'s `lib_deps` — PlatformIO's
library dependency finder picks up `lib/` automatically.

## The patch

`src/VS1053.h`, `await_data_request()`.

Upstream waits for the DREQ line with `yield()`. Under the Arduino core on ESP32
`yield()` is `taskYIELD()`, which only reschedules tasks of **equal or higher**
priority — it never runs the priority-0 IDLE task. Every function that ends in
`await_data_request()`:

* `writeRegister()`  → `setVolume()`, `setTone()`  — called from Spftask (prio 1)
* `sdi_send_fillers()` → `startSong()`, `stopSong()` — called from Playtask (prio 2)
* `sdi_send_buffer()` → `playChunk()`               — called from Playtask (prio 2)

thus busy-spins above IDLE0 for as long as DREQ stays low, and
`CONFIG_ESP_TASK_WDT_CHECK_IDLE_TASK_CPU0` aborts the chip after 5 seconds:

```
E (32102) task_wdt: Task watchdog got triggered. ... - IDLE0 (CPU 0)
E (32102) task_wdt: Tasks currently running:  CPU 0: Spftask
```

This is not a rare race. Once `QSIZ` is large enough to keep the queue full, the
VS1053's 2 kB FIFO stays saturated, DREQ is low nearly all the time, and Playtask
(prio 2) takes every DREQ-high window before Spftask (prio 1) can have one — so
a `setVolume()` from Spftask can spin forever.

The patch spins ~200 NOPs for latency and then calls `vTaskDelay(1)`, which does
let IDLE0 run. This mirrors `VS1053CLASS::await_data_request()`, the sketch's own
built-in driver in `src/Esp32_radio.ino`, which never had the problem.

Keep the spin count small. With a large spin budget two waiting tasks (Playtask and
Spftask) each burn about a millisecond before delaying one tick, and between them they
still eat every tick — IDLE0 starves anyway and the watchdog fires as before.

The patch alone is not sufficient: the playtask must also hold `SPIsem` (`claimSPI()`)
while feeding the chip, otherwise it monopolises DREQ and no other task's register
write can ever complete. See `playtask()` in `src/Esp32_radio.ino`.

## If you update the library

Re-apply the patch, or the watchdog reboots come back.
