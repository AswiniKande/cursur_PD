# N7 → N5 parameter and voltage-corner map

**Source (given):** L3CtlClone, **N7**, corners **ttop / ttop9v / tt1p2v**.  
**Target:** same block **retargeted to N5** (5 nm FinFET, EUV on lower layers).  
This is a **study mapping**, not a foundry PDK. Do not quote it as a tapeout spec.

TSMC-class public anchors used for the map: N5 vs N7 ≈ **1.8× logic density**, **~15% speed iso-power** or **~30% power iso-speed**, N5 **core ~0.75–0.80 V**, N5 **IO often 1.2 V** (same as many N7 IO rails).

---

## Block parameters (N7 → N5)

| Parameter | N7 (given / implied) | N5 mapped | Why |
|---|---|---|---|
| Block | L3CtlClone | **L3CtlClone** (same RTL/clone) | Clone contract does not change with node |
| Node | N7 FinFET | **N5 FinFET + EUV** | Full node shrink; lower metals EUV vs N7 multi-pattern |
| Cell (typical HD) | ~H240 / CPP **57 nm** | ~**H210 / CPP 51 nm** | Published N7→N5 HD cell |
| Min metal pitch | ~40 nm class | ~**28 nm** class | ~30% tighter; pin access / coloring change |
| Logic area (std-cell) | A | **~A / 1.8** | TSMC ~1.84× logic density |
| SRAM / analog area | A_s / A_a | **~0.75 A_s / ~0.85 A_a** | Arrays shrink less than logic |
| Iso-power Fmax | F | **~1.15 F** | Or keep F and take ~30% power |
| Clone PD | Identical abstracts | Same, but **N5 pin/via/color** | Re-LEF, re-lib, re-CTS on N5 stack |

Do **not** invent L3CtlClone mm² or GHz until you dump N7 numbers, then scale with the row above.

---

## Voltage corners (the map they will ask)

### Rule

- **Process letter stays TT** (`tt`) — you only had TT.  
- **Voltage in the name scales with the rail type.**  
- **1.2 V is mapped two ways** until you say what it powered. Say both in an interview if you are unsure.

### Core vs IO (pick one story and stick to it)

**Story A — 1.2 V is IO / thick-oxide / always-on pad-side (recommended default at N5)**  
N5 IO is still **1.2 V**. Core drops. **tt1p2v keeps the same name and volts.**

**Story B — 1.2 V is a high core / overdrive rail on N7**  
Core overdrive **does not stay 1.2 V** on N5. Map to **~0.90–1.00 V** TT (name **tt0p9v** or **tt1p0v**). Reliability/EM at 1.2 V core on N5 is not a default you should claim.

### Corner rename table

| N7 name | N7 V | Rail type | N5 name | N5 V | What you close |
|---|---|---|---|---|---|
| **ttop** | TT **op** (unnamed; often ~0.75–0.80 V on N7 if 0.9 V was high) | Core nom | **ttop** | TT **0.75 V** (N5 core nominal) | Typical delay / power |
| **ttop9v** | **0.90 V** TT | Core high / HP | **ttop8v** | **0.80 V** TT | N5 HP/overdrive typical among this set |
| **ttop9v** (alt) | 0.90 V TT | If 0.9 V was *the* N7 nom | **ttop75v** | **0.75 V** TT | Same role as N7 0.9 V after Vdd step-down |
| **tt1p2v** (A) | **1.20 V** TT | **IO / ODIO** | **tt1p2v** | **1.20 V** TT | Hold, leak, EM on **high rail**; LS to core |
| **tt1p2v** (B) | 1.20 V TT | Core overdrive | **tt0p9v** or **tt1p0v** | **0.90–1.00 V** TT | Hold/EM on **core OD**, not 1.2 V |

**Default interview set (Story A, clean names):**

