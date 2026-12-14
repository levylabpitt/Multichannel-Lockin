# Issues #203 and #204 - data stream over a ZeroMQ XPUB socket (change spec)

Status: proposal; XPUB/SUB sandbox prototype in `src\XPUB` (`e4df92c2`). Read on `develop` at `67c0043d` (2026-11-19), updated 2026-11-24. #203 covers the socket, the publisher structure and the JSON topics (`results`, `state`); #204 adds the binary topics that carry waveform data (`waveforms.*`, `sweep.*`).

## Summary

Clients currently obtain data by polling REP commands (`getResults`, `getAI`); the framework macro `waitNewResults.vi` polls `getResults` every 50 ms and compares `Time Stamp`. This change adds a second socket that publishes each result as the DAQ engine produces it. The REP command socket, its commands and payloads are unchanged.

Benefits:

- Every buffer is delivered once, with a sequence number; gaps are detectable. Polling skips buffers silently.
- Latency is the event latency, not the poll interval plus a round trip.
- Data replies no longer occupy the REP socket, which serves one request at a time. Commands are not delayed by large `getAI` replies.
- Any number of subscribers share one serialization per buffer.
- A slow subscriber loses only its own messages; it cannot stall acquisition or the REP socket.
- Waveforms are sent as binary and read in Python with `numpy.frombuffer`.

## Current behavior

| Item | Location | Behavior |
| --- | --- | --- |
| Command server | `RemoteControl.ZMQ.lvclass:Open Server Connection.vi` | `ZMQ_REP` socket, port from `Instrument.Lockin\Overrides\Get SMO Port.vi` (29170) |
| Data events | `Instrument.DAQ\private\DAQ.getResults.vi`, `DAQ.getWaveforms.vi`, `DAQ.getSweepWaveforms.vi`, `DAQ.getDAQState.vi` | User events in `PublicEvents--Cluster`, generated with high priority |
| Event access | `Instrument.Lockin\API (Class)\Lockin.getDAQPublicEvents.vi` | Returns `PublicEvents--Cluster`; used by `Instrument.Lockin` and the UI |
| ZeroMQ binding | `<vi.lib>\addons\zeromq` | Has `ZMQ_XPUB` (`socket_type.ctl`), `ZMQ_SNDHWM`, `ZMQ_LINGER` (`socket_options.ctl`), `zmq_send_multi.vi`, `zmq_recv_multi.vi` |

## Socket

- Type `ZMQ_XPUB`, bound to `tcp://*:<stream port>`. Subscribers use `ZMQ_SUB`; XPUB behaves as PUB toward them and also delivers their subscribe and unsubscribe messages to the publisher.
- Subscription messages are one frame: byte `0x01` (subscribe) or `0x00` (unsubscribe) followed by the prefix. With the default `ZMQ_XPUB_VERBOSE` = 0, XPUB removes duplicates: a subscribe is delivered only for the first subscriber to a prefix, and an unsubscribe only when the last one leaves (including on disconnect). Each message is therefore a transition of that prefix between "no subscribers" and "at least one", and no counting is needed. `ZMQ_XPUB_VERBOSE` = 1 would deliver every subscribe but still only the last unsubscribe, which breaks counting; do not set it.
- Stream port: fixed at 29169, set with `XPUB\API\Write Port.vi` in `Instrument.Lockin\Overrides\enumerateStaticDependencies.vi`. It does not follow the command port, so a second lock-in instance on the same machine cannot bind it. Also reported by `getStreamInfo`.
- Options: `ZMQ_XPUB_VERBOSE` left at its default (0, as above), `ZMQ_XPUB_NODROP` left at its default (0), `ZMQ_SNDHWM` and `ZMQ_LINGER` as below.
- Context: the XPUB SMO creates its own context (`zmq_ctx_create`) and destroys it on stop. It calls only `zeromq.lvlib` (`<vi.lib>\addons\zeromq`) and shares no code with RemoteControl.ZMQ or `ZMQ.ContextManager`. The context manager exists for the REQ/REP client, which recreates sockets on every reconnect; the publisher has one socket for the life of the instrument, so a second context (one more ZMQ I/O thread) costs nothing that matters.

### Send high-water mark (`ZMQ_SNDHWM`)

