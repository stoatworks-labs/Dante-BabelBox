# Yamaha SCP, from R Remote 6.0.0

Static reverse-engineering of Yamaha's **R Remote** (`/Applications/R Remote.app`,
v6.0.0, 2025-03-04, Qt, x86_64, **not stripped**) — the console-less controller for
R-series head amps.

**The headline: R Remote does not use the `MBC` block.** It controls Rio preamps
over **SCP, an ASCII-addressed command protocol carried on plain TCP**. There are
two independent control paths into a Rio, and this project has so far only known
about the harder one.

| Path | Controller | Transport | Evidence |
|---|---|---|---|
| `MBC` block in ConMon vendor messages | a QL/CL console | UDP multicast, `224.0.0.232:8705` | [captured, write-proven on a Rio](yamaha-ha-remote-over-dante.md) |
| **SCP** | **R Remote (software, no console)** | **TCP** (`VCOM::VComTcpClientSocket`) | this document |

For BabelBox's purposes the SCP path is dramatically better, for reasons in
"What this means for the bridge" below.

## Provenance

Static analysis only — the app was never run, and no Rio was present. Recovered
from the Mach-O symbol table (11 673 symbols, C++ names intact) and from XML
parameter schemas embedded as string literals. The schemas are archived verbatim
at [`evidence/rremote-600-scp-schemas.xml`](evidence/rremote-600-scp-schemas.xml)
(18 blocks, three device families).

Confidence is **[HIGH]** for anything read directly out of the embedded schemas —
they are the app's own machine-readable contract, not inference. Wire framing is
**[OPEN]** as far as this analysis goes: no capture was taken, so how a `SET` is
serialised on the socket is not established here.

