# Full BLE Control of ProForm/NordicTrack Treadmills

## Device Tested
- **Model:** ProForm Carbon TL (PFTL59722c)
- **Firmware:** 0.1.06122017.0908
- **OS:** Windows 11 / Python 3.11
- **Library:** ifit (this library) + bleak

---

## Summary

Full remote control of a ProForm Sport 6.0 treadmill has been achieved including **start from standstill, speed control, incline control, pause, resume, and stop** — all via BLE without physical console interaction.

This document details the findings, deviations from existing documentation, and a working reference implementation.

---

## ⚠️ Deviations from Existing Documentation

### Mode Values Are Incorrect in Current Docs

The current USER_GUIDE.md documents:
```
Mode=1  # Start treadmill
Mode=0  # Stop treadmill
```

**This is incorrect.** Testing on real hardware confirms the actual mode values are:

| Value | Meaning |
|-------|---------|
| 1 | Idle |
| 2 | Running / Active |
| 3 | Paused |
| 4 | Summary / Cooldown |

**Mode 0 does not exist** in the protocol and will be rejected by the treadmill.

### Stop Requires a Sequence — Not a Single Command

The current docs suggest `Mode=0` stops the treadmill. In reality a clean stop requires three transitions in sequence:

```python
await client.write_characteristics({'Mode': 3})  # Pause
await asyncio.sleep(1)
await client.write_characteristics({'Mode': 4})  # Summary
await asyncio.sleep(1)
await client.write_characteristics({'Mode': 1})  # Idle
```

Sending only a single mode write to stop will not work correctly.

### Shell Script Example Is Broken

The interval training shell script example in USER_GUIDE.md uses incorrect mode values and will not work. Each `ifit set` call also opens a fresh BLE connection which is unreliable for mid-session control. See the Python implementation below for a working approach.

---

## Key Findings

### 1. Use `write_characteristics()` for Mode — Not Raw Packets

Mode changes **must** go through the library's `write_characteristics()` method, which uses the `WRITE_AND_READ` (0x02) command protocol.

Sending raw `ff0d` mode packets directly to the BLE characteristic causes the treadmill to **immediately drop the connection**. This is consistent and deliberate.

```python
# ✅ Works
await client.write_characteristics({'Mode': 2})  # Start

# ❌ Causes immediate disconnect
await client._client.write_gatt_char(WRITE_CHAR, bytes.fromhex("ff0d..."), response=False)
```

### 2. Belt Always Starts at 2 kph

Regardless of the speed command sent, the treadmill firmware always spins the belt up to 2 kph first. This is a hardcoded safety floor. To reach a higher speed, send `set_speed()` after the belt has started and settled.

Sending `set_speed()` before `write_characteristics({'Mode': 2})` is redundant — the treadmill acknowledges it (beeps) but ignores it and starts at 2 kph anyway.

### 3. Connection Keepalive Is Required

When the connection sits idle (e.g. waiting for user input), the BLE connection will time out. Use `start_watch()` to maintain the connection via background polling:

```python
await client.start_watch(interval=3.0)
```

Without this, commands will fail after a short idle period.

### 4. BLE Disconnect on Motor State Changes

The treadmill triggers a BLE services-changed event when the motor starts or stops, which causes bleak to report a disconnect. This is not a true connection failure — it is the treadmill reconfiguring its BLE services as the motor state changes. The connection recovers normally.

### 5. Speed and Incline Work Without an Active Workout

`set_speed()` and `set_incline()` are accepted and acknowledged by the treadmill (console beeps) even when no workout session is active. Mode writes require the belt to be in an active session.

### 6. Readable Session Data

The following characteristics return live data during a workout and were confirmed working on real hardware:

| Characteristic | Description | Unit | Notes |
|---------------|-------------|------|-------|
| `CurrentKph` | Actual belt speed | kph | Varies ±0.1-0.2 from commanded speed |
| `CurrentIncline` | Actual incline | % | |
| `CurrentDistance` | Distance covered | metres | |
| `CurrentTime` | Elapsed workout time | seconds | |
| `CurrentCalories` | Calories burned | kcal | |
| `PausedTime` | Time spent paused | seconds | |
| `Mode` | Current machine state | 1/2/3/4 | |

Note: Reported speed (`CurrentKph`) varies slightly from commanded speed (~±0.1–0.2 kph). The treadmill uses open-loop motor control (lookup table), with the speed sensor used for display only.

### 7. Persistent Connection Is Essential for Interval Training