- The default is 1000 messages per subscriber. At about 1.5 MB per `waveforms.*` message, one stalled subscriber could hold about 1.5 GB in the lock-in. Use a low value: **`ZMQ_SNDHWM` = 10**.
- The limit counts whole multipart messages, not bytes, and applies per subscriber connection. XPUB filters on the publisher side, so a subscriber's queue holds only messages whose topic matches one of its prefixes: a slow client subscribed to `waveforms` does not cause drops for a client subscribed only to `results`. A client that subscribes to both shares one limit across them.
- At the limit XPUB drops the message for that subscriber and `zmq_send_multi` returns without blocking (because `ZMQ_XPUB_NODROP` is 0). The subscriber sees a `seq` gap. This is the intended behavior and matches the lossy queue in front of the socket.
- Worst-case memory per subscriber is about `SNDHWM` x the largest message plus the OS socket buffers: about 15 MB with waveforms, and up to about 100 MB in the rare case that ten sweep messages are queued.
- Set it before `zmq_bind`; it applies to connections made after it is set.

### Linger (`ZMQ_LINGER`)

- The default (-1) makes `zmq_close` and then `zmq_ctx_destroy` wait until every queued message has been delivered. With multi-MB messages queued for a slow or vanished subscriber, stopping the instrument could hang. Use **`ZMQ_LINGER` = 0**: queued messages are discarded on close.
- Pass it to `zmq_socket.vi`'s `linger (ms)` input (or set it before close). Close the socket before destroying the context.

## Topics

| Topic | Issue | Source event | Rate | Payload |
| --- | --- | --- | --- | --- |
| `results` | #203 | `getResults` | Every buffer (about 13/s at Fs = 204789 S/s, 15753 samples) | JSON, same as the `getResults` reply |
| `state` | #203 | `getDAQState` | Each state change only; `getDAQState` also fires with an unchanged state, and those repeats are dropped. A new subscriber gets nothing until the next change, so it reads the current state with `getState` | JSON `{"state": "<state>"}` |
| `waveforms.ai` | #204 | `getWaveforms` | Every buffer, only while subscribed | Binary f64le |
| `waveforms.ao` | #204 | `getWaveforms` | Every buffer, only while subscribed | Binary f64le |
| `sweep.ao`, `sweep.ai`, `sweep.x`, `sweep.y` | #204 | `getSweepWaveforms` | End of each sweep, one message per group | Binary f64le |

All waveform data is sent as f64le; JSON is used only for scalars and status. A sweep is typically a few minutes at the output rate (up to about 100 S/s): 5 minutes and 44 channels is about 1.3 M values, roughly 10 MB as f64le and 25 MB as JSON, and converting that many values to JSON text would block the adapter loop for an estimated second or more per sweep.

Topic names become part of the public interface on release.

Topic and prefix are different roles, even when they are the same string. A **topic** is the label on a message: one of the fixed names in the table above, sent as the first frame. A **prefix** is the filter a client chooses when it subscribes, and it is what XPUB reports in its `0x01`/`0x00` messages; it can be any string. A message reaches a client when its topic starts with one of the client's prefixes. Most clients will subscribe with a full topic name, but a client that subscribes to `waveforms` receives both `waveforms.ai` and `waveforms.ao`, one that subscribes to `sweep` receives all four sweep topics, and one that subscribes to the empty string receives everything. In that `waveforms` case the prefix set holds `waveforms`, so `Is Subscribed.vi` asked about the topic `waveforms.ai` must test "starts with", not "equals". The publisher only ever sees prefixes, never which topics they cover, so it must not compare a prefix to a topic name for equality. In this document `waveforms.*` and `sweep.*` are shorthand for the topics that start with `waveforms.` and `sweep.`; they are not subscription syntax, and ZeroMQ has no wildcards.

## Message format

Each message is a ZeroMQ multipart message of three frames, sent with `zmq_send_multi.vi`. Frames are delivered atomically. Subscription filtering matches a prefix of the first frame only.

