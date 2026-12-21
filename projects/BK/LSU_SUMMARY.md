# Load-store unit (LSU) — summary for PD interviews

**Your role:** PD on **AMD Zen 2** core **LSU** (with L2 and L3). Node **N7**.  
**Architecture numbers below are public Zen 2 context**, not your STA/GDS numbers.

---

## What the LSU is (say this)

The **load-store unit** is the core block that **turns memory operations into cache and fabric traffic**. Integer/FP pipes compute; the LSU **generates addresses, talks to L1D, orders loads/stores, and returns data** into the register file. It runs at **core clock**. For PD it is a **high-frequency, port-limited, std-cell** partition whose **critical geometry is the L1D interface**, not a sea of SRAMs.

Public Zen 2 context: about **2 loads and 1 store per cycle**, **3 AGUs**, **32 KB L1D**, load-to-use on the order of **~4 cycles** on an L1 hit. Use that to explain **why the block is busy**; do not quote it as a spec you signed.

---

## 60-second PD summary

> On Zen 2 I did PD for the **LSU**. It is the **core-cycle memory pipe**: AGUs, load and store queues, D-TLB, L1D port control, and **store-to-load forwarding**. Floorplan is **LSU abutted to L1D pin side**, with **L2 fill** on the backside. Timing is **address → cache**, **data return**, and **bypass/hold**. Congestion is **pin density on D-cache ports**, not empty-core util. I do not park LSU on the far edge of the core. LSU is **core rail / core clock**; it is not the L3 clone problem.

---

## Pieces you should be able to draw

```
 AGU (addr) ──► D-TLB ──► L1D tag/data ports
                 │
 Load queue  ◄───┼──►  data return ──► RF / EX
 Store queue ────┘        │
                     STLF bypass
                          │
                    L1 miss ──► L2 (then L3)
```

| Sub-block | Function | PD stress |
|---|---|---|
| **AGU** | Address = base + index/offset | ALU-like **setup**; sits toward **address pins** of L1D/TLB |
| **D-TLB** | Virt → phys | Small **macros or arrays**; latency on **every** load/store |
| **Load queue** | Track inflight loads, wake, replay | CAM/compare logic: **high-fanout**, **hold** |
| **Store queue / SB** | Order stores, merging, drain | Wide data, **alignment**, drain to L1 |
| **STLF / bypass** | Store data to younger load | **Short min-paths** → **hold** at FF |
| **L1D port mux** | 2 load + 1 store vs limited banks | **The** congestion/timing wall |
| **Fill/evict** | L1 ↔ L2 | **Backside** buses; not as tight as load-use, still wide |

---

## Floorplan (LSU)

1. **L1D pin side = LSU** — tags, data, strobes. Distance here is **load-to-use**.  
2. **AGU / TLB** toward those address pins.  
3. **Queues** as std-cell clusters with **short STLF**.  
4. **L2-facing pins** opposite or orthogonal — fill/miss, **not** through the L1D channel.  
5. **Do not** push L1D to the core edge and stretch LSU around it.

Same rule as macros: **ports face the logic that owns Fmax**.

---

## Timing (what to close)

| Class | Example | PD note |
|---|---|---|
| Setup, core cycle | AGU → TLB → L1D tag | **No detour**; layer-assign; VT |
| Setup, data return | L1D data → align → RF | Width + RC; keep **bit-order** |
| Hold | STLF, queue CAM, bypass | **Worse than people expect** on LSU |
| Multi-cycle | L2 fill, table-walk | Only if **RTL pipe** says so |
| SI | Wide store data, strobes | Coupling on **aligned buses** |
| IR | Clock + many CAM compares | Dynamic drop **is delay** on core cycle |

Debug order: **clock/skew → L1D port path → STLF hold → exceptions → SI**.

---

## Power / DFT (short)

- **ICG** per pipe and per queue; clock is a large fraction of LSU power.  
- Scan **capture** at speed-ish **hold**; shift slower.  
- L1D **MBIST** muxes sit on **functional ports** — same trap as L2/L3.

---

## LSU vs L2 vs L3 (one sentence each)

- **LSU:** core **period + L1D pins + hold**.  
- **L2:** **two-faced macros** (L1 and L3).  
- **L3 / L3CtlClone:** **clone + 0.9/1.2 V**, RTL→GDS.

---

## Interview Q&A

**Q. Summarize the LSU.**  
**A.** Core-clock block that **issues loads/stores to L1D**, with AGU, TLB, queues, and forwarding. PD = **abut L1D**, close **addr/data/bypass**, watch **hold and pin congestion**.

**Q. Why is LSU harder than ALU?**  
**A.** ALU is **local FO4**. LSU **must hit a hard macro port every cycle**, plus **CAMs and forwarding**. Congestion is **structural**.

**Q. Load-use path?**  
**A.** AGU → TLB → tag hit → data → align → RF. Public Zen 2 is **~4 cycles** architecture latency; PD still closes **each pipe stage** as a core-cycle path. I do not claim my WNS.

**Q. Store vs load?**  
**A.** Loads are **latency**; stores are **bandwidth + ordering + drain**. Stores can be **wider** and **easier to pipeline**; **STLF** makes them **hold-critical**.

**Q. Bank conflict?**  
**A.** Two loads + one store into **L1D banks**. PD cannot fix a **bank conflict** with buffering; we **keep port wires short** so the **pipe** can replay. Architecture owns conflict; PD owns **port RC**.

**Q. Where do you put L1D?**  
**A.** **In the LSU timing neighborhood**, pin-inward. Edge L1D is an LSU fail.

---

## Traps

- “LSU is just the D-cache.” Cache is **L1D**; LSU is **pipe + queues + ports**.  
- Website **boost GHz** as your closed frequency.  
- N3E / 3.4 GHz on this block.  
- Waiving STLF because “it is a bypass.”  
- Claiming you wrote the LSU RTL.
