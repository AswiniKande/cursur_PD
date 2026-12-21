# L3CtlClone — dream project (lead with this)

**L3CtlClone** is the project you **open the interview with**. LSU and L2 are the same Zen 2 core; they are **not** the headline. Dream = **full ownership (RTL → GDS)** of a **cloned L3 control** block on **AMD Zen 2, N7**.

Do not invent WNS, area, or a war story until you dump the challenge.

---

## Why it is the dream (honest, from dumps)

| Reason | What you say |
|---|---|
| **End-to-end** | You owned **RTL in through GDS**, not a slice of PnR |
| **Clone** | Every copy in the CCX must **match** — methodology, not a one-off script |
| **Hierarchy** | L3 sits above **LSU/L2**; pin budgets affect **core Fmax** |
| **Voltage** | One netlist at **ttop, 0.9 V TT, 1.2 V TT** — setup vs hold on purpose |
| **Product** | **Zen 2** L3 control, **N7 FinFET** |

That is enough to call it the dream project. “Dream” ≠ “it was easy.”

---

## 90-second dream-project opener

> The project I am proudest of is **L3CtlClone** on the **AMD Zen 2** core. I owned it **from RTL to GDS** in **N7**. It is the **L3 cache control clone** — a replicated partition so every L3 copy in the CCX has the **same floorplan, pins, clocks, and timing budget**. I implemented it at **ttop**, **ttop9v (0.9 V TT)**, and **tt1p2v (1.2 V TT)**: one GDS, **0.9 V for setup/IR**, **1.2 V for hold/EM**. Clone means I could not unique-fix one instance. I also did PD on **LSU** and **L2** on the same core, so L3 pins had to be honest to the **memory hierarchy**, not a pretty abstract. This was the block where I owned the **full PD loop**.

Add one sentence when you dump the challenge: *The hard part was [congestion / clone ECO / 0.9 vs 1.2 hold / IR]. We closed it by [X]; [ps/mV/days].*

---

## “Tell me about a project you owned” (STAR, facts only)

**Situation:** Zen 2 **N7**, shared L3, control must be **cloned**.  
**Task:** Take **L3CtlClone RTL → GDS**; close **ttop / 0.9 V / 1.2 V**; keep copies **identical**.  
**Action:** (fill with your steps — floorplan, CTS, STA, PV.) Until then: *constraints, clone abstracts, voltage-aware sizing, signoff to GDS.*  
**Result:** *GDS out, clone-legal, timed at those three TT corners.* Do not add a fake 20 ps.

---

## Behavioral Q&A

**Q. What was your dream project?**  
**A.** **L3CtlClone** — Zen 2 L3 **control clone**, **RTL to GDS**, N7, **0.9 V and 1.2 V TT**. Full loop, not a PnR ticket.

**Q. Why not LSU?**  
**A.** LSU is **core-cycle** and hard, but L3CtlClone was **end-to-end plus clone**. I still talk LSU if they ask memory-pipe timing. Dream = **ownership of the whole flow**.

**Q. What did you learn that you still use?**  
**A.** **Identical abstracts** beat local heroics. **Two voltages** fight each other (size vs hold). **Pin contracts** to L2/LSU are Fmax. **GDS** means compiler/LEF/LVS, not “route DRC clean.”

**Q. What would you do differently?**  
**A.** (Dump later.) Template: *Freeze clone pin/clock before late floorplan churn. Don’t size only at 0.9 V.*

**Q. Conflict?**  
**A.** Template: *RTL/DFT wanted a unique ECO on one clone. I refused unless **all copies** took it or we **broke clone** on purpose at top.*

---

## How to structure the rest of the interview

1. **Dream:** L3CtlClone (this sheet).  
2. **Depth:** corners, clone, RTL→GDS steps.  
3. **Breadth:** LSU (period/hold), L2 (two-faced macros).  
4. **Do not** wander into N3E 3.4 GHz unless they ask another program.

---

## Still needed to make this unforgettable

One **challenge** (what broke, what you did, number) and **ttop volts / how many clones / macros or control-only**.
