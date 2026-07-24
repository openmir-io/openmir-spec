# OpenMIR

OpenMIR is the specification for **MIR — Model Intermediate Representation**,
a protocol-agnostic, canonical representation of an LLM request/response
exchange. It is the shared contract that lets a gateway, SDK, or tool speak
to any LLM client protocol and any LLM provider protocol without writing a
dedicated converter for every pair.

MIR was extracted from [miroxy](https://github.com/openmir/miroxy), an LLM
API gateway, where it is the internal IR (`core/ir/`) that every downstream
(client-facing) and upstream (provider-facing) adapter converts to and from.
This repository documents MIR on its own, independent of any single
implementation, so other gateways, SDKs, and tools can adopt the same
representation and interoperate.

---

## The problem MIR solves

Every LLM provider — Anthropic, OpenAI, Gemini, AWS Bedrock, DeepSeek, GLM,
Grok, and the growing list of OpenAI/Anthropic-"compatible" relays — encodes
the same underlying concepts differently:

- A message is a `messages[]` array in one API, a `contents[]` array in
  another, each with different role names and content-block shapes.
- Tool/function calling has different names for the same three concepts
  (tool definition, tool call, tool result) and different rules for how a
  single response can carry several.
- Streaming deltas are chunked, framed, and terminated differently — SSE
  `event:`/`data:` pairs, newline-delimited JSON, or binary event frames
  (e.g. AWS EventStream).
- "Thinking" / extended-reasoning content is modeled inconsistently, and
  some providers require an opaque signature to be echoed back verbatim on
  the next turn.
- Usage/token accounting, error codes, and rate-limit signaling all differ.

Without a shared intermediate form, supporting **N** client-facing protocols
against **M** upstream providers requires **N × M** bespoke converters — and
every new provider or client means touching all of the others. This is the
integration cost MIR is designed to eliminate.

## What MIR defines

MIR is a set of canonical types for the full lifecycle of one LLM exchange,
independent of any wire format:

- **Message envelope** — role + an ordered list of typed content blocks
  (text, image, tool use, tool result, thinking/reasoning).
- **Streaming event model** — block start/delta/stop events and incremental
  usage updates, so a stream can be re-encoded into any target protocol's
  own framing without buffering it into a full response first.
- **Tool calling** — tool definitions, tool-use requests (including
  parallel calls), and tool results, normalized to one shape regardless of
  how the source or target protocol names or nests them.
- **Reasoning/thinking blocks** — including provider-specific signatures
  that must round-trip unchanged, modeled as opaque payloads MIR carries
  but does not interpret.
- **Usage accounting** — input/output/cache token counts in one schema.
- **Normalized errors and status** — rate limiting, overload, invalid
  request, and auth failures reduced to a small common set of conditions
  that routing and retry logic can act on uniformly.

MIR intentionally does not try to model every vendor-specific field. Fields
outside its scope pass through as opaque, provider-scoped payloads rather
than being dropped — MIR defines the common shape, not a lowest common
denominator.

## How MIR unifies LLM model routing

Each client-facing protocol needs exactly **one** decoder, from its wire
format into MIR. Each upstream provider needs exactly **one** pair of
converters, MIR-to-wire and wire-to-MIR. That reduces the integration
surface from N × M to N + M: adding a provider means writing one adapter
against MIR, not one adapter per client protocol it should be reachable
from — and vice versa for adding a client protocol.

Because routing, retries, credential/key selection, and fallback all operate
on MIR rather than on any specific vendor payload, a single logical request
can be matched to Gemini, Anthropic, Bedrock, or any other configured
provider interchangeably, by name-based rules, with no per-pair glue code.

**Passthrough is the deliberate exception.** When a client's own protocol
already matches the target provider's protocol, the raw request bytes and
headers can be forwarded verbatim instead of round-tripping through MIR —
preserving protocol details (like Anthropic's `anthropic-version` header)
that a canonical representation has no slot for. Passthrough is an
optimization on top of MIR, not a replacement for it.

## Architecture

Any client — a raw HTTP caller, or an agent like Claude Code, Codex, or
OpenCode — speaks whatever protocol it already knows. The gateway decodes
that request into MIR once, then encodes it into whichever backend model's
wire format the routing rule points at:

```mermaid
flowchart LR
    subgraph clients["Clients — any protocol"]
        direction TB
        raw["Raw HTTP client<br/>(curl / SDK)"]
        cc["Claude Code"]
        codex["Codex"]
        oc["OpenCode"]
        other["... other agents/tools"]
    end

    subgraph gateway["OpenMIR gateway"]
        direction TB
        down["Downstream adapters<br/>(Anthropic / OpenAI / OpenAI-Responses / ...)"]
        mir(["MIR<br/>Model Intermediate Representation"])
        up["Upstream adapters<br/>(Gemini / Anthropic / Bedrock / DeepSeek / GLM / Grok / ...)"]
        down -- decode --> mir
        mir -- encode --> up
    end

    subgraph providers["Backend models"]
        direction TB
        gemini["Gemini"]
        anthropic["Anthropic"]
        bedrock["AWS Bedrock"]
        deepseek["DeepSeek"]
        glm["GLM"]
        grok["Grok"]
    end

    raw --> down
    cc --> down
    codex --> down
    oc --> down
    other --> down

    up --> gemini
    up --> anthropic
    up --> bedrock
    up --> deepseek
    up --> glm
    up --> grok

    classDef mirNode fill:#7c9eff,stroke:#4a5ea8,color:#0b0d12,font-weight:bold;
    class mir mirNode;
```

The client's identity and protocol are irrelevant past the downstream
adapter — MIR is the only thing that crosses the boundary into routing,
retry, and the upstream adapters. Any client protocol can therefore reach
any backend model without a dedicated integration for that specific pair.

---

## Status

This repository is a specification, not an implementation. It exists to
describe MIR independently so other projects can implement it. The
reference implementation lives in
[miroxy](https://github.com/openmir/miroxy).

## Relationship to miroxy

Miroxy is the reference gateway built around MIR. Its `core/ir/` package is
the current canonical Go implementation of the types described here; this
spec is written to eventually diverge from any single language binding.
