# FujiGPT

**An AI chat client for Atari 8-bit computers, powered by FujiNet.**

FujiGPT turns a stock Atari XL/XE into a chat terminal for modern large
language models. It speaks the OpenAI-compatible chat API, so it works
with **ollama**, **LM Studio**, **llama.cpp server**, **OpenRouter**,
**OpenAI** itself, and anything else that implements
`POST /v1/chat/completions`.

Tested on real hardware: stock 130XE and 800XL with GTIA2RGB FPGA companion board.

[![YouTube presentation](https://img.youtube.com/vi/eMSXq7p_vbI)/0.jpg)](https://youtube.com/shorts/eMSXq7p_vbI)]

---

## Features

- **Multi-turn conversations** with auto-trimmed history; the whole
  context window is resent with each request and a meter on the
  separator line shows `used/total` bytes of conversation memory.
  On a 130XE (or PORTB-compatible expansion) the history lives in
  **extended memory** - up to 64 KB of context, detected automatically
  at boot; plain 64 KB machines fall back to a base-RAM pool.
- **4 endpoint profiles**, switched with one key (SELECT), each with its
  own URL, model, API key, assistant name *and system prompt* - so each
  slot can be a different assistant with a different personality.
  Configuration persists in **FujiNet appkeys** (on the FujiNet's SD
  card): no DOS, no writable disk, no config files needed.
- **HTTPS support** - TLS is terminated by the FujiNet's ESP32, so even
  api.openai.com works from a 1.79 MHz 6502.
- **UTF-8 to ATASCII sanitizer**: diacritics are mapped to base letters,
  typography (smart quotes, dashes, ellipsis) to ASCII, emoji dropped,
  ATASCII-unsafe characters replaced. Handles multi-byte sequences split
  across network chunks, `\uXXXX` escapes and surrogate pairs.
- **GTIA2RGB auto-detection**: with the FPGA companion present the UI
  runs in 80x23 (COL80 mode), otherwise standard 40x24 GR.0. A setting
  forces 40 columns on GTIA2RGB if preferred.
- **Rainbow title bar** (GTIA2RGB): a DLI paints a flowing hue gradient
  across the title band - and during network transfers, when the OS
  masks display-list interrupts, an immediate-VBI fallback pulses the
  colour instead, so the screen is visibly alive even while the machine
  is blocked inside SIO.
- **History viewer**: scroll back through the whole conversation (it is
  re-rendered from the history pool - no scrollback buffer needed on a
  48K memory map).
- **Code block capture**: triple-backtick fenced code in replies is
  detected and can be saved as an ATASCII listing (`.LST`) to `D1:`
  (DOS required) or to a TNFS server via the N: device; pull it into
  BASIC with `ENTER "D:PROG.LST"`.

## Four .xex variants

Each release ships four builds. **They all run on any XL/XE** - a wrong
pick is harmless (no FPGA detected -> standard 40 columns; no extended
RAM -> a smaller base pool). The choice only decides where the RAM goes:

| File                 | Best for                          | Display              | Conversation memory     |
|----------------------|-----------------------------------|----------------------|-------------------------|
| `fujigpt-xeg2r.xex`  | 130XE (128 KB) + GTIA2RGB         | 80-col colour + rainbow | up to 64 KB (banked) |
| `fujigpt-xe.xex`     | any 128 KB machine, stock video   | 40-col GR.0          | up to 64 KB (banked), biggest reply buffer (4.5 KB) |
| `fujigpt-xlg2r.xex`  | 64 KB machine + GTIA2RGB          | 80-col colour + rainbow | 2.4 KB base RAM      |
| `fujigpt-xl.xex`     | 64 KB machine (800XL/65XE/1200XL) | 40-col GR.0          | 5.2 KB base RAM         |

Rule of thumb: have a GTIA2RGB? take a `*g2r` build. Have 128 KB?
take an `xe*` build. Otherwise `fujigpt-xl.xex`.

## Requirements

- Atari XL/XE with 64 KB RAM
- [FujiNet](https://fujinet.online/) with a recent firmware (developed
  and tested against 1.6.1) and a configured WiFi connection
- optional: GTIA2RGB FPGA extension for 80-column colour text
- an OpenAI-compatible endpoint reachable over the network

## Quick start

1. Boot your chosen `fujigpt-*.xex` (via FujiNet TNFS, SD, or any loader).
2. Press **OPTION** to open settings, set the endpoint:

   | Server    | URL to enter                     | Notes                     |
   |-----------|----------------------------------|---------------------------|
   | ollama    | `http://<ip>:11434/v1`           | OpenAI-compat layer       |
   | LM Studio | `http://<ip>:1234/v1`            | enable "Serve on network" |
   | OpenAI    | `https://api.openai.com/v1`      | set `[K]` API key         |

   `/chat/completions` is appended automatically when missing. Set the
   model name exactly as the server reports it (`ollama list`, etc.).
3. `[S]` saves everything to the FujiNet, `X` returns to the chat.
4. Type. RETURN sends. Cold models can take a minute to load - the
   title bar keeps animating while the reply is on its way.

## Keys and commands

| Key / command    | Action                                              |
|------------------|-----------------------------------------------------|
| RETURN           | send message                                        |
| OPTION           | settings form (works even mid-typing)               |
| HELP             | quick reference screen                              |
| SELECT           | switch to the next endpoint profile                 |
| Ctrl+`-` (up)    | history viewer; up/down scroll, RETURN returns      |
| Ctrl+`+`/`*` (<=/=>) | move the cursor inside the input line            |
| BACKSPACE        | delete before the cursor                            |
| `/new`           | start a new conversation (clears history)           |
| `/save [n] [path]` | save code block *n* (default 1) as an ATASCII listing; default path `D1:PROG.LST`, TNFS targets like `N1:TNFS://<ip>/PROG.LST` work without DOS |
| `/set`           | same as OPTION                                      |

In settings: arrows/TAB move between fields, RETURN edits the selected
field, SELECT cycles the profile slot (in RAM — unsaved edits to other
slots survive), `S` writes all slots to appkeys, `X`/OPTION exits.

## How it works

### Transport

Each request is a `POST` to `<url>/chat/completions` through the
FujiNet **N: HTTP adapter** (which also terminates TLS for `https`
endpoints). The request body is built by a bounded JSON writer with
proper escaping; the conversation history is trimmed from the oldest
side until the request fits its buffer.

The response body is read with **plain, byte-count-clamped channel
reads** and the assistant text is extracted by a small streaming
document scanner that finds the first `"content"` string, unescapes
JSON (`\n`, `\uXXXX`, surrogate pairs), and sanitizes UTF-8 to ATASCII
on the fly — one pass, no full JSON parser, works with both compact and
pretty-printed responses.

The firmware's own JSON parsing channel is deliberately **not** used:
under real-hardware timing its drain loops interact badly with HTTP
keep-alive and its error reporting is incomplete. Several findings from
that investigation are being reported upstream to the FujiNet project.

### Hard-won SIO rules

Real SIO behaves differently from emulation. Rules encoded in the code:

1. **Never read more than STATUS reports waiting.** A read from an
   empty N: buffer is NAKed (error 144) on real hardware.
2. **Never run a WSYNC-heavy DLI during a long SIO data frame.** The
   rainbow DLI delays the SERIN interrupt enough to drop a byte at
   19200 baud; the OS then silently retries the command and FujiNet's
   reads are not idempotent - the retry is served the *next* chunk and
   data vanishes. FujiGPT gates the DLI off around transfers (and the
   OS does the same for its own reasons).
3. **Rotate N: units between requests** (N1..N4) so an aborted
   request's leftover buffered bytes can never bleed into the next one.
4. **Be patient before the first byte** - a cold ollama model can take
   a minute or two to load; connection state flags are only meaningful
   after data has started flowing.

### Display

- **80 columns** (GTIA2RGB): the FPGA is probed at boot (a `$D01E` read
  returns `$0A`), the OS ROM charset is uploaded to its font RAM in
  ATASCII order, and a COL80 mode-1 display list is built at `$B000`
  (one 4 KB block: no ANTIC boundary hazards). Foreground colour comes
  from `COLPF1` (chroma+luma), which is what makes the rainbow work.
- **40 columns**: direct writes to the OS GR.0 screen; on GTIA2RGB the
  HRBICOLOR override gives hi-res text real colour there too.
- **Rainbow band**: a DLI repaints `COLPF1` per scanline across the
  title row from a 15-hue palette. During SIO transfers the OS masks
  DLIs, so a hook on the **immediate VBI** (which is never masked)
  pulses the band colour once per frame - its hardware write is only
  visible while the OS skips the shadow-register copy, i.e. exactly
  when the machine is blocked in SIO. Two mechanisms, zero overlap.
- The keyboard is read via the K: handler vector directly - the cc65
  conio layer draws the OS cursor through `OLDADR` on every call and
  was corrupting screen bytes.

### Configuration storage

Everything lives in FujiNet **appkeys** (creator id `0x484A` 'HJ', app
`0x01`), 64 bytes per key: a header (active slot, display mode), and
per profile: name+model+bot name, URL (2 keys), API key (3 keys) and
system prompt (3 keys). All four profiles are held in RAM; switching
slots never touches storage, an explicit save writes everything.

### Memory map (48K)

| Region        | Contents                                            |
|---------------|-----------------------------------------------------|
| `$2000-$AC00` | program + buffers (network ~2.8 KB; history: PORTB banks or base pool) |
| `$B000-$B7FF` | COL80 display list + 80x23 screen                   |
| `$B800-$BC1F` | spare window: code-block pool, devicespec, errors   |
| `$BC20+`      | OS GR.0 screen (the 40-column fallback)             |

## Build variants

Features are selected at compile time; whatever a variant drops, its
memory goes into bigger conversation/reply buffers:

| Variant | Target machine     | GTIA2RGB | PORTB history | base history |
|---------|--------------------|----------|---------------|--------------|
| `xeg2r` | 130XE + GTIA2RGB   | yes      | up to 64 KB   | 1.8 KB       |
| `xe`    | 130XE              | -        | up to 64 KB   | 3 KB         |
| `xlg2r` | 800XL/65XE + GTIA2RGB | yes   | -             | 2.4 KB       |
| `xl`    | 800XL/65XE         | -        | -             | 5 KB         |

Every variant runs on every machine (features degrade gracefully) -
the split just optimizes where the RAM goes.

## Source code

I will release the source code later, right now it's in no shape for public release.

## Roadmap

- Bootable ATR with DOS so `/save` works out of the box.
- SSE streaming revival (the parser is written and tested; it awaits a transport that behaves on real SIO).
- FujiGPT Agent - so LLMs can perform PEEK/POKE operation directly on hardware!
- Upstream fixes/reports to FujiNet firmware & library (I already opened 5 issues on FujiNet Firmware and FujiNet Lib repos).

## Special thanks

[FujiNet](https://github.com/FujiNetWIFI) project.
