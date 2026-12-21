# AMD Zen 2 core — PD interview kit (LSU, L2, L3)

**Your dump:** PD engineer on **AMD Zen 2 core**; handled **load-store unit (LSU)**, **L2 cache**, and **L3 cache**. **L3CtlClone** is the named L3 control block, **N7**, corners **ttop / ttop9v / tt1p2v**.

**Do not mix** the later **BK LAC N3E 3.4 GHz** sheet into Zen 2.  
**Do not invent** internal Fmax, WNS, util, or employer. Public microarchitecture below is **product context**, not your tapeout numbers.

## Given vs public context

| Source | Fact |
|---|---|
| You | Zen 2 **core PD**; blocks **LSU, L2, L3**; L3 block **L3CtlClone**; **N7**; TT corners **0.9 V / 1.2 V / ttop** |
| Public Zen 2 | **TSMC 7 nm** CCD; **private L2 512 KB/core**; **L1D/L1I 32 KB**; **L3 16 MB per 4-core CCX** (two CCX per 8-core CCD); LSU is **core-frequency** with **AGU / load / store** pipes |
| Not given | Your GHz target, mm², instance counts, whether you were AMD or a partner, SS/FF deck |

---

LSU deep-dive: [LSU_SUMMARY.md](LSU_SUMMARY.md).

## 90-second opener

> I was a **physical design engineer on the AMD Zen 2 core** in **N7**. I owned **three memory-side partitions: LSU, L2, and L3**. LSU is a **core-cycle** block — address generation, load/store queues, D-cache ports — so PD is **period, pin access, and hold** on short bypasses. **L2** is the **private per-core** cache: macros plus wrapper, fill/evict to L1 and L3. **L3** I took through **RTL to GDS** on **L3CtlClone**, a **cloned L3 control** partition: same abstract, pins, and budget on every copy, timed at **ttop, ttop9v (0.9 V TT), tt1p2v (1.2 V TT)**. The story is **one CPU memory hierarchy**, not three unrelated macros: LSU timing meets **L1/L2 ports**; L2 spine meets **L3**; L3 clone must **repeat at CCX**.

---

## How to place the three blocks (whiteboard)

Zen 2 **CCX** (public): four cores + shared L3. Each core: LSU + L1D next to it, **L2** behind the core, **L3** as a banked ring/slice around or beside the four cores.

| Block | What PD actually is | Typical critical paths | Floorplan instinct |
|---|---|---|---|
| **LSU** | Std-cell heavy, **high freq**, D-cache **ports**, queues | AGU → D-cache; load-data return; store-data; STLF/bypass; **hold** on bypass | **Against L1D pin side**, not on the core edge away from D-cache |
| **L2** | **512 KB-class** private (public size); SRAM + control | L1 fill; L2 hit; probe/evict to L3; tag vs data | Data arrays **banked**; tags toward **LSU/L1**; L3-facing pins toward **CCX fabric** |
| **L3 / L3CtlClone** | **Shared CCX** cache; your named block is **control clone** | Slice request, tag, fill from CCD fabric, snoop; clone-to-clone match | **Clones identical**; control spine; arrays (if in partition) pin-inward; **do not unique-fix one copy** |

---

## Q&A — Zen 2 + your ownership

### Q1. Walk me through your Zen 2 work.

**A.** **N7** core PD for **AMD Zen 2**. Three blocks in the **memory hierarchy**: **LSU** (core load/store pipeline), **L2** (per-core cache), **L3** (**L3CtlClone**, RTL→GDS). Corners I will quote on L3: **ttop, 0.9 V TT, 1.2 V TT**. I close **core-cycle** on LSU and **array + clone** on L2/L3.

### Q2. Why LSU is harder than “a cache”?

**A.** LSU runs at **core clock**. Paths are **short, high-fanout, port-limited** (multiple loads/stores vs L1D). Congestion is **M2/pin** at the D-cache interface. **Hold** on store-to-load forwarding and queue bypasses is as real as setup. You cannot park LSU on the far edge of the core — **D-cache pin side is the floorplan**.

### Q3. LSU vs L2 vs L3 — different cost functions.

**A.**  
- **LSU:** picoseconds of **FO4 + port RC**; useful skew; cell VT; don’t detour.  
- **L2:** **macro assembly**, wrapper, L1 and L3 **buses**.  
- **L3:** **clone repeatability**, CCX-level **data spine**, **0.9 vs 1.2 V** on the same netlist.

### Q4. What is L3CtlClone on Zen 2?

**A.** **L3 control**, **cloned** so each L3 slice/copy in the CCX **matches**. RTL→GDS: same **LEF/pins/PG/clock**. A timing ECO that **breaks clone identity** is illegal. Arrays may sit in another partition — I only claim SRAMs inside L3CtlClone if I dump them.

### Q5. Public 16 MB L3 / 512 KB L2 — can you use that?

**A.** Those are **published Zen 2 sizes**. I can use them as **architecture context**. I will not claim **my** instance count, compiler, or mm² unless I measured them.

### Q6. Where does L2 sit relative to LSU and L3?

**A.** **LSU/L1D** on the execution side; **L2** as a **backside private cache** with **two pin faces**: L1 fill toward LSU, **victim/probe** toward L3. Putting L2 on the **wrong side of the core** adds RC on **both** core-cycle fill and CCX probe.

### Q7. ttop / 0.9 V / 1.2 V on a Zen 2 memory block.

**A.** All **TT**. **0.9 V** is N7 **core-class**. **1.2 V** is a **high rail or mode** (IO/AON/OD — I do not invent). LSU is almost certainly **core rail**; L3 may see **both** if SRAM/IO differ. Same rule: **size for 0.9 V setup, hold at 1.2 V**.

### Q8. One netlist, three blocks — hierarchical PD?

**A.** Yes: **core** (LSU+L2) vs **CCX L3**. Budgets at LSU–L2 and L2–L3 pins are **Fmax**. Clone abstracts for **L3CtlClone**. I do not steal LSU tracks to fix L3.

### Q9. DFT on this hierarchy?

**A.** LSU: **scan at core freq capture / slow shift**. L2/L3: **MBIST + repair** on arrays, muxes on **functional min-paths**. Lockups between **core clk and L3/BIST**.

### Q10. Behavioral: hardest of the three?

**A.** (Fill later.) Template: *LSU was **period and hold**; L2 was **two-faced macros**; L3 was **clone + 0.9/1.2 V**. I would pick [X] as hardest because [number].*

### Q11. N5 retarget (study).

**A.** Map **ttop → 0.75 V TT**, **ttop9v → ttop8v 0.80 V**, **tt1p2v stays 1.2 V if IO**. LSU at N5 is **tighter pin/EUV**, not a new architecture. See [N5_voltage_corner_map.md](N5_voltage_corner_map.md).

---

## Trap list (Zen 2)

- Claiming **you designed Zen 2 ISA / RTL**. You did **PD**.  
- Using **Matisse advertised GHz** as **your** STA target.  
- Putting **N3E 3.4 GHz / H169** on this program.  
- Saying L3CtlClone **is** the 16 MB of SRAMs without dumping macros.  
- One pretty floorplan that **buries LSU away from L1D** or **L2 away from L3**.  
- **NDA:** no internal codenames, floorplan photos, or unpublished Fmax.

---

## Dump next (makes this first-person with numbers)

```text
ZEN2
- Employer/role (AMD vs partner) if you can say:
- LSU / L2 / L3: which you owned RTL→GDS vs PnR-only:
- Core Fmax you closed (not website boost):
- L2/L3: your macros vs published 512KB / 16MB:
- One challenge per block (LSU, L2, L3):
```
