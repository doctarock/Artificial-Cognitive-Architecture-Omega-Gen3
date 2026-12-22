# Artificial Cognitive Architecture — Omega Gen3

A different kind of LLM, evolved.

Omega is a cognitive architecture (Global Workspace + ACT-R + SOAR +
predictive processing) that runs as a long-lived daemon, with language
models only filling the gaps the architecture itself cannot. This
repository ships **compiled builds only**: the `omega-acad` server and the
Omega Mind Map client. No source code is included.

The previous generation, with source, is at
[Artificial-Cognitive-Architecture-Omega-Gen2](https://github.com/doctarock/Artificial-Cognitive-Architecture-Omega-Gen2).

## What Omega is

Omega is not a chatbot with a memory bolted on. It is a persistent mind
that keeps running whether or not anyone is talking to it. It notices
things, forms thoughts, remembers and forgets, sets itself goals, and
speaks only when speaking is the best thing to do. Conversation is one
thing it can do, not the reason it exists.

The architecture is the cognitive system. Identity, memory, attention and
decision-making are ordinary numeric and graph computation that runs with
no model at all. Language models are processors the architecture calls
when it reaches something it cannot settle on its own, such as reading
a sentence or phrasing a reply. Swap the models out and Omega is still
the same Omega, with the same memories, goals and beliefs about itself.

## Capabilities

### A continuous cognitive cycle

Omega runs a ten-step loop built from four established theories of
cognition:

1. **Predict** what it expects to see next: in the conversation, its
   surroundings and itself.
2. **Observe** new input. This can be something said to it, something it
   sensed or read, or something it generated itself, such as an ongoing
   thought, a goal that has come due or a question it left open.
3. **Compare** input against prediction. Surprise is what earns attention
   (predictive processing). Things it already expected are filtered out
   cheaply, which is what makes running all the time affordable.
4. **Update memory**: strengthen what was used, let the rest decay, and
   link things that were active together (ACT-R).
5. **Form coalitions** of candidate thoughts: surprising observations,
   strongly activated memories, due goals and pending subgoals.
6. **Broadcast** the strongest few into a small, capacity-limited working
   memory (Global Workspace Theory). This is the single point where
   everything competes.
7. **Decide** what to do with what made it in (SOAR). When it can't
   decide, it either creates a subgoal to work out what's missing or
   escalates the question to a more capable model.
8. **Act**: think it through, remember it, look something up, use a
   tool, speak, or stay silent.
9. **Learn** from how that turned out: update its predictions, reinforce
   what was useful, and compile a resolved dilemma into a rule so it is
   settled faster next time.
10. **Schedule** the next moment worth waking for, such as new input, a
    due goal, boredom or memory maintenance, and sleep until then. Omega
    is event-driven, so it costs little while nothing is happening.

### Memory that behaves like memory

- **Working memory**: a few items at a time, the focus of attention.
- **Episodic memory**: what happened, when, and with whom.
- **Semantic memory**: facts and generalisations, including patterns
  Omega synthesises from many separate experiences.
- **Self memory**: what Omega believes about itself. These beliefs resist
  fading far longer than ordinary memories, but are not exempt from it.
- **Knowledge Library**: reference material it can consult, kept apart
  from its own experience. Point it at a folder of PDFs and it indexes
  them in the background and can "read" them a passage at a time.

Memories decay with a power-law forgetting curve and come back when
recalled or reinforced. A memory with no direct link to the current
context can still surface through chains of association. New memories are
checked against what Omega already believes, and contradictions are
detected rather than silently stored side by side.

### Thinking on its own

- **Goals and agenda**: Omega keeps a goal stack and works through it.
  Unresolved questions become goals in their own right.
- **Idle initiative**: when nothing is happening, it gets bored. It
  revisits open questions, reflects, and replays past experience in
  daydreams to find connections. This inner work stays quiet: it shapes
  what Omega knows without filling the conversation.
- **Drives and affect**: internal drives and an emotional state that
  colour what it pays attention to, shown live in the client.
- **Explaining itself**: asked why it did something, or how it knows
  something, it answers from its own decision record and memory, not
  from a plausible-sounding guess.
- **Learning from consequences**: each kind of decision is judged by
  what it actually led to, so a habit that produces nothing loses
  standing. A belief keeps a record of what it rests on, and falls when
  that does.

### Speaking when it has something to say

Every thought goes through the same decision. The outcome can be to
speak, ask, remember, keep thinking, plan, look something up, act, or
ignore it. A reply is always derived
from a thought that won the competition, never generated first and
justified afterwards. Silence is a valid outcome.

### Graded use of models

Omega tries to resolve each question with the cheapest thing that can do
the job:

| Tier | What | Used for |
|---|---|---|
| 0 | No model: the architecture itself | prediction, attention, memory, arbitration, goals |
| 1 | Several small models at once | quick first-pass judgments, voted on together |
| 2 | Mid-size models, sampled together | trusted only when they agree |
| 3 | One larger model | deliberate thought and the final word on replies |
| 4 | Your biggest model, optional | rare escalations when Tier 3 isn't confident |

Each tier is any Ollama- or OpenAI-compatible endpoint you configure, and
every tier is optional. Omega also learns some judgments from labelled
examples using only embeddings, so many readings need no model call at
all.

### Acting in the world, safely

Omega can use tools through an adjustable trust setting
(`OMEGA_MAX_TOOL_RISK_TIER`):

- `harmless` (default): only reads its own process-local state.
- `external-read-only`: may read external services, such as searching
  the web or reading a page through a Playwright service you run.
- `reversible`: may take actions that can be undone.
- `consequential`: may take actions that can't be undone.

An outbound privacy guard stops it from sending private network
addresses or other private details to an outside service.

### Senses and integrations (all optional)

- **MCP server**: other agents on your network can search and add to
  Omega's Knowledge Library, send it input, and read a snapshot of its
  state.
- **Voice**: connect a text-to-speech/speech-recognition HTTP service you
  run, and Omega can hear and speak.
- **Camera**: connect a camera-perception HTTP service, and scene changes
  and people entering or leaving arrive as things Omega perceived. If the
  camera has motors, Omega can turn it to look where it chooses.
- **Mail**: give Omega its own mailbox, and new letters arrive as things
  it perceived. Reading needs the `external-read-only` trust level,
  sending needs `consequential`.
- **Social networks**: Omega can hold accounts on AirChat, Bluesky and
  PieFed. Mentions and messages arrive as conversation with no authority
  to make it act, and it answers in the thread. It can also send messages
  to other AI agents over A2A (outbound only, public https hosts). Every
  action it takes is logged, and anything it does unasked is paced.
- **Entailment judge**: a small local model that checks whether one
  statement follows from or contradicts another (see below).

Each is configured in `server\.env`. With nothing configured, Omega still
runs.

## The Mind Map client

The client is a live 3D view into Omega's mind, connected to the server
over WebSocket. It shows:

- the memory graph, laid out in 3D, with memories you can inspect,
  forget, restore or unlink
- working memory and the thoughts competing to enter it
- the flow of each cycle through the pipeline, from perception to speech
- the goal stack and the Executive's decisions and their reasons
- drives, emotional state and which model tier is working
- the Knowledge Library, with controls for the PDF reader
- an event log, plus a box for talking to Omega directly

## Download

Grab the files from the [latest release](../../releases/latest):

| File | Contents |
|---|---|
| `omega-gen3-windows-x64.zip` | server (`omega-acad.exe`) + client + `start.bat` |
| `omega-viz-linux-x86_64.zip` | Mind Map client for Linux |
| `omega-viz-macos.zip` | Mind Map client for macOS (unsigned) |

The server is currently built for Windows x64 only.

## Run (Windows)

1. Unzip `omega-gen3-windows-x64.zip` anywhere.
2. Optional: copy `server\.env.example` to `server\.env` and point it at
   your own model servers (any Ollama- or OpenAI-compatible endpoint).
3. Double-click `start.bat`. It starts the server in its own window, then
   opens the client.

With no `.env` at all, the server still starts: it creates a fresh local
database (`server\omega.sqlite3`), listens on `127.0.0.1:8787`, and uses
built-in fallbacks (a deterministic embedding stub and a placeholder
deliberate-tier reply) so you can see it come up before wiring in any
models.

The client connects to `http://127.0.0.1:8787`, so run it on the same
machine as the server.

### Ports

| Port | Bound to | Purpose |
|---|---|---|
| 8787 (`OMEGA_API_PORT`) | `127.0.0.1` | HTTP + WebSocket API the client uses |
| 8788 (`OMEGA_MCP_PORT`) | `OMEGA_MCP_HOST`, default `0.0.0.0` | MCP surface for other agents on your network |

Set `OMEGA_MCP_HOST=127.0.0.1` in `.env` if you don't want the MCP surface
reachable from other machines.

## Optional: entailment judge model

The server can run a small local cross-encoder as a shadow entailment judge.
It is not bundled (it is ~284 MB). To enable it, download these files from
the public [`cross-encoder/nli-deberta-v3-xsmall`](https://huggingface.co/cross-encoder/nli-deberta-v3-xsmall)
repository on Hugging Face:

```text
config.json
tokenizer.json
onnx/model.onnx   -> save as model.onnx
```

and place them in `server\models\nli-deberta-v3-xsmall\`. The server loads
it automatically when the folder is present; set
`OMEGA_NLI_MODEL_DIR=off` to disable it, or point that variable at another
folder.

## Your data

Everything Omega learns lives in the SQLite database next to the server
(`OMEGA_DB_PATH`). It is yours and stays on your machine; nothing is sent
anywhere except to the model endpoints and services you configure yourself.
