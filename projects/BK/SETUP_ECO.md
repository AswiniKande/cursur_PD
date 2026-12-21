# Setup-timing ECO (tough paths)

Interview version. **Setup** = data too slow vs capture. On your blocks: **LSU** is core-cycle; **L3CtlClone** is clone-legal + **0.9 V TT** is the slow-TT corner among `ttop / ttop9v / tt1p2v`.

Do not ECO until the path is **real**.

---

## 20-second definition

Setup fail:  
`Tcq + Tpd + Tsu + skew_late_data + uncertainty + SI + IR_pushout > Tclk`  
ECO either **speeds data**, **helps the clock** (useful skew), or **fixes a lie** (constraint, SI, derate).

On L3CtlClone, close setup at **ttop9v (0.9 V TT)** first. A 1.2 V green path can still fail at 0.9 V.

---

## Before any ECO (2 minutes)

1. **Corner/mode** — 0.9 V vs ttop vs scan.  
2. **Launch vs capture clock** — generated clock, ICG, CRPR.  
3. **Exception** — false/MCYC must match RTL.  
4. **Path class** — combo delay vs **wire** vs **SI** vs **load** vs **clock skew**.  
5. **Endpoint fanout** — one path or a **cloud** of endpoints.

If it is a **constraint or clock-definition** bug, ECO of cells is theater.

---

## Classify, then pick a lever

| What the report shows | First ECO |
|---|---|
| Huge **cell delay**, small wire | **VT** then **upsize** on that stage |
| Huge **net delay / via stack** | **Layer promote**, less detour, buffer **in the channel** |
| **Transition / cap** violation on the net | **Up-drive or split load**; don’t only VT |
| Slack dies **with SI on** | **Spread / shield / layer**; not a bigger ULVT |
| Slack on **clock path** | **CTS/skew**, not data upsizing |
| Many endpoints, same **launch net** | **Clone / high-fanout break** |
| Hierarchical **pin** | **Move pin / feedthrough / budget** — cell ECO inside may be wasted |

---

## Setup ECO menu (cheap → expensive)

### 1. VT swap (same footprint if library allows)

**Faster VT on the slow stage** (e.g. LVT → ULVT).  
**Watch:** leakage, **hold at 1.2 V**, min-pulse. On L3CtlClone, **every clone**.

### 2. Size up the limiting gate

Upsize the **cell with largest delay × slack sensitivity**, not every cell on the path.  
Downsize **load** (next stage) if that stage is not critical.  
**Watch:** congestion, IR, hold (faster edge).

### 3. Buffer / invert-buffer / split fanout

Insert buffer **where the RC is**, not at the flop pin. Clone a flop or gate if **one pin fans out** to many setup sinks.  
**Watch:** extra stage can **hurt** if the path was already gate-bound; hold on the new min-path.

### 4. Useful skew (setup)

**Delay capture clock** or **speed launch clock** for that flop group.  
**Watch:** **hold** on the same flop, other paths sharing the clock tree. On LSU, skew that helps load-use can **break STLF hold**.

### 5. Route ECO (often the real “tough path” fix)

- Promote **long net** to thicker metal.  
- Cut **vias** (via pillar, less jog).  
- **NDR / double-width** on the critical net.  
- **Spread** from aggressors; shield **strobe** not every bit.  
- Re-route **off the SRAM roof / off M2 P-pitch mess**.

If PnR STA was Cworst-off and signoff SI is on, **this** is the ECO, not VT.

### 6. Move cells (small)

Slide driver toward load, or flop toward the pin. **Legalize** and keep **D-cache / L3 pin** facing.  
**Watch:** clone displacement must **match** on L3CtlClone.

### 7. Logic ECO (still setup)

Swap to a **faster topology** (AOI vs NAND+INV if lib is faster), **un-deMorgan**, remove a **needless inv pair**, **pin-swap** for better arc.  
Needs **LEC/formal**. Clone-identical.

### 8. Spare-cell / metal-only (tapeout ECO)

Map new buffers/gates onto **pre-placed spares**; reconnect **metal**.  
**Can:** buffer, some size/VT if spare exists, layer.  
**Cannot:** new pipeline stage, move SRAM, rewrite LSU.  
Spares must sit in **channels near the path**, not leftover corners.

### 9. Stop: RTL / floorplan / pin

If remaining slack is **a full gate + mm of wire**, ECO is the wrong tool. **Pipe, MCYC (if true), pin, macro channel.**

---

## Setup vs hold on *your* corners

Fixing setup at **0.9 V** with ULVT/upsize **speeds the min path at 1.2 V**.  
**Rule:** after every setup ECO, **re-time hold at tt1p2v** (and scan hold).  
Useful skew for setup is a **hold check**, not a free lunch.

---

## LSU vs L3CtlClone

| | LSU | L3CtlClone |
|---|---|---|
| Typical tough setup | AGU→TLB→L1D; data return | Control → array pin / fabric; spine RC |
| Good ECO | Local VT/size, port wire, **no detour** | Layer/spine buffer, **clone-wide** |
| Bad ECO | Global clock push that kills **STLF hold** | Unique buffer on **one copy** |
| Metal-only | Spares next to **L1D channel** | Spares in **control spine**, not SRAM roofs |

---

## How to ECO a tough path (script you can say)

1. Dump **worst setup path** at the **right corner** (0.9 V functional).  
2. Split delay: **cell / net / SI / clock**.  
3. If clock or SDC → **fix that**.  
4. If one stage **> rest** → VT/size that stage.  
5. If net **> cells** → layer/buffer/route.  
6. If SI delta **> slack** → SI ECO.  
7. Incremental STA **setup + hold**.  
8. **DRC/LVS**, IR if you upsized a row.  
9. On clone: **replicate ECO**, re-abstract.

---

## Traps

- Upsizing the **whole path**.  
- ULVT for an **SI** problem.  
- Buffering a path that is **already FO4-bound**.  
- Setup ECO without **1.2 V hold**.  
- Waiving because “L3 is slow.”  
- Metal-only miracle on a **missing pipe stage**.

---

## 30-second interview answer

> For a tough **setup** path I first prove it is **real** at the slow corner — for L3CtlClone that is **0.9 V TT**. I split **cell vs wire vs SI vs clock**. Cell-bound: **VT then size** on the sensitive stage. Wire-bound: **layer, via, buffer in the channel**. SI-bound: **spread/shield**, not a bigger driver. I use **useful skew** only with a **hold** check. On L3CtlClone the ECO is **clone-legal**. Then I re-run **hold at 1.2 V**. If I still need a gate of slack over a millimeter of wire, that is **RTL or floorplan**, not ECO.