> **Since then (2026-12-10):** the port and the framing are known from two other
> places, neither of them a Rio on this bench. See
> ["The port and the framing, from elsewhere"](#the-port-and-the-framing-from-elsewhere).

## The protocol

`SCP::ScpBaseClient` / `SCP::ScpClient`, with a command set built by
`ScpClientCommandFactory*`:

```
DEVINFO DEVMODE DEVSTATUS EVENT
GET GETN GETT  SET SETN SETR SETT
PRMINFO PRMNUM  LISTITEM LISTITEMNUM
MTR MTRINFO MTRNUM MTRSTART MTRSTOP
SCPMODE  SSCURRENT SSINFO SSNUM SSRECALL SSUPDATE
```

Addresses are strings — `ScpBaseClient::getIndexFromAddress(unsigned int&,
YString const&)` resolves an address to an index — of the shape seen in the
binary's own format strings, e.g. `/Current/Dev:%d/MasterWCLK_Dante:%d/Fs:%d`.

**The parameter space is discovered at runtime**, not hardcoded: `PRMINFO` /
`PRMNUM` / `LISTITEM` / `LISTITEMNUM` exist precisely so the controller can ask
the device what it has. Same architectural pattern as this project's `plugin-aes70`,
which enumerates the device's object tree rather than shipping a fixed map — and
the same benefit: there is no vendor table that can be wrong.

`scpmode` carries a `keepalive` parameter (uint32, 1 000–600 000 ms, default
10 000), so the session expects a heartbeat.

### Association

`SCP::ScpBaseClient::associate(bool, SCP::IScpConnectSequence const*)`, with
`isAssociated()` / `isNegotiated()`, and per-family sequences `RioAssoSeq`,
`RSioAssoSeq`, `RMioAssoSeq` over a base `RRmt::AssoSeq`. The sequence is a
**scripted list of SCP commands** — `AssoSeq::getCommand(SCP::ScpSequenceItem&,
unsigned int)` and `getCommandNum()` — plus address info via `getCommAddrInfo()` /
`getCommAddrNum()` and `addOffsetInfo()`.

**This bears directly on the "does a Rio accept control cold?" question.** There
*is* an association step, so control is not simply fire-and-forget. But it is an
**SCP-level association performed by a software controller**, not a console
pairing — which is the encouraging reading: Yamaha ships a supported way for a
non-console client to take control of a Rio. The command list has since been
recovered; see the next section.

## The association sequence, decoded — **[HIGH]**

Recovered from the static tables and the disassembly of
`RRmt::AssoSeq::{getCommand,getCommandNum,addOffsetInfo}` and each family's
`getCommAddrInfo` / `getCommAddrNum`.

Each family carries a table of 20-byte entries:

| Offset | Meaning |
|---|---|
| `+0` | constant **3** in all three families — a command/scope selector; exact meaning not pinned |
| `+4` | **parameter index**, essentially sequential from 0 |
| `+8` | explicit element count, used when `+16` is 0 or > 3 |
| `+12` | unused in every entry observed (always 0) |
| `+16` | **array-size selector**: `1`→32, `2`→24, `3`→8, otherwise use `+8` |

The constructor walks the table calling `addOffsetInfo(runningIndex, count)`, so
the sequence is a flat list of `(parameter, element)` pairs. `getCommand` then
resolves a flat index back into a `ScpSequenceItem` laid out as
`{ +0 = 3, +8 = parameter index, +0xc = element index, +0x10 = 0 }`.

| Family | Table | Entries | Expanded commands |
|---|---|---|---|
| Rio | `0x10023bf30` | 33 | **359** |
| RSio | `0x10023c270` | 23 | 193 |
| RMio | `0x10023c4e0` | 28 | 46 |

### It cross-validates the schema extraction

The Rio's first 19 entries line up **exactly** with the `Backup` schema's 19
parameters, array sizes included:

| Entries | Count each | Schema collection |
|---|---|---|
| 0–5 | 32 | `InCh[32]` — the six head-amp parameters |
| 6–9 | 24 | `OutCh[24]` — four parameters |
| 10–13 | 8 | `OutChAES[8]` — four parameters |
| 14–15 | 2 | `Headphone[2]` — `Mono`, `Assign` |
| 16 | 1 | `MeterSetup` — `PeakHold` |
| 17–18 | 1 | `OutputSetup` — `DelayScale`, `DelayFrame` |

The remaining 14 entries cover most of the device-level `Current`/`Dev` set —
the `1,4,4,4,1,4,4,4,1,1,1` tail matches the IP-quartet block
(`Curr*`/`Next*` address, mask, gateway) followed by `ExecMode`, `SystemStatus`,
`SyncStatus`. Three of `Current`'s 17 parameters are not subscribed.

Two independently-recovered artefacts — an XML schema in the string table and a
binary table read via disassembly — agreeing on parameter counts and array sizes
is a strong check on both.

### What association actually is

**It is a full state read, not a cryptographic handshake.** 359 commands for a
Rio, being every parameter of every channel, plus device-level state. Nothing in
the sequence resembles a challenge, a key, a token, or a pairing exchange.

That is the strongest evidence yet on the cold-accept question: association looks
like *negotiate the session, then sync all state*. A client that connects,
negotiates and reads should be able to write. It does not prove a Rio will accept
an unassociated write — but it removes the fear that a console-specific pairing
secret stands in the way.

## The Rio parameter set — **[HIGH]**

From the `Backup` schema (7 collections, 19 parameters). Array sizes are the
device's own.

### `InCh[32]` — the head amps

| Parameter | Type | Range | Default |
|---|---|---|---|
| `HAGain` | `int16_t` | **−6 … 66** | −6 |
| `48VOn` | `int8_t` | 0…1 | 0 |
| `HPFOn` | `int8_t` | 0…1 | 0 |
| `HPFFreq` | `int16_t` | 4…63 | 28 |
| `GainCompOn` | `int8_t` | 0…1 | 0 |
| `CompGain` | `int16_t` | −6…66 | −6 |

`HPFFreq` is a **table index, not a frequency** — the binary carries
`ParamTableForHpfFreq` with `m_values` / `m_floatValues` and
`paramToDispStr(int)`, so 4…63 indexes a frequency table that can be lifted from
the data segment.

### `OutCh[24]` and `OutChAES[8]`

| Parameter | Type | Range |
|---|---|---|
| `DelayOn` | `int8_t` | 0…1 |
| `DelayTime` | `int32_t` | 0…1 000 000 |
| `Polarity` | `int8_t` | 0…1 |
| `GainLevel` | `int32_t` | −9600…2400 (centi-dB, −96.00…+24.00 dB) |

Also `Headphone[2]` (`Mono`, `Assign` 0…58), `MeterSetup` (`PeakHold`),
`OutputSetup` (`DelayScale`, `DelayFrame`).

### Device level — `Current` / `Dev[1]`

`48VMasterOn`, `48VLeaderOn`, `48VActiveOn`, `MuteOn`, `WordclockFs`,
`OutputImpedance`, the Curr/Next IP quartets, `ExecMode`, `SystemStatus`,
`SyncStatus` (both 0…13).

### Change notification

A separate `Event` schema scoped `Dev[1]`, `InCh[32]`, `OutCh[24]` — the
subscription channel a bridge would consume to implement
`DeviceAdapter::subscribe()`.

## Three corrections to the MBC write-up

[`yamaha-ha-remote-over-dante.md`](yamaha-ha-remote-over-dante.md) lists as
`[OPEN]` that "pad, HPF, polarity and digital trim each correspond to one of
eight arrays under opcode `0x0722`", their widths known but their identities not,
because every observed value sat at a resting default. The schema names the real
per-channel set, and the guess list was wrong in three ways:

1. **There is no `Pad` parameter.** The R-series per-channel set has no pad at
   all. What exists instead is **gain compensation** — `GainCompOn` + `CompGain`.
2. **`Polarity` is an output parameter**, present on `OutCh` / `OutChAES` and
   absent from `InCh`. Looking for it among the input-side arrays will not find it.
3. **HPF is two parameters, not one** — `HPFOn` (`int8`) and `HPFFreq` (`int16`,
   a table index). A single array will not account for it.

The real `InCh` set is six parameters — three `int8` and three `int16` — which is
a much better fit for the observed array shapes than the guessed list, and worth
re-checking the capture against.

**One discrepancy to resolve:** the capture established `HAGain` on the wire as
**centi-dB** (`-600` == −6.00 dB); the SCP schema declares `int16_t` with range
**−6 … 66**, i.e. whole dB over the identical endpoints. Both agree on the range.
Either SCP exposes whole-dB and scales at the device, or the schema's bounds are
in display units. The capture is proven bytes for the MBC path and stays
authoritative there; this only matters when writing the SCP client.

## What this means for the bridge

The [`plugin-yamaha-mbc` sketch](plugin-yamaha-mbc-sketch.md) is blocked on a
config-shape problem: `MbcIdentity` needs `src_mac`, `dst_mac`, `sender_eui64`
and a message class, none of which fit `RDeviceConfig { id, address, port,
channels }`, plus `address` would have to mean the *local* interface.

**An SCP plugin has none of those problems.** It is a TCP client to an address and
port — exactly the shape every existing plugin already uses. Specifically it
avoids:

- impersonating a real console's MAC (and baking a captured QL1's identity into a
  public binary)