1. Topic (ASCII).
2. Header (JSON):
   ```json
   {"seq": 18342, "t0": "2026-11-19T15:02:11.482913Z", "schemaVersion": 1, "encoding": "json"}
   ```
   - `seq`: U64 per topic, counting the messages the adapter hands to `Publish.vi` on that topic, from 0 at publisher start (a buffer for `results` and `waveforms.*`, a state change for `state`, a sweep for `sweep.*`). A message dropped later (lossy queue or `SNDHWM`) shows as a gap; a reset to 0 indicates a restart.
   - `t0`: buffer timestamp, ISO 8601 UTC.
   - `encoding`: `json` or `f64le`.
   - Binary payloads add `channels`, `samples` (per channel) and `dt`. `channels` is an array with one object per payload row, in row order, so `len(channels)` is the row count. Each object holds the lock-in channel numbers that identify that row, read from the waveform's channel attributes: `ao` (`Get Waveform AO Channel.vi`), `ai` (`Get Waveform AI Channel.vi`) and `ref` (`Get Waveform Reference Channel.vi`). A key is present only if the waveform carries that attribute. Examples: `"channels":[{"ao":1},{"ao":2}]` for `waveforms.ao`, `"channels":[{"ai":1},{"ai":2}]` for `waveforms.ai`, and `"channels":[{"ai":1,"ref":1},{"ai":1,"ref":2}]` for `sweep.x` and `sweep.y`. These are the 1-based numbers clients use in `setAO` and `getAOwfm`, not row indices, so they stay correct when a group holds only some channels (X and Y hold only the configured AI/reference pairs). The AO and AI attributes are set in `DAQmx\Sync.Acquire.vi`; the mixer sets `ai` and `ref` on X and Y.
3. Payload: JSON text, or for `f64le` little-endian float64, channel-major (`channels` x `samples`).

## LabVIEW structure

```
DAQ SMO --public events--> lock-in adapter loop --Publish.vi (lossy queue)--> XPUB SMO --> socket
                                   ^                                              |
                                   +--------- Is Subscribed.vi (prefixes) --------+
```

The publisher is not placed in `Instrument.Lockin\Process.vi`, where serialization would delay command handling, nor in the RemoteControl SMO, where publishing and command handling would block each other. Each ZeroMQ socket is owned by one loop.

### XPUB SMO (generic)

`XPUB.lvclass`, a child of SMO. No lock-in types. Built in this repo (`src\XPUB`); moved to the framework once proven.

- Input: a fixed-size queue (about 8 elements) of `Publish.Message--Cluster {topic: String, header: String, payload: String}`. The payload string holds JSON text or raw bytes. `Publish.vi` calls Lossy Enqueue Element, so an overloaded publisher drops the oldest message rather than growing memory. A sweep message can be evicted this way only if 8 newer messages arrive before it is sent; at about 40 messages/s with waveforms subscribed and a few ms per send, that should not happen, but it is not ruled out.
- Loop: dequeue with a 10 ms timeout and send the three frames; then read pending subscription messages without blocking: on `0x01` add the prefix to the set of subscribed prefixes, on `0x00` remove it.
- The set of subscribed prefixes is held in a DVR. `Is Subscribed.vi` takes a topic and returns True if any subscribed prefix is a prefix of it. The empty prefix (a client subscribed to everything) matches every topic, including waveforms. Optionally, a public event `{prefix, subscribed: Boolean}` is fired on each change.
- Started from `Instrument.Lockin\Overrides\onStart.vi` before the adapter loop, and stopped after it, so `Publish.vi` is never called on a released queue.

#### Class layout