Each `ifit set` CLI call opens a fresh BLE connection. For interval training with frequent speed changes, a persistent Python connection is far more reliable. See the reference implementation below.

---

## Working Reference Implementation

```python
import asyncio
from ifit.client import IFitBleClient

MAC  = 'XX:XX:XX:XX:XX:XX'   # Your treadmill MAC
CODE = 'your_activation_code' # From: ifit activate <MAC>

SETTLE_TIME = 3.0  # Seconds to let belt reach 2kph before ramping

class Treadmill:
    def __init__(self):
        self.client = IFitBleClient(MAC, CODE)

    async def connect(self):
        await self.client.connect()
        await self.client.start_watch(interval=3.0)  # Required keepalive
        print('Connected!')

    async def disconnect(self):
        try:
            await self.client.stop_watch()
        except:
            pass
        await self.client.disconnect()

    async def start(self, kph=2.0):
        """Start belt. Always spins up at 2kph regardless of kph value."""
        print('Starting belt...')
        await self.client.write_characteristics({'Mode': 2})
        if kph > 2.0:
            await asyncio.sleep(SETTLE_TIME)
            await self.set_speed(kph)

    async def pause(self):
        """Pause belt."""
        print('Pausing...')
        await self.client.write_characteristics({'Mode': 3})

    async def resume(self, kph=2.0):
        """Resume belt. Always resumes at 2kph, ramps to kph if higher."""
        print('Resuming...')
        await self.client.write_characteristics({'Mode': 2})
        if kph > 2.0:
            await asyncio.sleep(SETTLE_TIME)
            await self.set_speed(kph)

    async def stop(self):
        """Full stop sequence: pause -> summary -> idle."""
        print('Stopping...')
        await self.client.write_characteristics({'Mode': 3})
        await asyncio.sleep(1)
        await self.client.write_characteristics({'Mode': 4})
        await asyncio.sleep(1)
        await self.client.write_characteristics({'Mode': 1})

    async def set_speed(self, kph):
        """Set belt speed in kph."""
        await self.client.set_speed(kph)

    async def set_incline(self, percent):
        """Set incline in percent."""
        await self.client.set_incline(percent)

    async def get_status(self):
        """Read current session data."""
        return await self.client.read_characteristics([
            'CurrentKph', 'CurrentIncline', 'CurrentDistance',
            'CurrentTime', 'CurrentCalories', 'Mode', 'PausedTime'
        ])


async def main():
    t = Treadmill()
    await t.connect()

    await t.start(6.0)       # Start and ramp to 6 kph after settling
    await asyncio.sleep(10)

    await t.set_speed(10.0)  # Change speed mid-session
    await asyncio.sleep(10)

    await t.pause()
    await asyncio.sleep(5)

    await t.resume(8.0)      # Resume and ramp to 8 kph
    await asyncio.sleep(10)

    await t.stop()
    await asyncio.sleep(3)

    await t.disconnect()


if __name__ == '__main__':
    asyncio.run(main())
```

---

## Interval Training Example

A working interval session using a persistent connection:

```python
async def interval_session(t: Treadmill):
    # Warmup - 5 minutes at 6kph
    print('Warmup...')
    await t.start(6.0)
    await asyncio.sleep(300)

    # 5x intervals: hard effort then recovery
    for i in range(5):
        print(f'Interval {i+1}/5 - Hard effort')
        await t.set_speed(14.0)
        await asyncio.sleep(60)

        print(f'Interval {i+1}/5 - Recovery')
        await t.set_speed(6.0)
        await asyncio.sleep(120)

    # Cooldown - 5 minutes at 5kph
    print('Cooldown...')
    await t.set_speed(5.0)
    await asyncio.sleep(300)

    await t.stop()
```

---

## Getting Your Activation Code

```bash
pip install ifit
ifit scan                   # Find your treadmill MAC
ifit activate <MAC>         # Auto-discovers activation code
```

---

## What Did Not Work

- **Raw `ff0d` mode packets** — treadmill disconnects immediately
- **Raw `ff10` primer packets** — no effect on mode write acceptance
- **Session init triplet (`3a → 6e → 3a`)** — not required when using the library
- **`Mode=0`** — does not exist, treadmill rejects it
- **Single `ifit set` command for stop** — requires the 3→4→1 sequence

---

## Unknown / Unexplored

- **X1–X7 characteristics** — writable, purpose unknown
- **Pulse/HR characteristic** — readable but returned no useful data on the test device (no HR sensor attached)

---

## Environment

```
Python:  3.11
bleak:   latest
ifit:    latest
OS:      Windows 11
```