- the multicast interface-binding special case
- the "does this need Audinate DAPI?" question entirely — SCP is a plain socket
- a hardcoded parameter map, since `PRMINFO`/`PRMNUM` enumerate at runtime

It also reaches **RSio and RMio**, not just Rio: the binary carries separate
schemas and `ScpDeviceReporter_{Rio,RSio,RMio,RRmt}` classes, and `ProjSetup`
allows `Rio[24]` units in one project.

Recommendation: **prefer SCP over MBC as the Rio control path**, and treat the
MBC adapter as the console-emulation route it always was. This does not waste the
MBC work — it stays the only evidence of what a console actually puts on the wire,
which is what any future device-emulation work needs.

## The port and the framing, from elsewhere

*Added 2026-12-10.* The two things this analysis could not recover are answered
by two sources outside it. Neither is R Remote on the wire, and neither is a Rio
or Tio on this bench, so read the tags.

**1. This project's own DM3 adapter — [HIGH], for a DM3.** A month after this
document was written, `Dm3ScpAdapter`
([`crates/preamp-adapter-yamaha/src/dm3_scp.rs`](../crates/preamp-adapter-yamaha/src/dm3_scp.rs))
was validated end to end on a real DM3: **TCP 49280**, one command per line,
`\n`-terminated ASCII, replies likewise.

```
get IO:Current/InCh/HAGain 8 0          ->  OK get IO:Current/InCh/HAGain 8 0 23
set IO:Current/InCh/HAGain 8 0 12       ->  OK set IO:Current/InCh/HAGain 8 0 12 "+12"
                                            NOTIFY set IO:Current/InCh/48VOn 8 0 1 "ON"
devinfo productname                     ->  OK devinfo productname "DM3"
```

`<x>` is the 0-based channel, `<y>` is 0, errors come back as
`ERROR <command> <Reason>`, and `devstatus runmode` every 20 s holds the session.
Those are the command names this document lists (`GET`, `SET`, `DEVINFO`,
`DEVSTATUS`, `SCPMODE`), and `HAGain` / `48VOn` are the parameter names in the
Rio schema above. What that bench did not show is that an R-series box speaks
the same thing.

**2. Bitfocus's `companion-module-yamaha-rcp` — [MED], read, not run.**
<https://github.com/bitfocus/companion-module-yamaha-rcp> (Andrew Broughton, MIT;
read at commit `383ece49fb`, v4.0.1). It is an open-source client for the same
protocol, and it lists **RIO 3224/1608 D1 and D2, TIO 1608 and RSio64** as
supported devices alongside the consoles. From its source:

- One port for every model: `const RCP_PORT = 49280`. Its Bonjour query is for
  service type `ypa-scp`, TCP, so Yamaha's own name for it is SCP.