| Item | Contents |
| --- | --- |
| Private data | Port (or endpoint), `SNDHWM`, queue size; publish queue refnum; DVR of the subscribed prefixes, held in a native LabVIEW set of strings (the Set data type, new in LabVIEW 2019). `Is Subscribed.vi` loops over the set and returns True when any element is a prefix of the topic; an exact `Set Contains Element?` lookup is not enough. |
| Created in `onCreated.vi`, released in `onDestroy.vi` | Publish queue and prefix DVR, so `Publish.vi` and `Is Subscribed.vi` are valid whenever the object exists, also before start and after stop |
| Public events (`CreatePublicEvents.vi` / `DestroyPublicEvents.vi`) | Optional `Subscription Changed {prefix: String, subscribed: Boolean}` |
| Owned by the `Process.vi` loop only (shift register, not private data) | Context and socket |
| API | `Write Port.vi` (before start), `Publish.vi`, `Is Subscribed.vi`, `Get Subscriptions.vi` (list of subscribed prefixes, for debugging; `getStreamInfo`'s topic list comes from the lock-in, not from this), `GetPublicEvents.vi` |

#### `Process.vi` states

Same JKI SMO template as `Generator\Process.vi`. States that the template provides unchanged (`Initialize Core Data`, `Error Handler`, `Process: Sync`, `Events: Register` / `Unregister`, the `UI:` states) are not listed.

| State | Does | Next |
| --- | --- | --- |
| `Macro: Initialize` | | `Data: Initialize`, `Initialize Core Data`, `Events: Register`, `Process: Sync` |
| `Data: Initialize` | `zmq_ctx_create`; `zmq_socket` (`ZMQ_XPUB`, `linger (ms)` = 0); `zmq_setsocketopt` `ZMQ_SNDHWM` = 10; `zmq_bind` `tcp://*:<port>`. Context and socket go into the loop's shift register. | On error, `Error Handler` (see below) |
| `""` (idle) | Event structure. Timeout 0 while the socket is open, -1 otherwise. The Timeout case queues `XPUB: Service`. Timeout 0 does not spin: the loop waits in `XPUB: Service`'s blocking dequeue instead of in the event structure. Do not swap it for event timeout 10 with dequeue timeout 0, which would send at most one message per 10 ms (about 100 per second, less than one DAQ buffer's worth of topics at high buffer rates) and add up to 10 ms of latency. | |
| `XPUB: Service` | Dequeue Element with a 10 ms timeout. If an element arrived, `zmq_send_multi` with `[topic, header, payload]`. Then `XPUB: Read Subscriptions`. The 10 ms wait paces the loop when idle and bounds the latency of the stop event. | `XPUB: Read Subscriptions` |
| `XPUB: Read Subscriptions` | Inner loop: `zmq_recv` with `no block?` = True until `timeout?` = True or an error (OR both into the stop terminal). Use `data` only on iterations where `timeout?` = False. First byte `0x01`: add the rest to the prefix set; `0x00`: remove it; anything else: ignore. Fire `Subscription Changed` per change. | idle |
| Stop event | | `Macro: Exit` |
| Abort event | | `Data: Cleanup`, `Exit`. The Generator template goes straight to `Exit`; here the socket must still be closed, or the port stays bound until LabVIEW quits and the next start fails to bind. |
| `Macro: Exit` | | `Data: Cleanup`, `Events: Unregister`, `Process: Sync`, `Exit` |
| `Data: Cleanup` | `zmq_close` (returns at once with linger 0), then `zmq_ctx_destroy`. Flush the publish queue. Clear the prefix set, so `Is Subscribed.vi` returns False after stop. Skip the ZMQ calls if the socket was never opened. | |

Error handling:

- `Data: Initialize` fails mainly when the port is in use (a second instance, or a socket left bound after an abort). The error is reported through the SMO; the instrument keeps running without a stream. `getStreamInfo` should then say that the stream is unavailable.
- A send or receive error in `XPUB: Service` is reported and the loop continues; it does not stop the instrument.

### Lock-in adapter loop

A helper loop started from `onStart.vi` after the XPUB SMO. It registers for the DAQ public events and performs all serialization.

- Each event case returns immediately if `Is Subscribed.vi` is False; otherwise it builds the header and payload and calls `Publish.vi`.
- JSON payloads are serialized with JSONtext.
- `seq` is maintained here, per topic.

### Waveform handling (#204)

- Payload: the `Y` arrays of one group (AI, AO, or one sweep group) as one 2D DBL array, Flatten To String with byte order little-endian and "prepend array or string size" False. All channels in a group must have the same number of samples.
- Measured on a 16 x 100000 array in steady state: building the 2D array about 4.7 ms, flatten about 3.7 ms, together about 1 ms per 1.5 MB buffer. Single-shot timings are 2-3 times higher because of first-touch allocation.
- The `getWaveforms` event case is limited to 1 queued instance. The `getSweepWaveforms` case is not limited; sweeps are never dropped by the adapter.
- `sweep.*` topics are serialized whenever subscribed; the registration discussion below applies only to `waveforms.*`.
- The adapter stays registered for `getWaveforms` and skips serialization when unsubscribed. If profiling shows that the idle registration copies event data, register and unregister on the XPUB SMO's subscription-change event instead. That event carries a prefix, not a topic: on each event, call `Is Subscribed.vi` for `waveforms.ai` and `waveforms.ao` rather than comparing the event's prefix to those names (a client subscribed to `waveforms` or to everything sends neither name).
- Fallback if XPUB subscription frames are not usable: a REP command `setStream {"waveforms": true|false}`. It is global across clients.

