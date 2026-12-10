# Boswell

**An open wearable that listens, transcribes, knows who is speaking, and acts on what it hears.**

Transcription and conversation review run locally by default. See
[Privacy and consent](#privacy-and-consent) for what gets shared if you choose
a hosted service.

**You do not have to build the hardware.** An [Omi](https://github.com/BasedHardware/omi)
CV 1 works as a Boswell recorder on its own — pair it on the Device page and
it records into the same archive, with the same transcription, the same
speaker identity and the same search. See
[Using an Omi](#using-an-omi-as-a-recorder). What this project builds is a
recorder you can also make yourself; it is not a thing you must make first.

Before anything else, check [what it runs on](#what-it-runs-on) — the
transcription stack needs an NVIDIA GPU, and that is the real gate.

---

## What it runs on

Measured on 2026-09-06, with `whisperx large-v3` at float16, the alignment
model, pyannote diarization and the AST sound tagger all resident:

| | |
|---|---|
| GPU | NVIDIA for full speed; **it runs without one**, slowly |
| VRAM held | **7,460 MiB** by the server process on the GPU path |
| Comfortable on | 12 GB and up |
| Tight on | **8 GB** — an 8,192 MiB card has no room left once the desktop takes its share |
| Without a GPU | works, at roughly **0.4× realtime** — see below |

The device is chosen for you: CUDA, else Apple MPS, else the CPU. Override with
`BOSWELL_TORCH_DEVICE`, `BOSWELL_ASR_MODEL`, `BOSWELL_COMPUTE_TYPE`.

### Transcribing somewhere else

**Settings → Transcription.** Without an NVIDIA card the local model runs at
0.79× realtime — slower than the microphone produces audio — so the audio can
be sent to OpenAI instead.

It fixes half the problem, and the interface says which half. **Diarization
still runs on your machine either way**, and on a CPU it is the slower stage:
0.47× realtime against 2.6× for local transcription. Sending the words out
makes the words keep up; it does not make the speakers keep up. A machine with
no GPU and no Hugging Face token gets transcripts quickly, with nobody named.

The model is `whisper-1` and not the newer gpt-4o transcription models,
because it is the one that returns **word timings**. Speakers are assigned to
words, so a transcript without them cannot carry speaker labels at all —
choosing the newer model would quietly cost every name in the archive. Word
timings also mean the local alignment pass is skipped, and the local Whisper
model is never loaded at all, which is the point on a machine that cannot hold
it.

**Deepgram** does both halves: `nova-3` with diarization returns the words and
who spoke in one call, which is the option that actually lets a machine with
no GPU keep up.

What no service returns is a **voiceprint**, and without one nobody in the
archive is ever named. So the identity stays here whichever path transcribes:
the speaker's stretches are pooled and embedded locally, using the model the
diarizer already holds rather than a second one, because every voiceprint
already stored was made by that model. Measured here, one 30-second clip with
three speakers:

| | CPU | GPU |
|---|---|---|
| diarize and embed together (pyannote) | 0.47× realtime | 32× |
| embed alone | **19.1×** | 144× |

The expensive part is the segmenting and the clustering, not the embedding. So
the turn-taking can be bought and the identity kept.

If a service is unreachable or refuses the key, the clip falls back to the
local models rather than being lost. Audio is sent to a transcription provider
only when you select one. [Conversation review](#who-does-the-thinking) is a separate choice.

### Who does the thinking

The agent that writes facts, tasks, events, notes and topics can run in three
places, and the writing side is the same in all of them.

**On this machine (Ollama).** The default, and it stays the default: free,
private, nothing leaves. It wants a GPU to be quick and a model on disk.

**An API — Claude, OpenAI or OpenRouter.** For the machines that have neither.
Claude is a real translation rather than a header swap and gets its own
backend; OpenAI and OpenRouter share one adapter, and OpenRouter serves the
same Claude models at the same per-token price if that is the key you already
have. On OpenRouter the list is offered best-value first, and the default is
**DeepSeek v4 Pro**: reviewing a conversation is a reading job with a fixed
~2,800-token prefix of system prompt and tool schemas and a transcript after
it, and that shape rewards a cheap long-context model far more than a frontier
one. Measured per-token at the time of writing it is $0.96/$1.91 per million
against Opus 5's $5/$25 — about five times cheaper to read and thirteen times
cheaper to write, taking a conversation from roughly five cents to one and the
whole archive from ten dollars to two. It carries a million tokens of context
and does tool calling, which is all this loop asks. The Claude entries stay
because they are the better reader when a conversation is worth it. Transcripts are sent to be read, which is the trade. Measured on this
archive, the fixed prefix — system prompt plus tool schemas — dominates: about
five cents a conversation on Opus 5, roughly ten dollars for the whole archive.

**Claude or Codex, over MCP.** `host/boswell_mcp.py` is already an MCP server
and already writes: `record_fact`, `record_task`, `record_event`,
`record_note`, `tag_conversation`, `merge_recorded`, `delete_recorded`,
`mark_reviewed` — alongside `search`, `search_by_meaning`,
`get_conversation`, `get_clip`, `list_people` and `unidentified_voices` for
reading. Every writer takes the clips the item came from, and refuses without
them: an item that cannot be traced back to what was said is how the store
once ended up with 74 facts nobody could check.

**And every writer takes `said_by`.** A fact, task, event or note is refused
unless it names the person whose words it came from, as that person appears on
the transcript line. This archive is full of video playing near the
microphone, so an item that cannot say who said it cannot be told apart from
something a podcast host asserted. Four things are refused: an empty
`said_by`; a diarizer label like `SPEAKER_01`, which means a different voice in
every recording; a voice whose kind is `media` or `ignored`; and a voice
nobody has classified yet, on the grounds that an unclassified voice is an
open question rather than a person. The refusal says what to do about it —
name the voice, or set its kind — so a model can act on it instead of guessing.

An earlier version of this gate judged the *clip* instead, refusing anything
from a recording that was mostly unnamed speech. It was measured against the
live archive and thrown away: the owner talks at the screen while videos play,
so his own words and a video's are interleaved in the same clips and the video
usually does most of the talking. That rule blocked his own dictated request
at 4% named-person. Judge the line by who said it, never the clip by how loud
the room was.

Reading and the agent store come straight from the archive's databases, so an
agent on this machine needs no tunnel and no token. The half that only the
running server can answer — whether a recorder is connected, what is queued for
transcription, running a review — is asked of it over loopback, because the
transcription queue is an object inside that process and a second one loading
Whisper would fight the first for the card.

**The same tools from a shell.** `host/boswell_cli.py` reflects over the MCP
registry, so every tool is a command with the same name and arguments and there
is no second list to drift:

```bash
uv run host/boswell_cli.py                      # what there is
uv run host/boswell_cli.py unreviewed_conversations
uv run host/boswell_cli.py search_units --query "what I owe someone" --person "Alex Rivera"
uv run host/boswell_cli.py review_conversation --clips omi_1788904400.wav
```

Answers are JSON, and a tool that reports failure exits non-zero — a caller
that cannot tell "nothing matched" from "the server is not running" treats both
as an empty result.

**What is deliberately missing.** Nothing here starts recording. There is no
tool to connect, arm or unmute a device: a disarmed recorder is almost always a
decision somebody made about the room they are in, and `diagnose_recorder` will
tell you the radio is off without turning it on.

Whichever is chosen, a model that cannot be reached is never fatal. The
conversation is already transcribed and searchable; what is missed is a round
of notes, and the next conversation tries again.

### API keys

**Settings → API keys.** Entered in the interface and kept in
`data/secrets.json`, owner-readable only. A key goes in and never comes back
out: the page is told that a key exists, where it came from and its last four
characters, and nothing else.

Only one is used today — a Hugging Face token, without which every recording
is transcribed with nobody in it and no voice can be named. The others
(OpenAI, Deepgram, OpenRouter) are listed ready for cloud transcription and
tagging, and say so rather than pretending to work.

`.env` still works and takes precedence: a key exported there is what the
process is actually using, and the interface says so instead of letting a
value typed on a web page silently lose to a stale dotfile.

### How slow is the CPU?

One 30-second clip, Xeon E5-2630 v4 (20 cores, 2.2 GHz), nothing else running:

| | GPU (RTX 4090) | CPU |
|---|---|---|
| whisper large-v3 | **29.2×** realtime | 0.79× |
| whisper distil-large-v3 | — | 2.64× |
| pyannote diarization | 32.0× | **0.47×** |
| AST sound tagger | 95.1× | 19.0× |

**Whisper is not the bottleneck — diarization is.** Working out who spoke in
30 seconds of audio takes 63.7 s on this CPU, more than every other stage put
together. The whole pipeline lands near **0.4× realtime**, so a recorder worn
all day produces audio about two and a half times faster than the machine can
process it, and the backlog never closes.

That is a real limit, not a reason to refuse. Without a GPU this is for
catching up on a few hours overnight, or a machine that records for part of a
day. A 2026 laptop CPU is several times this 2016 server part per core, so the
ratio will be better there — and still nothing like a GPU. The CPU default is
`distil-large-v3` rather than `large-v3` for exactly this reason.

To fit a small GPU instead, set `BOSWELL_ASR_MODEL=distil-large-v3` and
`BOSWELL_COMPUTE_TYPE=int8_float16`. Both cost some accuracy; neither has been
measured here yet.

One trap worth naming: a **GTX 1080 and other Pascal cards run fp16 at a
fraction of fp32 speed**, so `float16` there is slow even where it fits. That
is a compute limit, not a memory one, and no smaller model fixes it.

If you have no NVIDIA GPU, the recorder still works — the firmware, the BLE
capture and the archive have nothing to do with CUDA. It is transcription,
diarization and sound tagging that stop.

---

## Why "Boswell"

James Boswell spent two decades following Samuel Johnson around London writing
down his conversations verbatim, and published them as *The Life of Samuel
Johnson* — still one of the most detailed records of how any person actually
talked. The word entered English as a common noun: **a Boswell is a devoted
recorder of another's conversation.**

That is precisely what this is. A small device that quietly keeps the record,
so you don't have to.

---

## Running it as a service

The capture service is what turns the device's audio into recordings, so if
it is not running, nothing is recorded no matter how well the device behaves.
Started by hand it goes with the machine: a reboot here once stopped the
recording for three hours before anyone noticed.

    mkdir -p ~/.config/systemd/user
    cp host/boswell.service ~/.config/systemd/user/
    systemctl --user daemon-reload
    systemctl --user enable --now boswell
    sudo loginctl enable-linger $USER     # start without a login

    systemctl --user status boswell
    journalctl --user -u boswell -f

The unit restarts on failure and starts at boot. The device buffers to its
own flash meanwhile, and that backlog survives a reset, so an interruption on
this side costs latency rather than audio.

## The interface

![Device tab](docs/ui-device.jpg)

*Connection and capture state, input level, flash backlog, and live controls for
gain, voice gating, charge current and the status light.*

![A transcript](docs/ui-transcript.jpg)

*Each voice gets its own colour in the waveform, so you can see who spoke when
without cutting the conversation apart. Everything that is not speech stays grey.
Playback lives in the waveform: tap anywhere to seek.*

![Recordings](docs/ui-recordings.jpg)  ![People](docs/ui-people.jpg)

*Recordings can be filtered to those with voice or without. Naming a speaker
enrols their voiceprint, and the People tab shows what each one was built from.*

> Screenshots use synthetic speech, not real recordings.

## What it does that is unusual

- **Every voiceprint is kept, none are averaged.** A person sounds different in
  a quiet room, outdoors, and at seven in the morning; matching takes the
  closest single reference, so each label adds a condition rather than diluting
  one, and someone with eleven references is not eleven times more likely to
  win.
- **Impure audio can be labelled and can never be a reference.** A slot whose
  own turns disagree still takes a name — by hand, or automatically when one
  voice in it dominates — and its words stay searchable. It just never becomes
  the thing other voices are measured against. What can be salvaged is: it is
  enrolled from the turns that agree with each other rather than refused
  outright.
- **A second model names what else was in the room.** 527 everyday sound
  classes, so the archive is searchable by what happened and not only by what
  was said: the day the dog barked, the clip with the turkey in it.
- **People have profiles that can be refined later**, and renaming one carries
  out to every clip that mentions it — so an identity can start as "voice #90"
  and become "Adam Savage, YouTuber" a week later without leaving stale labels
  behind.
- **Nothing is deleted without a manifest**, and the thresholds were measured
  rather than chosen. Where a number is still a guess, it says so.

## Status

Working prototype. Every stage below has been run end-to-end on real hardware
with real conversations.

| Stage | Status |
|---|---|
| PDM mic → USB → WAV → transcript | ✅ |
| PDM mic → **BLE** → WAV → transcript | ✅ |
| Mic gain calibration | ✅ |
| On-device VAD (hangover + pre-roll) | ✅ |
| Speaker diarization | ✅ |
| **Named speakers** via voiceprint enrollment | ✅ |
| Local LLM agent with tool calling | ✅ |
| QSPI store-and-forward buffering | ✅ |
| IMU double-tap toggle + RGB status LED | ✅ |
| IMU: pedometer, activity detection | ⬜ planned |
| Responsive web UI | ✅ |
| Phone app | ⬜ planned |

---

## Hardware

| Part | Notes |
|---|---|
| **Seeed XIAO nRF52840 Sense** | nRF52840, 1 MB flash / 256 kB RAM, BLE 5.4 |
| PDM microphone | MSM261D3526H1CPM, on-board |
| 6-axis IMU | LSM6DS3TR-C, on-board |
| 2 MB QSPI flash | P25Q16H, on-board |
| Charger | BQ25101 — **50 mA fast charge**, see notes |
| Host | Linux with an NVIDIA GPU — see [what it runs on](#what-it-runs-on) |
| BLE adapter | Bluetooth 4.0 is sufficient (see measurements) |

Firmware uses **14% of flash and 10% of RAM**, so there is ample room for the
planned features.

---

## Hardware reference

Official documentation: [Seeed wiki](https://wiki.seeedstudio.com/XIAO_BLE/) ·
[datasheet (PDF)](https://files.seeedstudio.com/Bazaar/product_pdf/102010469.pdf)

Pin assignments this firmware depends on, from the board's Arduino variant:

| Function | Arduino pin | nRF52840 | Notes |
|---|---|---|---|
| PDM power | D19 | P1.10 | |
| PDM clock | D20 | P1.00 | |
| PDM data | D21 | P0.16 | |
| IMU power | D15 | **P1.08** | **must be H0H1 high drive** |
| IMU I²C SCL | D16 | P0.27 | dedicated bus, not the D4/D5 header |
| IMU I²C SDA | D17 | P0.07 | |
| IMU INT1 | D18 | P0.11 | double-tap interrupt |
| LED red / green / blue | D11 / D13 / D12 | P0.26 / P0.30 / P0.06 | active low |
| Battery sense enable | D14 | P0.14 | drive **low** to read |
| Battery voltage | — | P0.31 | 1M/510k divider |
| Charge current select | D22 | P0.13 | low = 100 mA, float = 50 mA |
| Charge status | D23 | P0.17 | active low, **not named in the variant** |
| QSPI flash | D24–D27 | P0.21/25/20/24 | P25Q16H, 2 MB |

### Things the documentation does not tell you

**The IMU will not power up on a normal output pin.** Its supply is P1.08 and
the pin must be configured `H0H1` high drive. Standard drive cannot source
enough current, so the sensor never starts and every I²C probe reads `0xFF`,
which looks exactly like a wiring fault.

**The IMU is on its own I²C bus** (P0.27/P0.07), not the D4/D5 header pins. The
board's own library papers over this with `#define Wire Wire1`.

**The nRF52 core's I²C blocks forever.** Its TWIM driver spins on hardware
events with no timeout, so one unresponsive device wedges the main loop while
Bluetooth keeps advertising — the board looks alive and has silently stopped
recording. This firmware bit-bangs I²C instead, where every loop is bounded.

**Rate-limit sensor polling by wall clock, not loop iterations.** A poll written
as "every fourth pass through `loop()`" becomes hundreds of transactions per
second once the loop is spinning on audio. That was enough here to drown the
IMU's own tap interrupt and, with one more poller added, to crash the firmware
at boot.

**`PDM.begin()` resets microphone gain.** It calls `setGain(20)` internally, so
gain set beforehand is silently discarded. Always set it afterwards.

**The QSPI part is not in the flash-device table.** Every Seeed nRF52 variant
names `P25Q16H` but `Adafruit_SPIFlash` has no entry for it, so it must be
declared by hand (see `firmware/ble_mic/qspi_store.h`).

**Charging defaults to 50 mA**, which is about ten hours for a 500 mAh cell.
The BQ25101's HICHG pin selects 100 mA.

## Architecture

```
XIAO nRF52840 Sense
  PDM mic 16 kHz
    → 2:1 decimate (optional)      8 kHz
    → energy VAD + 300 ms hangover + 60 ms pre-roll
    → IMA ADPCM 4:1
    → BLE GATT notify              ~32 kbps
                │
                ▼
Host (Linux + CUDA)
    → ADPCM decode → WAV
    → level normalise              never attenuates, capped at 30 dB
    → WhisperX large-v3            transcript + word timestamps
    → AST / AudioSet               527 sound classes, in 5 s windows
    → pyannote diarization         SPEAKER_00 / SPEAKER_01
    → voiceprint match             → real names
    → chunk on pauses & turns
    → local LLM (tool calling)     → notes / tasks / events / facts
```

### What else is in the audio

Every clip goes through a second model — AST, fine-tuned on AudioSet — that
names what it hears from 527 everyday classes. It is not a speech model and
does not care whether anyone spoke, which is the point: it is the only thing
that can tell an empty room from a dog.

It listens in **ten-second windows overlapping by half** — five passes over a
thirty-second clip — not to the whole clip at once, and the width is not a
preference.

**AST truncates at 10.24 seconds.** `ASTFeatureExtractor` has `max_length`
1024 frames at a 10 ms hop, and anything longer is cut rather than summarised.
It fails silently: it returns a confident verdict on the part it kept. So the
original whole-clip tagging never looked at a whole clip — it judged thirty
seconds by their first ten and threw the rest away.

    feature shape, whole 30 s clip    (1, 1024, 128)
    feature shape, first 10.24 s      (1, 1024, 128)
    whole-clip verdict == first 10.24 s?   True

                         whole    first 10.24s   last 10.24s
    Dog                  0.009        0.009         0.564
    Mechanical fan       0.109        0.109         0.003

Which is why a bark eight seconds from the end scored 0.009, and why two
thirds of this archive had never been listened to at all. Ten seconds at a
five-second hop covers `[0–10]` through `[20–30]` with every second inside two
windows and nothing truncated; fifteen-second windows would be silently cut to
10.24 and leave the last five seconds of every clip unheard. A short event inside a long recording is invisible to a single
verdict over thirty seconds, and the difference is not marginal:

| | whole clip | windowed |
|---|---|---|
| Dog, on a clip of someone talking while dogs barked | 0.009 | **0.559** |
| Bark | 0.031 | 0.347 |
| Throat clearing | 0.112 | 0.731 |

The control is the neighbouring clip where the same person says "so you dogs"
and no dog makes a sound: it stays at 0.001. It finds the bark, not the word.

There is also one look at the whole clip — which, given the truncation above,
is the first ten seconds again with different padding rather than a longer
view. It was removed on exactly that reasoning and put back, because removing
it cost a turkey, a throat clearing, a dropped coin and five of the twenty-six
clips with a dog in them. What it really provides is a second opinion that does
not need two windows to agree: a brief event near a window edge lands in one
window only.

So a tag is stored if **two windows agree at 0.35**, or **one whole-clip look
reaches 0.20**. That second bar used to be 0.02, which is no bar at all —
measured over 50 clips it admitted `Inside, small room` 39 times, `Mechanical
fan` 29, `Vehicle` 23, `Hum` and `Air conditioning` 17 each, all skipping the
two-window rule. Raising it to 0.20 keeps the turkey and drops the room. Best-of-N gives noise N
chances to cross a threshold and it takes them.

Ten seconds rather than five, measured over 20 clips known to hold a dog and
96 that do not:

| windows | dogs found | phantom heartbeats | ms/clip |
|---|---|---|---|
| whole clip (1) | 4/20 | 0 | 24 |
| 10s / 10s (3) | 8/20 | 0 | 38 |
| **10s / 5s (5)** | **9/20** | **0** | **68** |
| 5s / 2.5s (11) | 8/20 | 4 | 156 |

Narrower was not more sensitive, only noisier: a bark is loud enough to carry
a ten-second window, and the extra passes bought nothing but chances to be
wrong. 68 ms a clip is 0.7% of what transcribing the same clip costs.

**What it is for.** An archive of everything you said is searchable by what was
said. This makes it searchable by what *happened*: the day the dog barked, the
clip with the turkey in it, the morning the microwave went off. Ask the
recordings list for `Dog` and you get the 26 clips with a dog in them, without
anyone having tagged a thing.

The **Heard** page is the other direction — not "find me X" but "what is in
here that I do not know about". Everything that was neither speech nor room
noise, rarest first, with a player on each, because a turkey heard once is why
you open that page and Music heard forty-six times is not. This archive holds a
horse, a police siren, a sewing machine, a cat and a fart, none of which anyone
would have thought to search for.

It also decides what is safe to delete, which is the job with consequences.
**Clear out** groups every silent clip by the exact set of sounds heard in it
and lets you tick the ones that mean nothing. By set, never by tag: "delete
anything tagged Typing" would take the clip that is typing *and* a dog, and the
dog is why that clip exists. Anything with a voice in it never appears there at
all.

And a tag can be marked wrong. The tagger can be defensible and still useless —
a falsetto to the dog came back as "Pigeon, dove", which it honestly resembled,
and which puts a person's voice in front of you under the name of a bird. The
correction survives re-transcription and reaches every view, including the one
that decides deletability.

Two bars, because browsing and searching want different ones. A tag is
searchable at 0.20 and browsable at 0.35: 624 clips carry Vehicle and four of
them clear 0.35, the rest being this machine's fan mistaken for a distant
engine. A filter is a question and can afford the low bar; a list of "what is
in this archive" is a claim and cannot.

Its limits, measured. It misses a quiet laugh entirely — 0.000 in every
window, on a clip whose owner confirms he laughed. That is probably about
capture rather than capability: the same model finds sighs on this hardware at
0.46 to 0.82, and a sigh is no louder than a laugh. Worth re-checking after
anything that improves what reaches the microphone. It hedges across
neighbouring classes rather than committing (Dog, Animal and Domestic animals
within 0.16 of each other). It describes a window rather than an instant. And
it keeps finding this room's fan and naming it something else.

Three times now, each cured and each replaced by the next. At five-second
windows it heard a body: 75 clips with a heartbeat, 70 of those also Hum, 65
Throbbing, 43 Heart murmur. Widening to ten seconds cured that — one clip left
— and produced 218 clips of Vehicle at 0.35+, 189 also Aircraft, nine with any
speech, the most confident at 00:55 and 05:45. Played back they are rushing
air; the device's owner said it "did sound a bit like an aircraft engine close
up", which is the whole difficulty: the model is not being stupid, a fan
blowing into a microphone genuinely resembles a prop engine. It is simply
useless for finding things, which is the only thing the tags are for.

Where it is reliable, checked the same way — played to the person who was
there, across the confidence range rather than at the top of it, with the
weakest clip above the bar always included because that is the one that says
whether the bar is in the right place.

| label | sampled | weakest tested | verdict |
|---|---|---|---|
| Dog | 4 of 26 | 0.37 | 4/4 real; two were whining, not barking |
| Typing | 4 of 251 | 0.35 | 4/4 real, including one with a 0.53 fan reading |
| Music | 4 of 46 | 0.35 | 3/4 clearly music; the fourth was video audio he did not call music |
| Sigh | 4 of 7 | 0.46 | 3/4 real sighs; the fourth was a throat clearing with distortion |
| Arrow | 2 of 5 | 0.67 | 0/2 — a click that does sound like an arrow, and the fan |
| Patter | 2 of 5 | 0.56 | 0/2 — typing and paper; fan, typing and a cup set down |
| Typewriter | 2 of 5 | 0.71 | 2/2 real, and neither is a typewriter: it is the dog's claws on lino |

**14 of 16 on the four common labels**, spread deliberately across the
confidence range rather than taken from the top of it, so it says the 0.35 bar
is in a sensible place — not that the error rate is 12%.

The bottom six were sampled precisely because they looked wrong, and were:
0 of 6 by name. Two kinds of wrong, needing different handling. Arrow and
Patter are the desk and the room — keyboard, paper, a cup set down, a click,
the fan — collected under names that suggest rain and archery, so they are
hidden.

Those two were also checked twice, and the first check was wrong. Played as
six clips in a row with counted beeps, their owner reported both Patter clips
as the fan; played one at a time, whole and named, the first was typing and
shuffling paper and the second was fan, typing and a cup. The conclusion did
not change and the reasons in the code did, which is worse than it sounds --
the wrong reason had already been committed to three files as fact. Six clips
with counted beeps is more than anyone can hold; one clip, named, whole, is
slower and actually answerable. Typewriter was real both times and is not a typewriter — it
is a dog's claws on kitchen lino. Suppressing that would throw away a true
signal about the room; leaving it alone would put a typewriter in a house that
has none. The label stays, since it is what the model said and what the filter
searches, and what it actually is travels beside it, through the interface and
through the MCP.

So 0.35 holds, with Music the softest of the three — a video playing is a
plausible thing to hear music in and a plausible thing to be wrong about, and
it is shown rather than hidden, so an error there costs attention rather than
recordings.

The stored time is worth something too, which was checked because it looked
like it might not be. Per window on a clip whose music the listener placed at
the start of what he was played: 0.033, 0.013, 0.357, 0.403, 0.017 across the
five windows. The music really is absent from the first ten seconds and
present from ten to twenty-five, and the peak is a peak rather than the
argmax of five similar numbers. Two of these settle something the dog case could not. The typing clip with the
strongest fan reading of its four was real typing, and the sigh clip picked out
as most likely to be the fan — Mechanical fan and Hum alongside, a transcript
of just "Hmm." — was a real sigh. So "a fan is present, doubt the tag" is not a
usable rule. The fan produces its own labels rather than corrupting other ones,
which is exactly why the suppression list names classes instead of discounting
anything heard beside a fan.

That is the shape of this model on this hardware. It is trustworthy about
events that happen — a bark, a whine, a microwave, a cupboard — and unreliable
about featureless continuous noise, which it will name something rather than
nothing. The suppression list is not a list of the model's mistakes in
general; it is a list of what one fan sounds like to it.

Both clusters are hidden from the browsing list and left searchable, so a real
car is still findable by asking for it. What they must not do is fill a page
titled "what is in this archive" with something that never happened.

### What the status light means

The colours answer the question you actually ask across a room — *am I
recording?* — before the one you ask second. Every bright colour means yes.

**Recording**

| colour | meaning |
|---|---|
| green | everything is reaching the computer |
| cyan | live, and sending buffered audio alongside it |
| magenta | no computer — saving to flash to send later |

**Not recording**

| colour | meaning |
|---|---|
| red | connected, paused |
| blue | waiting to be found |

**Something is wrong**

| colour | meaning |
|---|---|
| yellow | recording, but the flash chip is not available. Anything the radio cannot carry is lost rather than buffered. |
| white | armed, but the microphone is producing nothing. The PDM driver can wedge and report every read empty forever while every flag still says it is capturing; the firmware rebuilds the stream, and shows this if that did not work. |

Each is one steady colour, or in pulse mode that same colour flashed briefly —
never a pattern to count. They are named constants in `ble_mic.ino`
(`LED_RECORDING`, `LED_BUFFERING`, …) rather than bare triples at each call
site, so this table has one source.

Yellow was added after noticing that a device whose QSPI never initialised
showed plain green: healthy in every visible way, until the disconnection that
turned the fault into lost recordings.

### Frame format

Each BLE frame carries **its own ADPCM predictor state**:

```
[seq:u16][flags:u8][stepIndex:u8][predictor:i16][nsamples:u16][nibbles...]
```

Standard ADPCM shares encoder state across the whole stream, so a single lost
packet desynchronises the decoder permanently. Over a radio link that is fatal.
Self-contained blocks cost 8 bytes per frame and make packet loss cost exactly
one frame.

---

## Measured performance

Real numbers from real runs, not estimates.

| Metric | Value |
|---|---|
| Over-the-air bitrate | **35.2 kbps** (8 kHz ADPCM) |
| Frame loss, Bluetooth **4.0** dongle | **0.00%** over 1501 frames |
| VAD airtime reduction | **52.9%** → 15.9 kbps average |
| Transcription speed | ~20× realtime, Whisper large-v3 on an RTX 4090 |
| Same-speaker embedding similarity | 0.65 – 0.87 |
| Flash backlog drain rate | **~4.3× realtime** |
| Offline buffer capacity | ~7.7 min continuous, more with VAD |
| Different-speaker similarity | 0.38 – 0.48 |

**8 kHz ADPCM at 32 kbps is enough for accurate transcription.** This was the
open design question, and it means Opus is an optimisation for battery life
rather than a requirement — a large amount of firmware complexity avoided.

A Bluetooth 5.x adapter is *not* required. It buys headroom for 16 kHz (64 kbps)
and eventual Opus, but a cheap BT 4.0 dongle dropped nothing.

---

## Store-and-forward

Capture is *armed*, not *connected*. When the host goes away the device keeps
recording into the onboard 2 MB flash, and drains the backlog on reconnect
before resuming live audio, so the conversation arrives in order rather than
with a hole in it.

Measured over a 20-second outage: 90,990 bytes buffered (20.2 s of audio),
drained in 4.7 s. The recovered audio is statistically indistinguishable from
live audio.

Records are `[0xB5][len][payload]` in a circular byte stream. The magic byte
matters: when the writer laps the reader the oldest sector is dropped, which
can leave the read pointer mid-record, and scanning for the magic recovers the
stream instead of emitting garbage.

When a host reconnects to a backlog you choose what happens, from the Device
tab:

- **Drain first** (default) — finish the buffered audio before any live audio,
  so the conversation reaches you in order. Live capture waits, which on a long
  outage means a real delay before you hear the present.
- **Play catch-up live** — live audio starts immediately and one buffered frame
  is sent alongside each live frame, so the backlog empties at roughly realtime
  without ever starving the live stream. Recovered frames are flagged and saved
  as their own `recovered_*.wav`, since they belong to an earlier moment and
  splicing them into live audio would produce a recording of something that
  never happened.
- **Discard buffer** — throw the backlog away and go live at once.

Measured in catch-up mode: live audio advanced 5.0 s → 9.5 s of wall clock while
recovered audio advanced 1.0 s → 5.2 s and the backlog fell 76.1 s → 72.1 s.

Buffering to flash means erasing a 4 kB sector roughly every 0.9 seconds of
audio, and a NOR erase blocks the CPU for tens of milliseconds — up to 300 ms
on this part. The microphone keeps producing samples throughout, so the ring
buffer has to absorb a whole erase or it overruns, and dropped samples are
audible as a click. At 256 ms of headroom it could not: buffered recordings
carried 681 discontinuities spaced a mean of 0.93 s apart, against a predicted
erase period of 0.91 s. The ring is now 16384 samples, just over a second, and
the same test measures zero.

The status LED reports where audio is going: blue advertising, **magenta
buffering to flash**, cyan draining the backlog, green streaming live, red
connected but disarmed.

## Named speakers

Diarization only produces per-file labels — `SPEAKER_00` in one recording is
not the same person as `SPEAKER_00` in another. Boswell maps those to real
people by cosine-matching 256-dim voiceprints against an enrollment database.

**There is no training step, and no average.** Every label is kept as its own
voiceprint and matching takes the closest single one. Averaging a person into a
centroid was the previous design and it was wrong: the same voice in a quiet
room and outdoors are genuinely far apart in embedding space, and a mean of the
two matches neither well. A person accumulates a reference per condition
instead, and any one of them is enough to recognise them in that condition.

**Identity does not survive the night.** Measured across eleven days of labelled
references: the same voice scores about 0.86 against itself within the hour and
about 0.5 a day later, while two different people under matched conditions reach
0.57 at the 99th percentile. Those overlap, so no threshold accepts a voice
across days without also accepting strangers. A second embedder trained on
different data falls the same way on the same audio, so this is a property of
the speech or the capture path rather than of the model.

That is why the **People** tab has a labelling queue and a "since yesterday"
view. Recognising somebody tomorrow means having a reference from tomorrow, so
the system converges by a couple of minutes a day rather than by better
matching. See `tools_speaker_diag/drift.py` and `embedders.py`.

Most of that work happens without being asked. Conversations are re-diarized
once they have been quiet for 150 s, which pools a voiceprint over minutes of
speech instead of one clip's thirty seconds; unnamed voices are then re-tested
against everyone already known, so a voice named this morning claims this
afternoon's recording of the same person by itself. Naming one cluster attached
768 clips in one pass here.

Voices off a screen are tagged `media` rather than deleted. Their transcripts
stay searchable -- half the point of recording a day is finding the video you
half-remember -- and they stop competing to be somebody, which is how a YouTube
narrator once spent weeks filed under a real name. They are also the only
cross-condition reference data in the archive, which is worth keeping.

---

## Two firmwares, one protocol

`firmware/ble_mic/` is the **Arduino** build: complete, supported, and what to
flash first. `arduino-cli` and a core install is minutes of setup.

`firmware/zephyr/` is the **Zephyr / nRF Connect SDK** build, where new work
happens — it needs a multi-gigabyte SDK and toolchain, which is a real barrier
if you only want a working device.

They share `proto.h` and `ima_adpcm.h`: the same service UUIDs, the same
12-byte frame header, the same codec. **The host cannot tell which one is
running**, so every host tool works against either without changes. That shared
contract is what keeps two firmwares from drifting into two projects.

Zephyr is where Opus belongs — see the note on Omi below — and it gets several
things right that had to be discovered by hand under Arduino. The IMU's
high-drive supply requirement, for instance, is simply declared in the board's
devicetree:

```dts
lsm6ds3tr-c-en {
    enable-gpios = <&gpio1 8 (NRF_GPIO_DRIVE_S0H1 | GPIO_ACTIVE_HIGH)>;
    regulator-boot-on;
    startup-delay-us = <3000>;
};
```

```bash
firmware/zephyr/build.sh            # build
firmware/zephyr/build.sh --flash    # build and flash
```

## Quick start

```bash
# 1. environment (uv)
uv venv --python 3.11 .venv
uv pip install numpy scipy pyserial bleak soundfile requests intelhex
uv pip install fastapi "uvicorn[standard]"
uv pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu128
uv pip install whisperx
uv pip install anthropic          # only to have Claude do the reviewing

# 2. firmware
arduino-cli core install Seeeduino:nrf52
arduino-cli compile --fqbn Seeeduino:nrf52:xiaonRF52840Sense \
    --output-dir build_ble firmware/ble_mic
adafruit-nrfutil dfu serial -pkg build_ble/ble_mic.ino.zip \
    -p /dev/ttyACM0 -b 115200 --singlebank

# 3. capture over BLE
uv run host/ble_capture.py --scan
uv run host/ble_capture.py --seconds 30 --out data/voice.wav

# 4. transcribe + diarize
export HF_TOKEN=hf_...
uv run host/transcribe.py data/voice.wav --diarize \
    --save-embeddings data/spk_voice.npz

# 5. agent
ollama serve &
uv run host/agent.py data/voice.wav
```

### Web UI

```bash
uv run web/server.py     # then open http://localhost:8740
```

**8740, not 8000.** Port 8000 is what every other development server reaches
for first, and an always-on recorder that has been running since Tuesday
should not lose a coin toss to whatever was started this afternoon. Set
`BOSWELL_PORT` to move it, or `BOSWELL_URL` to point the tools at a server
somewhere else entirely; the number is named once in `web/netcfg.py` because
the server's bind and the MCP bridge's loopback are in different processes and
a literal in both is a disagreement waiting to happen — the MCP server is
spawned by whatever uses its tools, so it never sees the service's
environment.

A local service that owns the Bluetooth link and serves the interface. It
connects to the board on startup, so a restart resumes capture without
intervention.

**Device** — one panel per **paired recorder**, each with the same shape: a
state, a battery, what it has heard. A panel exists because a recorder was
paired, not because the code knows the make, so an Omi owner does not meet a
page about a handmade board they will never have.

*Recorders → Look for recorders* scans and pairs. The kind is worked out from
what the device says about itself — an Omi by the service it carries, a
Boswell by the name its firmware advertises — so you do not have to know which
is which. **Forget** removes a recorder from the list and keeps every
recording it made. The list seeds itself from the archive on first run, so an
existing install already knows what it has.

Everything that acts on one recorder says which: *Capture*, *Recordings on the
device* and *Device settings* each carry the device's name. For the Boswell,
microphone gain and VAD are adjustable live over GATT, no reflash; for the
Omi, microphone gain and status-light brightness are written on the connection
the daemon already holds, and the figure shown is read back off the device
rather than assumed.

The two differ in what they can offer for stored audio, and the interface says
so rather than hiding it. A Boswell's storage card can be listed and one
recording fetched. The Omi's storage is a ring of packets with no filenames,
and reading advances the device's own read pointer, so it reports how much is
waiting, how much it holds and how much was lost to overflow — and collects
the lot automatically on reconnect.

**Recordings** — grouped into conversations by default, because a 30-second
clip is a storage unit and not a human one. Contiguous clips are gathered and a
gap longer than a minute starts a new conversation, so the list reads as
"11:00, 2.5 minutes, Alex and Sam Chen" rather than as five fragments. Flat and
by-day views are also available.

That minute is `index_db.CONVERSATION_GAP`, and it is the only conversation
boundary in the program. It was not: the recordings view used the constant
while the server grouped at five minutes in two places, both MCP read tools
passed five, and the agent carried its own copy under a comment claiming it
matched the view. At five minutes a whole evening is one 371-clip, 183-minute
"conversation" spanning six unrelated subjects; at one minute the same evening
is a set with a p90 of twelve minutes. Where a subject changes *inside* one
conversation is a different question, answered by the `hard_gap` argument to
`threads.sections()` (180 s), and is deliberately not this number.

Search runs over **every segment** on the server and returns the matching lines
with timestamps, so a word spoken thirty seconds into a conversation is
findable. It previously matched a 180-character preview, which looked like
full-text search and was not.

Any selection, or a whole conversation, can be exported as plain text; single
clips also export as JSON or SRT.

**Downloading the audio** is separate from exporting the words, and it is the
half you cannot reconstruct if the archive is lost. A clip saves from its
detail view; a multi-select saves as one zip, built server-side because
seventy separate browser downloads is not a thing anyone sits through. The zip
carries a `manifest.txt` naming each clip and when it was captured — a folder
of files named by epoch says nothing six months later — and marks which
timestamps are real. That distinction matters here: audio offloaded from a
device's ring knows the time it was *recorded*, while live-streamed clips know
only the time they *arrived*.

Every clip, newest first, with a preview of what was said.
Clips are written every 30 seconds and transcribed automatically; nothing needs
a tap per clip.

Filter by content (all, with voice, silent) and by date (any time, today, last
seven days, older), and choose how many to show per page — 25 through 200, or
all of them. **Select** turns on multi-select for deleting in bulk, with
*Select all shown* respecting whichever filters are active — so "delete every
silent clip older than a week" is three taps. Deleting recordings never touches
enrolled voices; those live in their own files.

Opening a clip gives you:

- a **waveform coloured by speaker** — each voice a different colour, everything
  that is not speech grey. Colour comes from the transcript, never from
  loudness, so a slammed door stays grey.
- **playback in the waveform itself** — play/pause, elapsed and total time, and
  tapping the waveform seeks there.
- the **transcript**, tinted to match, with clickable timestamps.
- **speaker chips** showing who spoke, for how long, and the match confidence.
  Tapping one names that voice.
- **split by voice**, which writes one single-voice clip per speaker. The
  original is untouched; the splits exist because a voiceprint taken from one
  person alone is much stronger than one taken from overlapping speech.
- **delete**, which also removes the transcript and cached waveform.

All device state and every action cross a single WebSocket as JSON.

### Remote access

The web UI is unauthenticated by default, which is fine on a trusted LAN.
Before exposing it anywhere else, set a token — every endpoint can arm the
microphone or hand over recordings:

```bash
export BOSWELL_TOKEN=$(python3 -c "import secrets;print(secrets.token_urlsafe(24))")
uv run web/server.py
```

The page then asks for the token once and remembers it. HTTP and WebSocket
are both gated; only the page shell and its assets stay public so the prompt
can render.

### Two boards on the bench

Every board running this firmware advertises the same name, so with more than
one powered the host connects to whichever wins the scan — and a session can
spend an evening talking to the spare while the board under test advertises
into nothing. Name the one you want:

```bash
export BOSWELL_DEVICE=E1:23:45:67:89:AB    # address, or a name
uv run web/server.py
```

Separators and case are ignored, so `e1-23-45-67-89-ab` and `E123456789AB`
are the same request. Unset, the behaviour is what it always was: the first
board called `XIAO-MIC` to answer. When the wanted board is not found, the
error names what *was* advertising instead, which is the part that makes a
mix-up visible; the connected board's address is in the status as
`device_address`.

A token is not a substitute for a private network. Prefer **Tailscale or
WireGuard**, where the device is reachable as if it were at home and nothing
is published; a tunnel like ngrok puts a microphone control API on the public
internet, and tunnel URLs get scanned within hours of being created.

### Tuning

```bash
uv run host/tune_gain.py --seconds 4          # sweep mic gain, find levels
uv run host/analyze_vad.py data/sample.wav    # derive a VAD threshold
```

---

## Gotchas worth knowing

Things that cost real debugging time, documented so they don't cost you any.

**`PDM.begin()` silently resets mic gain.** The Arduino PDM library calls
`setGain(DEFAULT_PDM_GAIN)` *inside* `begin()`. The stock `PDMSerialPlotter`
example — which everyone copies — sets gain before `begin()`, so it is
overwritten and has no effect. **Always call `setGain()` after `begin()`.**
This cost us 10 dB of signal and badly degraded speaker embeddings while
leaving transcripts looking deceptively fine.

**Poor SNR wrecks speaker ID long before it wrecks transcription.** A recording
at −10 dB transcribed perfectly but failed to match its own speaker (0.49 vs
0.87 for a correctly-levelled recording). If speaker identity matters, get the
levels right.

**pyannote.audio 4.x ignores which pipeline you request.** Even when you ask
for `speaker-diarization-3.1`, it downloads assets from
`pyannote/speaker-diarization-community-1`, which is gated *separately*. You
must accept that repo too.

**Check HuggingFace access with file downloads, not the model API.**
`GET /api/models/<repo>` returns 200 for gated repos you can merely see. Use
`GET /<repo>/resolve/main/config.yaml` instead.

**whisperx `DiarizationPipeline` takes `token=`**, not `use_auth_token=`, and
its `__call__` accepts `return_embeddings=True` — so no separate embedding
model is needed for enrollment.

**Speech/silence separation in a normal room is only ~9 dB.** A bare energy
threshold chops word onsets, because quiet consonants (`f`, `s`, `th`) fall
below it. Hangover plus pre-roll is what makes energy VAD usable. Mounting the
mic at the collar rather than on a desk is worth 10–15 dB and helps far more
than any code change.

**Rate-limit sensor polling by wall clock, never by loop iterations.** A poll
written as "every 4th pass through `loop()`" became several hundred bit-banged
I2C transactions per second once the loop was spinning freely on audio. That
was enough to drown the LSM6DS3's own tap interrupt — taps were never seen —
and adding one more poller on top pushed the firmware into crashing at boot,
where the bootloader caught it and the board went completely dark. Polling on a
50 ms timer fixed both symptoms at once. The latched interrupt (`LIR`) means a
slow poll cannot miss an event.

**The IMU supply pin needs high drive.** It is P1.08 and must be configured
`H0H1`; a plain `pinMode(OUTPUT)` cannot source enough current, so the sensor
never starts and every I2C probe reads `0xFF`. Nothing in the board variant
header hints at this.

**Tap detection needs the board free to move, not held still.** A device lying
flat on a desk barely registers taps on its face -- the desk absorbs the
impulse and the accelerometer sees very little. The same taps delivered to the
side, or with the board held loosely, trigger reliably. Worn in a case this is
a non-issue, but it makes a desk the worst possible place to test, and it is
easy to misread as a broken configuration.

Default tap threshold is 3 (~187 mg). It can be changed live over the control
characteristic (`0x07 <n>`) without reflashing, so it is worth dialling in on
the finished enclosure rather than on bare hardware. Going much lower risks a
bump toggling capture off while worn, which fails silently.

**The 50 mA charge limit is the BQ25101, not the battery.** If your enclosure
has room, charge through an external charger rather than the on-board one.

---

## Privacy and consent

Boswell records conversations continuously. That is the point, and it carries
real responsibility.

- **Transcription and conversation review are local by default.** Choosing
  [OpenAI or Deepgram for transcription](#transcribing-somewhere-else) sends
  the audio clip to that provider. Choosing a [hosted model for conversation
  review](#who-does-the-thinking) sends transcript text to that provider.
  Boswell creates voiceprints on your machine in all three transcription modes.
- **Recording other people is regulated.** Many US states and most of the EU
  require the consent of *all* parties. Laws vary by jurisdiction and this is
  not legal advice — know the rules where you are.
- **Voiceprints are biometric data.** The enrollment database identifies
  specific individuals. Treat it accordingly, and note that biometric data is
  specially regulated in many places.
- **`data/` is gitignored by default** and should stay that way. It will
  contain recordings and voiceprints of people who did not choose to be in
  your repository.
- **Build in a hardware mute.** A physical switch that cuts power to the
  microphone is the only mute anyone should have to trust.

---

## Storage

Audio, transcripts, voiceprints and agent output are plain files under `data/`.
They are the source of truth and are meant to be readable, movable and
deletable with ordinary tools.

`data/index.db` is a SQLite index over those files, with an FTS5 table for
search. It is derived, never authoritative: delete it and it rebuilds on the
next start. It exists because listing recordings used to open and parse every
transcript on disk on every request — fine at ten clips, untenable at a few
thousand, which is about a week of continuous use.

## Naming voices

Diarization gives per-file labels (`SPEAKER_00`) that mean nothing across
recordings. Tapping a speaker chip attaches a name, and every later clip
resolves that voice on its own.

**Nothing is averaged.** Every sighting of a voice is kept as its own
voiceprint, and matching takes the single closest one. That is the whole
design, and it exists because a person does not have *a* voice: they have a
voice in a quiet room, a voice outdoors, a voice over a bad connection, and a
voice at seven in the morning. An average of those is a vector describing
nobody, and it gets worse every time it is fed something new. A set of them
covers conditions instead, and each new label adds a condition rather than
diluting one.

Top-1 against the set, then. Somebody with eleven references is not eleven
times more likely to win -- the best single reference wins, so a well-covered
person and a newly-named one are compared on the same footing.

No model is ever retrained. What improves is the set of references, so it works
from the first sample and costs no GPU time.

Three checks stand between audio and a permanent reference:

- **Length.** Under 5 seconds of a voice in a clip is refused. Short speech
  makes an unreliable embedding, and a bad reference is permanent.
- **Purity.** A diarizer slot whose own turns disagree with each other never
  becomes a reference. That is enforced in `_references`, not at the point of
  naming, because naming is not the only way in: enrolment refuses an impure
  slot, and naming a whole *cluster* used to turn every voiceprint in it into a
  reference regardless -- 280 of them were sitting in this archive waiting for
  that. The guard was on the door and not on the room.
- **Foreign pins.** Naming a voice that has a line pinned to somebody else does
  not enrol either. The impurity check cannot see that case: diarization was
  confident and simply wrong, and the pin is a listener saying so. Nine lines of
  one comedian with one line pinned to another enrolled 29.7 seconds as the
  first of them, the second included.

**Impure audio can still be labelled.** This is the distinction the store is
built on and it is worth stating on its own: a label is correctable, a
reference is not. So a slot whose turns disagree can be named by hand, can be
named automatically when one voice in it dominates and matches a clean
reference, and its words are attributed, searchable and exportable like
anything else. It simply never becomes the thing other voices are measured
against.

And it is not thrown away. A slot that will not separate is enrolled from its
**core** -- the turn most like the rest, and the turns that agree with it --
rather than from the vector pyannote pooled over the disagreeing turns too.
Whatever drags a slot's coherence down is in the turns that disagree, and those
are what the core leaves out, so the result cannot be a blend of two people,
which is the only thing the check ever protected against. On this archive that
recovered 1889 slots that were previously unusable, from 25 voices holding 38%
of all the speech -- including a narrator saying "welcome back to Cody's Lab"
across 34 clips who could be named and never learned.

There is deliberately **no resemblance check**. The previous design refused any
sample scoring below 0.55 against the person already enrolled, which rejected
exactly the different-room, different-day samples this store exists to collect.
A sample that resembles nothing already held is the valuable one.

Every reference is kept individually, so the **People** tab lists them, groups
the ones that arrived together from naming a voice, and can put a whole group
back if the name was wrong.

### Profiles

A name answers "who said this". It was also being asked to carry what kind of
thing they are, for want of anywhere else to put it: six of the ten names in
this archive ended in "YouTube". That makes the name wrong -- a comedian who
appears on somebody's channel is not called "Jordan Lee YouTube" --
invites two spellings of one person, and hides the category from search.

So a person has a profile: a `role` (YouTuber, comedian, housemate) and a
`note`, kept apart from `kind`, which answers a different question entirely and
has only two useful answers. The profile touches no matching. It travels out
through the MCP, where a reader given "Jordan Lee" and nothing else
cannot tell a housemate from a comedian on a channel playing in the background,
and the difference changes what the words mean.

A profile starts as just a name. Asking for a role and a note while naming
would put two optional questions in front of the one that matters, and the
answer to "who is this" is usually a name. The rest is added whenever, and
**renaming carries out to the recordings**: the transcripts hold the name as a
copy, so a rename that changed only the store left every clip still saying the
old thing. The resolved name, the pinned lines and the candidate lists all move
together, the last so the queue stops offering a name nobody has any more.

That is what makes an identity refinable. "Voice #90" becomes "Adam", becomes
"Adam Savage", gains "role: YouTuber, Tested" a week later, and every clip he
ever spoke in follows.

### Answers that are not a name

Three of them, offered wherever a name is asked for:

| | means | learned? |
|---|---|---|
| **Media** | a television, a video, a radio — a speaker, not the room | **yes** |
| **Someone else** | a real person, not worth identifying | no |
| **Not speech** | not a voice at all | no |

Only Media is learned, deliberately: a channel is a real recurring voice, so
matching it again is what stops the same one being asked about twice. The other
two contradict themselves if enrolled -- building a permanent reference for
somebody just declared not worth identifying, or putting a voiceprint of
not-a-voice into the set that gets compared against real people.

The spelling is the contract, enforced in the server rather than the browser so
it holds however the name arrives, and a test compares the two lists: "Media"
typed as "TV" is a different person with none of this applying.

An enrolled channel may write its own name onto a clip, at a higher bar than a
person -- 0.80 and a strong margin against 0.75 and 0.15. The asymmetry is the
point: a real person labelled as a channel has their words filed as television
and drops out of the queue that would have caught it. Measured over 681
media-topped slots, the caution costs six slots out of 387.

Coverage matters more than quantity. The thresholds are derived rather than
guessed -- 1642 same-speaker and 2141 different-speaker pairs, harvested from
diarized conversations where conditions are held constant:

| | median | p10 / p99 |
|---|--:|--:|
| same person, matched conditions | 0.863 | p10 0.715 |
| different people, same recording | 0.107 | p99 0.572 |

A separation of 0.76, not the 0.16 an earlier three-pair measurement suggested.

A name is applied when a person clears 0.75 and beats the next *person* -- not
the next reference, since a well-covered person owns several of those -- by
0.15. Or when the winner is simply unambiguous: 0.25 clear of the field is
accepted on its own, because held-out evaluation showed the absolute bar
refusing 47 of 79 correct answers at scores of 0.744 against a bar of 0.75,
while their margins ran 0.26 to 0.46. That change doubled recall, 22% to 44%,
with precision unchanged.

Measured by leave-one-out over hand-made labels, excluding any reference from
the same clip *or* near-identical to the one held out:

| | |
|---|--:|
| right person ranked first | 83% |
| named, and correct | 44% |
| precision, when it commits to a name | 100% (36 names, 0 wrong) |

The gap between 83% and 44% is what the thresholds still refuse. "100%" means
no errors observed across 36 names, not no errors possible.

Duplicate references are collapsed at 0.98 -- consolidation writes one
voiceprint into every clip of a conversation, so a 42-clip conversation leaves
42 identical copies. Nothing is deleted; the duplicates are set aside and can be
restored. They never hurt matching (it is a max, and a copy cannot beat its own
original) but they broke the evaluation, which was recovering copies rather than
recognising people.

Run `tools_speaker_diag/` to re-derive any of it: `heldout.py` for the table
above, `drift.py` for the day-to-day collapse, `embedders.py` to test whether
another model behaves differently, `capture_path.py` for whether the microphone
is at fault.

### What kind of voice it is

Separate from naming, and layered above it: every voice carries a **kind** —
`person`, `media`, `ignored`, or nothing yet. It lives on the voice, not on
the clip, so classifying one voice settles every recording it has ever
appeared in and every one it appears in later.

| kind | means | in the queue? | still collects? |
|---|---|---|---|
| **person** | somebody in the room | yes, until named | yes |
| **media** | a voice off a screen, worth recognising | hidden by default | **yes** |
| **ignored** | a TV in the next room, a stranger on a phone | hidden | **yes** |
| *(unset)* | not yet decided | yes | yes |

**A kind never stops a voice being collected**, and that rule was bought the
hard way. Tagging a voice "it's a video" used to quietly end it: `_references`
admits named people only, and the unknown-cluster path excluded media, so an
unnamed media voice was in neither — every later occurrence arrived as a fresh
stranger. Tag fifty video voices and you get fifty clusters today and fifty
more next week, and naming one later renames a single fragment of it.

The objection that fixed it was the owner's, and it is the right way to think
about the whole feature: he would not use a label meaning "doesn't matter" if
it stopped that voice being labelled properly some other day. So nothing is
deleted and nothing stops accumulating. A voice set aside today can be named
next month and the evidence is intact — naming it then labels everything it
gathered in the meantime.

What a kind *does* change is trust. Media can never confer a name (that is
`_references`' job, and it reads names, not kinds), speech from a media voice
is never written down as something the wearer said or committed to, and a
voice with no kind yet is not trusted for extraction either — an unclassified
voice is an open question, not a person.

Set it from the voice queue, or over the tools with
`set_voice_kind(person_id, kind)`.

## Reading it back as sentences

A thirty-second clip is a transport unit. It cuts wherever thirty seconds
happened to land, which is usually mid-sentence, so one thought arrives as
two or three rows with the speaker's name repeated on each — and everything
downstream inherits the fragments. `web/threads.py` undoes that in two
passes, kept separate because they fail differently.

**Stitching** puts one person's continuing speech back together, and is
purely mechanical: same speaker, gap under `JOIN_GAP` (2.0 s — a breath and
a thought; four seconds is the other person deciding not to speak), nothing
suspicious in between. A unit stops at `MAX_SECONDS` (120) or `MAX_WORDS`
(150), because without a cap somebody reading aloud becomes one wall of text
with no handle on it, which is the problem this exists to fix rather than
cause. Across a clip boundary two diarized slots are called the same person
at `SAME_VOICE` (0.60) — measured on this archive's own slots at median
0.655, p10 0.505, so about a tenth of genuine same-person pairs stay split.
That is deliberate: a missed join costs a seam, and a wrong one puts words
in somebody's mouth.

**Sectioning** finds where the subject changed, which is a judgement rather
than a rule. It is TextTiling — old, cheap, and needing no model: compare the
run of units before each gap with the run after, and score the dips by
*depth*, how far the similarity fell from the peaks either side, rather than
by absolute value. A conversation that stays on one subject is uniformly
similar and one that wanders is uniformly less so, so a fixed threshold
would cut the second to ribbons and the first not at all. It reuses the
sentence embeddings the archive has already computed, so it costs nothing.

`MIN_DEPTH` is the floor underneath the ranking, and it is the number that
was wrong for a long time. It was 0.08, set against synthetic vectors in a
test, and real conversation is far noisier than that. Measured over this
archive — 3,852 gaps across 62 conversations, median depth 0.047, p90 0.241,
p95 0.316 — 0.08 called **38% of all gaps** a change of subject, a new
section every 1.3 minutes, and cut a single exchange into three:

    [subject] 1 unit | What is that sound?
    [subject] 1 unit | High-pitched, like, cicada sound.
    [subject] 1 unit | I think it's coming from the air conditioner.

At 0.30, a little under p95, that stays one section and an 89-unit
conversation resolves into four. About one section per fourteen units, four
minutes — roughly how often a subject really changes.

A silence of `hard_gap` (180 s) is a boundary whatever the words did. Three
minutes of nothing is a different sitting, and no amount of similarity across
it means the two halves belong together. That is a separate question from
where one *conversation* ends, which is `index_db.CONVERSATION_GAP`.

Prefer `search_units` over `search`: a transcript line is whatever fell
inside one clip, median seven words; a unit is the sentence with the clip
boundary undone.

## Searching by meaning

Keyword search finds a conversation only if you remember a word from it — "the
bit about the battery connector" finds nothing unless somebody said
"connector", and nothing at all when the transcriber heard the word
differently. Meaning search finds the subject and drifts past exact terms: a
name, a part number, a figure, all of which carry little semantic weight.
They fail in opposite directions, so the archive runs both.

Segments are embedded with Ollama's `nomic-embed-text` (768 dimensions),
local like everything else, and stored in `data/semantic.db` in a
**sqlite-vec** `vec0` table with cosine distance. Voiceprints deliberately do
*not* go through this: those compare against one reference vector per enrolled
person, so that search is already trivial and an index would add moving parts
for nothing. What grows without limit is the transcript, and that is what is
worth indexing.

`hybrid()` fuses the two rankings with **reciprocal rank fusion** — each hit
scores `1 / (K + rank)`, K = 60 — which needs only the orderings and not the
scores. That matters: a cosine distance and an FTS5 rank are not on any common
scale, so any weighted sum of them would be an invented number. Something both
methods rank highly rises above something either ranks first alone, which is
the behaviour worth having. Fusion takes the *best* rank per clip rather than
one contribution per matching line, so a clip with several near-matching lines
cannot out-rank a better one by volume.

## Custom words

Names, jargon and drug names are what a general transcriber gets wrong, so the
**People** tab takes a word list, and everyone you enrol is added to it
automatically. Terms are applied **after** transcription. A single mangled word
is matched fuzzily, so *"the amoxicilin script"* comes back as *"the
Amoxicillin script"*. Runs of two or three words are re-joined only when their
letters match a term **exactly** — *"adp cm"* becomes *"ADPCM"*, *"data slayer
youtube"* becomes *"Data Slayer YouTube"*.

> That rejoin used to be fuzzy too, and a wrong rejoin does not mis-spell a
> word, it deletes one: *"the boss well knows"* became *"the Boswell knows"* and
> *"ryan longed for it"* became *"Ryan Long for it"*. Three of fourteen ordinary
> phrases were rewritten that way, and the risk grew with every person enrolled,
> because names are exactly the words that collide with ordinary ones.

> **Decode-time boosting is deliberately not used.** Passing the word list as
> `hotwords` or `initial_prompt` is the obvious approach and it loses audio.
> Measured on a 45-second recording: plain decoding produced two segments
> covering the whole clip; with boosting it produced one and silently dropped
> sixteen seconds of speech. Conditioning the decoder on a bare word list makes
> it treat some chunks as containing nothing. Correcting afterwards fixes the
> same mistakes and cannot make audio disappear.

Correction is deliberately conservative: only terms of five characters or more
are fuzzy-matched, and phrase merges need a closer match than single words.
*"He met Foreman at the office"* is left alone, which is the point — a wrong
correction is worse than a missed one.

Enrolled people are added to the list automatically, since their names are
exactly the words that get mangled.

Changing the list rebuilds the ASR model, which takes a few seconds, and applies
to clips transcribed from then on. Re-transcribe an older clip to apply it there.

## Power

Rough budget while streaming, on a device that has to run all day:

| | |
|---|---|
| BLE connection and notifies | ~5–8 mA |
| PDM microphone | ~1 mA |
| Status LED at full brightness | ~2 mA |
| IMU at 416 Hz (tap detection) | ~0.5 mA |

The LED being a quarter of the microphone-and-radio budget is why it is
controllable, and why **blink** beats **dim** — see below.

**The microphone is powered down when capture is disarmed.** Nothing is being
recorded then, and it is around 1 mA. It restarts, with its gain reapplied,
when capture is armed again.

**Battery voltage** is read through the board's 1M/510k divider against the
3.0 V internal reference, with `VBAT_ENABLE` driven low only for the reading.
Percentage comes from a breakpoint table rather than a linear map, because a
lithium discharge curve is flat through the middle and a linear reading would
be badly wrong for most of the cell's life.

> The voltage reading has only been exercised on USB power so far. Check it
> against a multimeter once a cell is attached and adjust `VBAT_DIVIDER` if it
> reads high or low.

**Charge current** defaults to 50 mA, which is a ten-hour charge for a 500 mAh
cell. The BQ25101's HICHG pin selects 100 mA, exposed as a switch. Only enable
it on a cell rated for that current.

## Status light

See [What the status light means](#what-the-status-light-means) for the
current vocabulary; the rest of this section is about power and brightness.

The LED is roughly 2 mA against a whole-device budget near 8 mA, so it is worth
controlling. Brightness is real PWM — average current tracks duty cycle almost
exactly, so 10% brightness costs about 10% of the current, and it is not burnt
off as heat.

**Blinking is the default.** A 25 ms flash every 3 seconds is under 1% duty
with no PWM running at all, which beats any practical dim setting while still
showing the device is alive and what it is doing. Leaving the LED lit costs
roughly a quarter of the whole device budget for an indicator nobody watches
most of the time, so steady is available but is not the sensible default for
something meant to run all day.

Dimming has a floor: the PWM peripheral itself draws roughly 50–100 µA, so
below a few percent it costs more than the light does. Off costs nothing.

## The agent

Transcripts are reviewed by a local LLM without being asked, and whatever is
worth keeping is filed as a task, a calendar event, a durable fact or a note.
Everything lands in `data/agent/*.jsonl` and shows up under **Notes**.

**It waits for the conversation to end rather than firing per clip.** Clips are
30 seconds, which is half a sentence with no context; reasoning over that
produces sixty disconnected passes instead of one useful one. Transcripts
accumulate and the agent runs after 90 seconds of quiet — or after 15 minutes
regardless, for someone who does not stop talking.

Items can be removed individually from the Notes tab, or cleared in bulk —
optionally just one kind, so "delete every note but keep the tasks" is possible.

Model defaults to `gpt-oss:20b`. It is not the strongest option available, but
it is ~13 GB and fits beside Whisper's ~9 GB on a 24 GB card; `glm-4.7-flash`
is the better MoE and at 19 GB the two cannot coexist. Any tool-capable Ollama
model can be selected from the Notes tab.

From a single 35-second test conversation it produced three tasks, one calendar
event and two facts, correctly separating "order a battery" from "order a
charger rated for 100 mA" and attributing each to the speaker who said it.

## Correcting transcripts

Tap any line to fix the words. Corrections are safe: voiceprints come from
audio embeddings and the waveform and split both key off timings, so none of
them care what the words say. The model's original wording is kept alongside
the correction, and the whole clip can be reverted.

The one thing that would destroy a correction is re-transcribing over it, so an
edited transcript is marked: bulk transcription skips it, and re-transcribing a
single clip returns 409 until you explicitly confirm.

Naming works at two levels, because misattribution has two different causes:

- **A speaker chip** names every line of that voice in the clip, and separately
  tries to add the audio to that person's voiceprint. **The name always
  applies** — saying who someone is never fails. Enrolment keeps its quality
  checks, and when a clip is unsuitable the name still sticks and the interface
  says why, offering to add it anyway. A name set by hand is treated as a
  correction, so re-transcribing asks before discarding it.
- **A line's own name** applies to that line only and does not touch the
  voiceprint database, which is deliberate: an embedding describes a whole
  diarized cluster, so enrolling from one misattributed line would teach the
  wrong voice.

## Using an Omi as a recorder

An [Omi](https://github.com/BasedHardware/omi) CV 1 works as a Boswell
recorder — **on its own, or alongside the device this project builds**. If you
own one already, that is the whole hardware requirement. It
connects with no pairing and no authentication, its GATT table matches their
open-source firmware, and its Opus is byte-identical to this project's -- 20
ms frames, 16 kHz, 32 kbps, CELT restricted low delay -- so the audio needs
no translation. Their codec 21 means Opus at 20 ms; 20 is the devkit's 10 ms.

Pair it on the **Device** page: *Recorders → Look for recorders → Pair*. The
device has to be advertising, so disconnect it from the Omi phone app first —
only one connection exists at a time. Everything after that is automatic.

From a terminal, if you prefer:

    uv run host/omi_capture.py --scan       # find one
    uv run host/omi_sync.py --info          # what it has stored
    uv run host/omi_sync.py --discard       # drop what it holds, unread
    uv run host/omid.py                     # sync, then stream, and keep going

`omid` is the daemon, and `host/omid.service` runs it. It catches up on
whatever the device stored while out of range, then streams live, then
reconnects when the link drops. Sync comes first deliberately: streaming
first leaves the stored audio behind every time somebody walks back into
range.

Two properties of their protocol are worth knowing before relying on it.

**Reading consumes.** The device advances its own read pointer as it confirms
bytes sent, so a packet handed over is gone -- asking again returns "sequence
out of range". There is no re-read and no option that avoids this. Bytes are
therefore spooled to disk and fsynced the moment they arrive, before anything
tries to decode them, so a crash costs the seconds in flight rather than
everything unprocessed.

**Only one connection at a time.** While `omid` holds the device, the Omi
phone app cannot, and the reverse. This is a replacement for that app, not a
companion to it.

### When the backlog stops coming across

There is one failure here that looks exactly like nothing being wrong, and it
is worth describing because it cost a morning. Live capture keeps writing
clips, the panel keeps saying *recording*, and meanwhile every attempt to read
the device's ring fails — `TimeoutError`, "the device did not answer the ring
query", `org.bluez.Error.InProgress`, "failed to discover services", and
`BleakDeviceNotFoundError` on a device that is connected. Hours of recorded
audio sit on the device, safe but uncollected, and nothing says so.

The cause is usually not the device, the battery, the distance or the
firmware. It is stale connection state on the *host* — the kernel and
`bluetoothd` disagreeing about what is connected, which shows up as
`bluetoothd: No matching connection for device`. A `systemctl restart
bluetooth` clears it in about fifteen seconds. Measured on the occasion that
prompted this: after the reset the ring answered in 0.1 s and 29,112 packets
came over at 89 kB/s, against 26 kB/s while the stack was sick.

Two things now happen without anyone watching.

**`omid` resets the stack itself.** The gate is the interesting part, because
sync failing on its own is just the ordinary sound of a recorder being
somewhere else, and bouncing the adapter twice an hour all day for that costs
every other Bluetooth device on the machine and fixes nothing. A wedged stack
has a specific signature — **live audio still arriving while sync alone
fails**; if the recorder were out of range, both would fail. So a reset needs
recent frames as well as repeated failures, and is rate-limited besides,
because a cure that did not work must not become a loop.

**The interface says so**, across the whole page rather than as a figure on a
device panel, because "why are my clips not showing" is not a question anyone
asks on the device panel. The ring reading goes stale at exactly the moment it
starts mattering — it comes from the sync that is failing — so the age of the
reading is part of the sentence rather than a caveat behind it: *"81 seconds,
when it was last reachable, 2.4 hours ago"*, not *"81 seconds"*.

Two traps worth knowing if you ever debug this by hand. The RSSI in
`bluetoothctl info` is a cached advertisement value, not the live link; it
read −87 dBm while the actual connection was −61 dBm, which is healthy, and
sent a whole investigation down a signal-strength blind alley. Read the real
one from the controller with `hcitool cmd 0x05 0x0005 <handle-lo> <handle-hi>`
— the last byte is signed dBm. And recovered clips are written with the time
they were *captured*, so they never appear as new files, do not turn up in a
search for recent modification times, and sort into the past in the interface.
A successful recovery can look like it did nothing.

Offloaded audio carries real timestamps -- the device stamps what it stores.
Its live stream does not, carrying only a packet counter, so those clips are
written `time_known: false` and placed by arrival. The device this project
builds knows the time on both paths, because the host tells it.

Both recorders write into one archive, told apart by `device_id` in every
times record. That matters more than it sounds: de-duplication keys on
`(device_id, boot_id, device_ms)`, and a boot id is sixteen random bits --
two recorders in one house collide on one sooner than feels possible, and
what they would merge is audio from two different rooms.

## What Omi does differently

[Omi](https://github.com/BasedHardware/omi) is the closest prior art: the same
nRF52840, the same problem. Reading their firmware settled several questions.

**They vendor libopus and initialise it statically.**

```c
static uint8_t m_opus_encoder[OPUS_ENCODER_SIZE];   /* 10916 bytes */
static OpusEncoder *const m_opus_state = (OpusEncoder *) m_opus_encoder;
opus_encoder_init(m_opus_state, 16000, 1, OPUS_APPLICATION_RESTRICTED_LOWDELAY);
```

`opus_encoder_init` on memory the caller owns, never `opus_encoder_create`.
`create` reaches for `opus_alloc`, and on a build with no allocator the encoder
quietly fails to link — which is exactly what happened here.

**They run Opus at 32 kbps, 16 kHz, 20 ms frames.** That is the same bitrate
this firmware already spends on 8 kHz ADPCM. So Opus is not a bandwidth saving
at their settings; it is roughly double the audio bandwidth for the same cost.
That matters more for speaker identification than for battery, since voiceprints
depend on spectral detail that 8 kHz throws away — and identification is the
weakest part of this system: within a recording it is reliable, across days it
fails outright. Whether the capture path is what causes that is the one open
question left, and `tools_speaker_diag/capture_path.py` has the protocol.

**Their audio buffer is 16000 samples, one second.** Arrived at here
independently while chasing a click in flash-buffered recordings: a NOR sector
erase blocks long enough that anything shorter overruns.

**They build on Zephyr.** That is the real obstacle to Opus here. libopus
flattens into an Arduino library and compiles, but Arduino cannot pass per-
library defines, only puts `src/` on the include path, and the resulting
artifacts could not be measured with any confidence. Under nRF Connect SDK,
Opus is a supported module and none of that applies. Opus is a good reason to
finish the move to Zephyr rather than a reason to fight the Arduino build.

## Roadmap

**Done since this list was written**, kept here because the list claimed
otherwise for a while:

- **Opus encoding.** Shipped on the Zephyr firmware — `opus-1.2.1` vendored
  under `src/lib/`, encoded in `src/codec.c`, 20 ms frames at 16 kHz. The
  entry used to say the obstacle was the Arduino build; the Arduino sketch is
  not the firmware this runs, so that was an obstacle to something nobody
  uses. Boswell's Opus is byte-identical to the Omi's, which is why audio
  from either needs no translation.
- **Reading the archive from a model.** `host/boswell_mcp.py` and
  `host/boswell_cli.py` — the review workflow, the writers, and the search
  tools. See "Who does the thinking".

**Still open:**

- Step counting and activity detection — hardware features of the
  LSM6DS3TR-C, at almost no CPU or code cost
- Rolling long-term memory across conversations. Partly built: facts, tasks,
  events, notes and topics are stored and searchable, and a reviewing model
  writes them. What does not exist is anything that carries a subject across
  conversations — every review still starts from nothing.
- Phone app to replace the laptop as the BLE host
- Enclosure and dock

---

## License

Apache-2.0. See [LICENSE](LICENSE).