- One framing for every model: it sends `${command}\n` and splits what comes back
  on `0x0A`, accepting lines that start `OK`, `OKM` or `NOTIFY`. Commands are
  formatted `set|get <address> <x> <y> [value]`.
- It sends `scpmode keepalive <ms>` on connect and then `devstatus runmode` on a
  timer, the same pair the DM3 adapter uses.
- Its parameter lists for the stageboxes are `prminfo` replies, i.e. what a
  device says about itself:

  | | Rio (32 in) | Tio1608 (16 in) |
  |---|---|---|
  | `IO:Current/InCh/HAGain` | −6 … 66, step 1, "dB" | −6 … 66, step 1, "dB" |
  | `IO:Current/InCh/48VOn` | 0 … 1 | 0 … 1 |
  | `IO:Current/InCh/HPFOn` | 0 … 1 | 0 … 1 |
  | `IO:Current/InCh/HPFFreq` | 200 … 6000, step 10 | 200 … 6000, step 10, "Hz" |
  | `IO:Current/Dev/MuteOn` | 0 … 1 | 0 … 1 |

  The module carries "selected" commands only, so a parameter missing from this
  table (`GainCompOn`, `CompGain`) is not evidence that the device lacks it.

Nobody here has run the module, and nothing in this project has opened a socket
to a Rio or a Tio. What can be said is that an independent, published client
treats the R-series and the Tio exactly as it treats the DM3, on the port and
with the framing this project has proven on a DM3, and that its `HAGain` range
is the one in R Remote's schema.

**What it changes.**

- The addresses are the ones `Dm3ScpAdapter` already sends. An R-series/Tio SCP
  adapter is likely to be that adapter with a different gain range (−6 … 66
  against the DM3's 0 … 64) and channel count, not a new protocol.
- It points the `HAGain` discrepancy noted above towards whole dB on this
  path: the module's range is −6 … 66 in steps of 1, and the DM3 answered `23`
  for 23 dB. Centi-dB stays an MBC matter.
- It opens a new discrepancy. `HPFFreq` here is a **table index, 4 … 63**; the
  module's `prminfo` says **200 … 6000 in steps of 10**, which reads like tenths
  of a hertz (20.0 … 600.0 Hz). Either the backup schema and the live parameter
  use different units, or one of the two is being misread. Not resolved.
- It was pointed out by Niels Ott, who has a Tio1608. Driving that Tio from the
  Companion module is the cheapest real test of all of this, and has been asked
  for.

## Open questions

- **The TCP port.** Not recoverable from R Remote's strings. **49280** on a DM3
  (proven) and in the Companion module for Rio, Tio and RSio (read); see above.
  Still unconfirmed on an R-series box by this project.
- **Wire framing of `SET`/`GET`.** Newline-terminated ASCII lines on a DM3
  (proven) and in the Companion module for every model; see above. Whether
  R Remote itself frames them the same way has still not been watched.
- **`HPFFreq` units**: table index 4 … 63 (R Remote's backup schema) or
  200 … 6000 (the Companion module's `prminfo`).
- **What the constant `3` at entry offset `+0` selects.** Identical across Rio,
  RSio and RMio, so it is not a device id. Most plausibly a command or scope
  selector, but it is not pinned.
- **The three `Current` parameters the association does not subscribe to** — worth
  identifying, in case they are write-only or require a separate request.
- **Whether Yamaha publishes an SCP spec covering R-series.** Yamaha documents SCP
  for other product lines; if R-series is covered, much of this becomes
  "implemented from a published spec" rather than reverse-engineered, which
  changes how the README can describe it.

## Negative result: this does not unblock `dt-fake`

Worth recording so nobody repeats the search. R Remote statically links Audinate's
ConMon **client** — `conmon_client_*`, `conmon_cb_*`, and a large
`conmon_audinate_*` device-management surface (clocking, config, naming), all with
symbols. It does **not** contain a network-side CMC responder; the only
response-writing functions are `conmon_ipc_write_{connect,subscribe,
register_messages}_response`, which are the **local app ↔ Dante runtime IPC**, not
the on-network CMC handshake. The device side still lives in device firmware or the
runtime, so [the A&H emulator](../tools/dt-fake/README.md) still needs a capture of
a real remote device.

One speculative lead from it: those `conmon_ipc_*` symbols document the loopback
IPC protocol that the DT investigation found apps use to reach the wire
(`127.0.0.1:8850`). If that channel is usable directly, a plugin could send ConMon
vendor messages via the installed Dante runtime without linking DAPI. Unverified,
but it is a concrete alternative to "DAPI or nothing".