## New REP commands

| Command | Issue | Request | Response |
| --- | --- | --- | --- |
| `getStreamInfo` | #203 | none | `{"port": 29169, "topics": [...], "schemaVersion": 1}` |
| `setStream` | #204, fallback only | `{"waveforms": true}` | none |

Each needs a frame in `Get SMO HELP.vi`.

## Client usage

A client that needs a consistent view subscribes first, then reads current state over REP, then discards stream messages with `t0` older than the snapshot. Configuration is not streamed.

```python
import json, zmq, numpy as np

sub = zmq.Context().socket(zmq.SUB)
sub.connect("tcp://localhost:29169")
sub.setsockopt_string(zmq.SUBSCRIBE, "results")
sub.setsockopt_string(zmq.SUBSCRIBE, "waveforms.ai")

last = {}
while True:
    topic, header, payload = sub.recv_multipart()
    h = json.loads(header)
    t = topic.decode()
    if t in last and h["seq"] != last[t] + 1:
        print(f"{t}: missed {h['seq'] - last[t] - 1}")
    last[t] = h["seq"]
    if h["encoding"] == "f64le":
        data = np.frombuffer(payload, "<f8").reshape(len(h["channels"]), h["samples"])
    else:
        data = json.loads(payload)
```

## Estimated cost

Estimates from data sizes at Fs = 204789 S/s, 15753 samples per buffer, 12 AI channels; the f64le encode figure is from a sandbox benchmark. To be measured (Profile Performance and Memory) as part of each issue.

| Stream | Data rate | CPU | Memory |
| --- | --- | --- | --- |
| `results` | 10-20 KB per buffer, about 0.2 MB/s | One JSON serialization per buffer (a few ms); less than one client polling `getResults` at 20 Hz | About 0.2 MB per subscriber at HWM 10 |
| `state` | Small | Negligible | Negligible |
| `sweep.*` | About 10 MB per sweep (5 min at 100 S/s, 44 channels), once every few minutes | About 10 ms per sweep | One sweep per subscriber in the send queue |
| Waveforms, no subscriber | 0 | None beyond a possible event data copy (see above) | None |
| Waveforms, subscribed | About 1.5 MB per buffer, 20 MB/s per direction | About 1 ms per buffer (2D array + flatten), about 1.3% of a core per direction | About 15 MB per subscriber at HWM 10; network 160 Mb/s per remote subscriber |

## Test plan

#203:

1. Prototype: `zmq_recv` on the XPUB socket returns `0x01` + prefix when the first SUB subscribes and `0x00` + prefix when the last one unsubscribes or disconnects.
2. A Python subscriber to `results` receives consecutive `seq` values for 10 minutes with no gaps at default sampling.
3. REP command latency (`getStatus`) is unchanged with the publisher running.
4. Stopping and restarting the instrument closes and rebinds the stream port without error, also after an Abort and with a subscriber still connected.
5. With the stream port already in use, the instrument starts, reports the bind error, and `getStreamInfo` reports the stream as unavailable.

#204:

1. With no `waveforms.*` subscriber, CPU and memory match the #203 baseline.
2. With a subscriber, the decoded `waveforms.ai` array equals the `getAI` reply for the same buffer.
3. A subscriber that stops reading causes `seq` gaps but no growth in lock-in memory.
4. After a sweep, each decoded `sweep.*` array equals the matching group of the `getSweepResults` reply.

## Open questions

- Results payload shape: keep the `getResults` form (list of `{key, value}`) or use a JSON object. Decide before release.
- Format of `Time Stamp` inside the JSON payload as written by JSONtext.
- How the adapter loop is launched and stopped: an asynchronous call from `onStart.vi` with a stop notifier, or a second small SMO. It must stop before the XPUB SMO.
- Where the topic list for `getStreamInfo` lives. The XPUB SMO is generic and does not know the topics, so the list belongs to the lock-in (a constant next to the adapter), and the `getStreamInfo` reply adds a field for whether the stream is running.
