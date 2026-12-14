# Backlog / overrun investigation (2026-12-10)

Static read of `develop` (b851f45b plus uncommitted edits) against 96c55f0 with lvkit. Nothing was run against the lock-in after you left.

## Measured before you left

| Build | AI blocks/s at 96 kS/s | Lag (AI t0 to stream) | Memory |
| --- | --- | --- | --- |
| 96c55f0 | 8.0 (40 per 5 s, 60 s run) | 0.21-0.26 s, flat | 1.1 GB, flat |
| develop (b851f45b) | ~0.7 | grows ~1 s per s (4 s to 27 s in 30 s) | climbing to 15 GB |

The lag column is the decisive test: flat means the chain keeps up, growing means a backlog.

## Root cause (confirmed by reading the code)

1. In 96c55f0, event [15] `setSampling` stored the request in the **DAQ class sampling field** (type `DAQ.Sampling--Cluster`). `Data: Process Sampling` then fed that field to DSP `Write Timing`, DAQmx `setTiming` and the Generator, and the DAQmx `Sampling` event [32] wrote the actual Fs/#s back into the same field. Everything read one field, so it always held the latest request's `Fs_Out` plus the actual Fs.
2. b06eba9f moved the request into the **state-machine cluster** (`Sampling`) instead. The DAQ class field now gets only Fs/#s from event [32]; **nothing writes its `Fs_Out` any more**. (`DAQ.getSampling.vi` only publishes the public event and returns the class unchanged, so it does not store anything.)
3. `Instrument.DAQ\support\DSP\Lockin.Engine.vi` calls DSP `Write Timing` **on every block**, fed from that DAQ class field. So every block it overwrote the DSP timing with the stale `Fs_Out`, undoing the correct value `Data: Process Sampling from DAQmx` had just written.
4. The stale value was 204789, the **default `Fs_Out`** baked into the sampling typedefs (it is in `DAQ.Sampling.Sampling--Cluster.ctl`, `Configuration--Cluster.ctl`, `PrivateEvents--DAQ.setSampling.ctl`, `PublicEvents--DAQ.getSampling.ctl`, the API `setSampling.vi`, `Handle Command.vi`, and others). `Fs_Out` 204789 > Fs 96000, so `Decimate DFD (Fs)` coerces the factor to 1 and the whole chain (`Lockin.Sample`, results, stream, `Dictionary to Chart`) runs at the full rate: about 12000 samples per key per block instead of about 1. That is the 100 ms per call in `Lockin.Sample`, the backlog, the 15 GB, and the overruns.

The two `setSampling` calls the UI makes at startup (first `Fs_out:204789`, then `Fs_out:8`) are the same default showing up: the first one is sent before the saved configuration is loaded.

## Fixes, in order

1. **One source for the DSP timing.** Either delete the per-block `Write Timing` in `support\DSP\Lockin.Engine.vi` (your Diagram Disable test; lvkit confirms the Enabled frame passes DSP and error through), or keep it and make `Data: Process Sampling from DAQmx` also bundle the merged sampling into the DAQ class field. I would do both: the DAQ class field becomes the single stored copy (written by [15] for `Fs_Out` and [32] for Fs/#s), and DSP is written only when it changes.
2. **Coerce `Fs_Out`** to `0 < Fs_Out <= actual Fs` before `Write Timing`, in both `Data: Process Sampling` and `Data: Process Sampling from DAQmx`. Reuse whatever `Coerce Timing` does so the rule stays in one place.
3. **Treat a missing `Fs_Out` as "keep current".** A JSON-RPC `setSampling` that sends only `Fs` and `#s` (my probe scripts did exactly that) is filled with the typedef default 204789 by `JSON to LVtype`. Either change the typedef default to 0 and treat 0 as "unchanged", or rely on fix 2's coercion. Same for the UI's first startup call.
4. **Apply `Fs_Out`-only changes without a DAQmx restart.** In event [15], if Fs and #s equal the current sampling, queue only a state that updates DSP (and the class field). This also removes most of the double restart seen in the trace (each `setSampling` restarted twice, ~0.6 s apart).
5. **Make the high-rate events lossy.** In `Instrument.DAQ\Process.vi` Edit Events, set "Limit maximum instances of this event in the event queue" to 1 on the DAQmx `Waveforms` event, so a slow chain drops stale blocks instead of queuing gigabytes and starving commands and the UI.

## What I could not settle

- **The overruns after you disabled the per-block write** (17:20, recovery gave up after 3 attempts). The DAQmx side did not change in b06eba9f apart from the 0 ms / 100 ms poll timeout (DAQmx `Process.vi`, `DAQmx.Write.vi`, `Sync.Config.vi` and `GetPrivateQueueConfig.vi` are structurally identical to 96c55f0), so the read loop was being starved by load elsewhere. Most likely that run was in the same LabVIEW session as the earlier 3.5-15 GB backlog, which may still have been draining. Retest after a full LabVIEW restart before changing anything else.
- **lvkit cannot show event-structure output tunnels**, so I could not verify that frame [15] wires its bundled state-machine cluster to the event structure's output. Your log showing `Fs_out:8` reaching `Write Timing` after the disable suggests it does.

## Debug code to remove before committing

- `DSP\Write Timing.vi`: Call Chain, `1D String Array to Delimited String`, `State History` (would run on every block if the per-block write comes back).
- `DSP\Resample.vi`: the `Configuration.Timing` indicator.
- Event [15]: the `setSampling: F:..` Format String and `State History` call, if you don't want to keep it.

## Retest

After a full LabVIEW restart, start at 96 kS/s with the DAQ UI closed and run the probe that measures rate and lag:

```powershell
Set-Location "C:\Users\patrick\AppData\Local\Temp\claude\ccd0f5d0953f0f0e\7cbd6392-77ca-405c-9296-ee85a18a2554\scratchpad\probe"; python -u rate.py
```

(It reads `fs.py` from the same folder, so run it from there. It does not start the lock-in; start it first.)

Pass: 40 `waveforms.ai` per 5 s and lag flat around 0.22 s, as on 96c55f0.