| Role | N7 | N5 |
|---|---|---|
| Typical / power | `ttop` | `ttop` → **tt_typical_0p75v_85c** |
| Core high TT (was 0.9 V) | `ttop9v` | `ttop8v` → **tt_typical_0p80v_*** |
| High rail TT (was 1.2 V) | `tt1p2v` | `tt1p2v` → **tt_typical_1p20v_*** (IO) |

If they want **full PVT names** in N5 style (still TT-only unless you add SS/FF):

| N7 | N5 mapped (TT, functional) |
|---|---|
| `ttop` | `func. tt_typical_max_0p75v_85c` |
| `ttop9v` | `func. tt_typical_max_0p80v_125c` (or `_0p75v_` if 0.9 V was N7 nom) |
| `tt1p2v` | `func. tt_typical_max_1p20v_125c` (IO) **or** `func. tt_typical_max_0p90v_125c` (core OD) |

---

## If you also add SS/FF at N5 (not on the N7 dump)

N7 dump had **no SS/FF**. If an interviewer asks “what would N5 signoff look like?”, use this **study** deck — label it hypothetical:

| Use | N5 corner | Voltage | Notes |
|---|---|---|---|
| Setup | `ssgnp_cworstccworstt_max_0p675v_125c` | **0.675 V** SS | ~10% below 0.75 V nom |
| Setup HP | `ssgnp_cworstccworstt_max_0p72v_125c` | **0.72 V** SS | vs 0.80 V HP TT |
| Hold | `ffgnp_cbestccbestt_min_0p88v_n40c` | **0.88 V** FF, **cold** | Do not copy N7 hold-at-125 °C blindly |
| Hold IO | `ffgnp_cbestccbestt_min_1p32v_n40c` | **1.32 V** FF on 1.2 V rail | If Story A |
| Power | `tt_typical_max_0p75v_85c` | **0.75 V** TT | Maps from `ttop` |

---

## BK LAC N3E → N5 (only if they ask to retarget the core sheet)

N3E **3.4 GHz / 2.65 mm²** is a **different project**. Mapping it *up* to N5 (older node) is a retarget, not L3CtlClone.

| N3E (given) | N5 mapped (study) |
|---|---|
| Rails **0.765 / 0.80 V** | **0.75 / 0.80 V** |
| Setup `ssgnp_…_0p945v_125c` | `ssgnp_…_0p80v_125c` (HP) or `…_0p75v_125c` (nom) — **0.945 V turbo does not copy** |
| Hold `ffgnp_…_1p05v_125c` | `ffgnp_…_0p90v_n40c` (core) — add **cold hold** |
| Power `tt_…_0p75v_85c` | **same 0.75 V TT** |
| Cell H169PP54 | N5 **H210 / CPP51** (HD) or **H280 HP** |
| Fmax 3.4 GHz | **~2.9–3.1 GHz** class (N5 slower than N3E; do not claim 3.4 GHz) |
| Area 2.65 mm² | **larger** (~1.2–1.4× if logic-limited) |

---

## 30-second N5 corner answer

> On N7, L3CtlClone ran **ttop**, **ttop9v (0.9 V)**, **tt1p2v (1.2 V)**, all TT. On **N5** I map core down: **ttop → 0.75 V TT**, **ttop9v → ttop8v at 0.80 V TT**. **1.2 V stays tt1p2v** if that rail is **IO**; if it was core overdrive I rename it **tt0p9v / 0.90–1.00 V**, I do not keep 1.2 V on N5 core. Setup work is the **0.75/0.80 V** pair; hold/EM on the **high rail**. Still TT unless the N5 deck adds SS/FF.

---

## Traps

- Copying **ttop9v / 0.9 V** onto N5 core as if the name is portable.  
- Keeping **1.2 V core** on N5 without calling it **IO**.  
- Mapping TT to **ssgnp** without saying hypothetical.  
- Mixing **N3E 0.945 V setup** into this N5 L3 map.
