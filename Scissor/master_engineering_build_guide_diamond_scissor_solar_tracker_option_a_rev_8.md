# Master Engineering & Build Guide: Diamond Scissor RV Solar Tracker (Option A Rev 8 — Transverse Mount)

**Project:** RV Rooftop 2-Axis Solar Tracker for Renogy 590W Panel (Prototype #1 / 8-Unit Pilot Batch)  
**Architecture:** East–West Diamond Scissor Lift + Pitch-Inner / Roll-Outer Co-Planar Gimbal + All-LP38 12V Actuators  
**Companion 3D CAD Simulator:** `option-a-transverse-tracker.html` *(1:1 coordinates, strokes, and clearances)*

---

## 1. Executive Summary & Design Rationale

After auditing both a low-profile **3-RPS parallel manipulator** and our **Option A Diamond Scissor + Co-Planar Gimbal**, we locked in **Option A Rev 8 (Transverse Mount)** as the most reliable and cost-effective architecture for an RV rooftop:

* **Why Option A Over 3-RPS:** Independent Python statics analysis showed that a low-profile 3-RPS pushes $250\text{--}2{,}200\text{ lb}$ of side-bending load into inline actuators, hits a $7{,}900\text{ lb}$ near-singular pose inside the tracking range, and requires longer ($\approx 289\text{ mm}$ dead length) $4{,}000\text{ N}$ actuators. Option A completely decouples **Lift**, **Pitch**, and **Roll**, keeps all four actuators in **pure pin-to-pin axial load** (zero side-load, zero singularities), and uses proven, low-cost $2{,}000\text{ N}$ **LP38** actuators ($\approx \$260/\text{set}$).
* **Transverse Roof Orientation:** Mounting the Renogy 590W panel transversely ($89.7\text{ in}$ E–W $\times$ $44.6\text{ in}$ N–S) puts the $90\text{ in}$ aerodynamic windscreen along the North leading edge and gives generous room inside the $83.5\text{ in}$ base width for the East–West diamond scissor to fold flat.
* **RV Roof Clearance:** Stowed panel top sits at **$12.71\text{ in}$** (windscreen crest at **$12.80\text{ in}$**)—lower than a standard RV rooftop A/C ($13.5\text{--}14.0\text{ in}$), adding zero extra height to overall RV clearance (standard US bridge clearance is $13\text{ ft } 6\text{ in}$).

---

## 2. Master Envelope & Coordinate System (1:1 with Simulator)

* **Engineering Coordinate Frame:** $+X = \text{East}$, $+Y = \text{North (Front / Windscreen)}$, $+Z = \text{Up from RV roof deck } (Z = 0.00\text{ in})$.
* **Solar Panel:** Renogy 590W ($89.7\text{ in}$ E–W $\times$ $44.6\text{ in}$ N–S $\times$ $1.38\text{ in}$ thick; $\approx 100\text{ lb}$ total moving mass including welded upper ladder truss).
* **Lower Base Frame:** $83.5\text{ in}$ E–W $\times$ $34.5\text{ in}$ N–S ($1.5\text{ in} \times 1.5\text{ in} \times 1/8\text{ in}$ welded 6061-T6 perimeter centered at $X = \pm 41.0\text{ in}$, $Y = \pm 16.5\text{ in}$).
* **Tracking Range:**
  * **Pitch (N–S):** $\pm 36^\circ$
  * **Roll (E–W):** $\pm 42^\circ$
  * **Scissor Lift Angle ($\alpha$):** $4.8^\circ$ (flat stow) to $50.5^\circ$ (full lift)
  * **Gimbal Center Height ($Z_{\text{gimb}}$):** $9.43\text{ in}$ (stow) to $31.44\text{ in}$ (full lift)

---

## 3. Complete Mechanical Architecture

### 3.1 Lower Base Frame & Full-Depth Gear Housing
* **Perimeter & Cross-Stringers:** All-$90^\circ$ square-cut $1.5\text{ in} \times 1.5\text{ in} \times 1/8\text{ in}$ 6061-T6 tubing. N–S stringers sit at $X = \pm 32.0\text{ in}$, $X = \pm 8.25\text{ in}$ (twin scissor box cross-bars), and $X = +26.15\text{ in}$ (stow-lock N–S transfer rod support). Twin $18.0\text{ in}$ E–W scissor mounting rails sit at $Y = \pm 3.40\text{ in}$.
* **Full-Depth Lower Housing:** Twin $3/8\text{ in}$ 6061-T6 side plates at $Y = \pm 2.65\text{ in}$ extend all the way down to $Z = 0.00\text{ in}$ (flush with the RV roof deck) with a $1/8\text{ in}$ bottom aluminum debris/drip pan.
* **Lower Pivot Height & Roof Clearance:** $Z_{\text{bot}} = 2.65\text{ in}$ at $X = \pm 2.00\text{ in}$, giving **$+0.74\text{ in}$** of open lower-gear roof clearance at full $50.5^\circ$ lift and **$+2.04\text{ in}$** at flat stow.

### 3.2 East–West Diamond Scissor, DP 6 Gears & Lift Drive
* **Solid-Bar Scissor Arms (Qty 8):** Identical **$5/8\text{ in} \times 1.50\text{ in}$ solid 6061-T6** flat bars ($L = 16.00\text{ in}$ pivot-to-pivot, $17.50\text{ in}$ overall with $0.75\text{ in}$ radiused ends).
  * *Why solid bar over hollow tube:* $36\%$ stiffer in-plane, drops straight into the $0.65\text{ in}$ housing slot, eliminates crush sleeves, provides $5\times$ bearing length for $1/4\text{ in}$ gear dowel pins, and adds only $\approx 4\text{ lb}$ across all 8 arms.
* **Bolted Cross-Braces (Qty 4):** $1.00\text{ in} \times 1.00\text{ in} \times 3.42\text{ in}$ solid 6061-T6 bars, end-tapped $3/8\text{-}16$ and bolted through the outboard arm faces.
* **Monolithic DP 6 Synchronizing Gear Sectors (Qty 8):** Wire-EDM cut from $1/2\text{ in}$ **17-4PH H1150** stainless steel ($4.00\text{ in}$ pitch diameter, $15^\circ$ tooth pitch, half-tooth phased $7.5^\circ$ between East and West). Each sector is a single monolithic part with a full $360^\circ$ circular hub ($R = 0.85\text{ in}$) wrapping the $0.875\text{ in}$ bushing bore and an integral bolted/doweled mounting tang on the inboard arm face.
* **Pivot Shafts & Bushings:** Precision $3/4\text{ in}$ 316 SS shafts, end-tapped **$3/8\text{-}16$** on both ends and retained with $1.25\text{ in}$ OD stainless washers + $3/8\text{-}16$ hex bolts (with Loctite) over **Igus iglide G** flanged PTFE bushings.
* **Lift Actuator (`LP38-300`) & Lost-Motion Drawbar Springs:**
  * `LP38-300` ($20.08\text{--}31.89\text{ in}$, $300\text{ mm}$ stroke) pins elbow-to-elbow into inboard twin-ear U-clevises ($2.05\text{ in}$ inboard offset) $\rightarrow$ **$31.79\text{ in}$** (flat stow) to **$20.26\text{ in}$** (full lift), preserving $3\text{--}4\text{ mm}$ hard-stop margin at both ends.
  * Twin $380\text{ lb}$ ($760\text{ lb}$ total) lost-motion drawbar springs at $Y = \pm 3.45\text{ in}$ engage below $\alpha = 29^\circ$ to assist shallow-angle liftoff and trim gravity-only lift actuator load to $\approx 255\text{ lb}$.

### 3.3 Pitch-Inner / Roll-Outer Co-Planar Gimbal & Tilt Linkages
Flipping to **Pitch-Inner / Roll-Outer** lets the existing $86\text{ in}$ welded upper ladder truss carry the Roll actuator directly—completely eliminating any heavy cantilevered E–W Roll beam:

* **Top Yoke ($Z = Z_{\text{top}}$):** Stepped side plates at $Y = \pm 2.65\text{ in}$, bridge plate, and twin symmetric Pitch saddle ears at $X = \pm 1.60\text{ in}$ supporting the continuous $3/4\text{ in}$ 316 SS Pitch through-shaft along $X$ at $Z_{\text{gimb}}$ ($4.10\text{ in}$ above $Z_{\text{top}}$).
* **Co-Planar Gimbal Cross-Block (`pitchGroup`, $\pm 36^\circ$):** Solid 6061-T6 block keyed to the $3/4\text{ in}$ Pitch through-shaft, with **two separate bolted flanged $3/4\text{ in}$ 316 SS Roll stub trunnions** on the North ($+Y$) and South ($-Y$) faces (zero shaft intersection).
* **Symmetric Centerline Pitch Spine ($X = 0$):** $1.50\text{ in} \times 1.25\text{ in}$ tube running $Y = -7.60\text{ in}$ to $+19.50\text{ in}$ at $Z_{\text{rel}} = -1.65\text{ in}$ with North/South root gussets. Straddled symmetrically by the Pitch saddle ears and stays $+1.36\text{ in}$ clear below the upper truss at full $\pm 42^\circ$ Roll.
* **Pitch Actuator (`LP38-150`, $14.17\text{--}20.08\text{ in}$):**
  * Rear M10 pin on North face of Top Yoke: $(0.00, +3.15, Z_{\text{yoke}} + 1.20)\text{ in}$.
  * Front M10 pin at North end of Pitch Spine: $(0.00, +19.50, Z_{\text{rel}} = -0.80)\text{ in}$.
  * **Monotonic Stroke:** $15.25\text{ in}$ ($+36^\circ$) $\rightarrow$ $16.48\text{ in}$ ($0^\circ$) $\rightarrow$ $18.96\text{ in}$ ($-36^\circ$); clears the $Z = 7.25\text{ in}$ North stow-lock rod by $+0.31\text{ in}$ at flat stow.
* **Roll Actuator (`LP38-200`, $16.14\text{--}24.02\text{ in}$):**
  * Rear M10 pin in South drop-crank U-clevis on Pitch Spine: $(0.00, -7.60, Z_{\text{rel}} = -3.60)\text{ in}$.
  * Front M10 pin **directly under the welded upper ladder truss** (`rollGroup`): $(-19.50, -7.60, Z_{\text{rel}} = 0.00)\text{ in}$.
  * **Monotonic Stroke:** $17.30\text{ in}$ ($-42^\circ$) $\rightarrow$ $19.83\text{ in}$ ($0^\circ$) $\rightarrow$ $22.07\text{ in}$ ($+42^\circ$).

### 3.4 Upper Welded Ladder Truss & 90" North Windscreen
* **Upper Truss:** $86.0\text{ in}$ E–W $\times$ $42.8\text{ in}$ N–S welded from $1.0\text{ in} \times 1.0\text{ in} \times 1/8\text{ in}$ 6061-T6 tubing (all-$90^\circ$ square cuts, no mitered diagonals). Outer rails land directly beneath the Renogy 590W aluminum frame lip. Twin bolted $1/2\text{ in}$ Roll pillow blocks sit at $Y = \pm 2.35\text{ in}$ with internal crush sleeves.
* **90" Aerodynamic Windscreen:** $-28^\circ$ matte HDPE ramp ($Y_{\text{crest}} = +23.0\text{ in}$, $Z_{\text{crest}} = 12.80\text{ in}$), split into two bolted $\approx 45\text{ in}$ halves backed by 8 triangular aluminum gussets.

### 3.5 Wide 64" $\times$ 33" Highway Stow Lock (With All Audit Fixes)
* **Lock Stance:** 4 gusseted dual-ear shoot-bolt lock towers + rubber bump-stops at $X = \pm 32.0\text{ in}$, $Y = \pm 16.5\text{ in}$ ($Z_{\text{pin}} = 7.25\text{ in}$), cutting 80 mph highway wing overhang to $12.85\text{ in}$ per side.
* **Kinematic 4-Pin Hole Pattern (Upper-Truss Lock Tabs):** 1 tight round locating hole ($+0.015\text{ in}$), 1 E–W slotted hole, and 2 clearance holes ($+0.060\text{ in}$) to eliminate binding from weld distortion or thermal expansion.
* **Single-Ended Under-Slung `LP38-50`:** Mounted at $Z = 5.25\text{ in}$ ($2.00\text{ in}$ directly below the South $1/2\text{ in}$ 316 SS tie-rod), driving a vertical clevis dog stabilized by a **Delrin anti-pitch linear slide guide rail** ($Z = 4.15\text{ in}$).
* **Outboard 90° Bellcranks & Transfer Rod:** Opposite-hand bellcranks at $X = +22.5\text{ in}$, $Y = \pm 12.85\text{ in}$ ($R = 2.30\text{ in}$, $\pm 25^\circ \rightarrow 1.94\text{ in}$ stroke) drive the $1/2\text{ in}$ 316 SS N–S transfer rod at $X = +26.15\text{ in}$ ($+8.2\text{ in}$ clear of the scissor elbows) through:
  * **4 articulated 2-pin dogbone links** (prevents rod bending from bellcrank arc offset),
  * **4 slip-on cross-pinned clevis collars** (prevents axial slip on all tie-rods), and
  * **5 bolt-on `Igus KSTI-08`** ($1/2\text{ in}$ inch bore) self-aligning polymer pillow blocks.
* **Verification:** 2 mandatory IP67 inductive proximity sensors at the far locking towers (`SE` and `NW`) plus a manual emergency release pin.

---

## 4. Actuators, Electronics & Safety Firmware

### 4.1 All-LP38 Actuator Set (Pepe Zhang — $\approx \$260/\text{set}$)
All four units share identical IP67 marine specs: 12V DC, $2{,}000\text{ N}$ dynamic, $210\text{ mm}$ ($8.27\text{ in}$) dead length, $38\text{ mm}$ motor OD, $33\text{ mm}$ barrel OD, $22\text{ mm}$ 316 SS rod, $30\text{ mm}$ rear eye, $16\text{ mm}$ front tang (M10 pins), Dual Hall sensors, and Deutsch DT06-6S connectors.

| Axis | Model | Stroke | Retracted / Extended | Working Range in Tracker |
| :--- | :--- | :--- | :--- | :--- |
| **Lift** | `LP38-300` | $300\text{ mm}$ ($11.81\text{ in}$) | $20.08\text{ in} / 31.89\text{ in}$ | $31.79\text{ in}$ (stow) $\rightarrow$ $20.26\text{ in}$ (full lift) |
| **Roll (E–W)** | `LP38-200` | $200\text{ mm}$ ($7.87\text{ in}$) | $16.14\text{ in} / 24.02\text{ in}$ | $17.30\text{ in}$ ($-42^\circ$) $\rightarrow$ $22.07\text{ in}$ ($+42^\circ$) |
| **Pitch (N–S)** | `LP38-150` | $150\text{ mm}$ ($5.91\text{ in}$) | $14.17\text{ in} / 20.08\text{ in}$ | $15.25\text{ in}$ ($+36^\circ$) $\rightarrow$ $18.96\text{ in}$ ($-36^\circ$) |
| **Stow Lock** | `LP38-50` | $50\text{ mm}$ ($1.97\text{ in}$) | $10.24\text{ in} / 12.20\text{ in}$ | $1.94\text{ in}$ bellcrank sweep |

### 4.2 ESP32 Control & Soft-Stop Stow Logic
1. **Non-Volatile Hall Counts:** Save all actuator Hall counts to ESP32 flash so a 12V battery disconnect never loses zero.
2. **Analytical ROOF GUARD:** Continuously enforces $\ge 2.2\text{ in}$ roof clearance, $\ge 1.0\text{ in}$ windscreen clearance, and $\ge 1.15\text{ in}$ stow-lock tower clearance by auto-lifting or clamping extreme combined corners.
3. **Two-Stage Soft-Stop Stow Sequence:**
   * Level Pitch and Roll to $0^\circ / 0^\circ$ while elevated ($\alpha \ge 22^\circ$).
   * Retract `LP38-300` down to $\alpha = 4.8^\circ$ using **Hall count + soft current-limit touchdown** onto the 4 rubber bump-stops (never stalling at full $2{,}000\text{ N}$ into the stops).
   * Drive `LP38-50` lock stroke until both IP67 proximity sensors read **`2/2 LOCKED`**.
4. **Wind Auto-Stow:** Triggered automatically whenever anemometer gusts reach $\ge 35\text{ mph}$.

---

## 5. Fabrication, Sourcing & TIG Welding Plan

### 5.1 Outsourced Precision Parts ($\approx \$200\text{--}\$360/\text{tracker}$ in 8-Unit Batch)
* **Scissor Arms (Qty 8):** CNC-machined from a single CAD file in $5/8\text{ in} \times 1.50\text{ in}$ 6061-T6 solid bar ($\approx \$120\text{--}\$190/\text{set}$ including stock). Guarantees dead-accurate $16.000\text{ in}$ center-to-center hole spacing and dowel alignment without drill-press stack-up error.
* **DP 6 Gear Sectors (Qty 8):** **Wire-EDM stack-cut** from $1/2\text{ in}$ **17-4PH H1150** stainless steel (zero kerf taper, burr-free involute teeth, monolithic hub + tang).
* **Gimbal Cross-Block & Clevises:** CNC-machined 6061-T6 aluminum; laser/waterjet-cut $3/8\text{ in}$ housing plates and $1/4\text{ in}$ gussets.

### 5.2 Off-the-Shelf Hardware Sourcing
* **Pivot Shafts:** Custom-cut & end-tapped ($3/8\text{-}16$) $3/4\text{ in}$ 316 SS shafts from **MISUMI USA** (no setup fee, MOQ = 1), or precision-ground $3/4\text{ in}$ 316 SS shafting from **McMaster-Carr**.
* **Bushings:** **Igus iglide G** (`GFI-1214-06/-08/-12`) all-polymer flanged PTFE bushings ($\approx \$2.25$ ea)—zero rust and zero galvanic corrosion against 6061-T6 aluminum.
* **Stow-Lock Tie-Rod Guides:** 5× **Igus igubal `KSTI-08`** ($1/2\text{ in}$ inch bore, *not* metric `KSTM-08`) bolt-on self-aligning polymer pillow blocks.
* **Rods & Fasteners:** $1/2\text{ in}$ 316 SS tie-rods, M10 316 SS clevis pins, flanged bronze bushings, and 316 SS hardware (McMaster-Carr).

### 5.3 In-House TIG Welding Plan (6061-T6 Base & Upper Truss)
* **Tungsten Choice:** **$3/32\text{ in}$ ($2.4\text{ mm}$) 2% Lanthanated (Blue / WL20)**—ideal for $1/8\text{--}3/16\text{ in}$ 6061-T6 aluminum on AC ($\approx 120\text{--}210\text{ A}$) with matching $3/32\text{ in}$ collet/gas lens and pure argon shielding.
* **Tungsten Prep (Dry Grinding Only):**
  * **Never grind tungsten wet**—water or coolant causes thermal shock micro-cracks (tip splitting/spitting into the weld puddle) and contaminates aluminum welds.
  * Use an enclosed dry diamond sharpener (e.g., TOOLIOM handheld grinder) with light, brief passes, lengthwise grind lines ($22.5^\circ\text{--}30^\circ$ taper), and a $\approx 1/32\text{ in}$ truncated flat tip for AC balance. Keep aluminum electrodes strictly separate from stainless steel.

---

## 6. Step-by-Step Prototype #1 Build Sequence

1. **Pre-Build Sign-Off & Ordering:** Run final peer review on Rev 8 (`claude-option-a-rev8-brief.md` + `option-a-transverse-tracker.html`), then order the 4-actuator LP38 sample set, MISUMI shafts, Igus `GFI-1214` / `KSTI-08` bearings, CNC scissor arms, and Wire-EDM 17-4PH gear sectors.
2. **Weld Structural Frames:** Cut all $90^\circ$ 6061-T6 tubes, fixture flat on a welding table to minimize distortion, and TIG weld the lower base frame ($83.5\text{ in} \times 34.5\text{ in}$) and upper ladder truss ($86.0\text{ in} \times 42.8\text{ in}$).
3. **Assemble Diamond Scissor & Lift Drive:** Bolt the 17-4PH gear sectors and $1\text{ in} \times 1\text{ in}$ cross-braces to the 8 solid arms, install the full-depth lower housing + debris pan, seat all $3/4\text{ in}$ shafts with Igus bushings, install `LP38-300` + twin $380\text{ lb}$ drawbar springs, and bench-cycle from $4.8^\circ$ to $50.5^\circ$.
4. **Assemble Co-Planar Gimbal & Tilt Drives:** Mount the top yoke, Pitch through-shaft, co-planar cross-block with bolted Roll stub trunnions, centerline Pitch spine, `LP38-150` Pitch actuator, and direct-to-truss `LP38-200` Roll actuator. Verify full $\pm 36^\circ$ Pitch / $\pm 42^\circ$ Roll travel with zero interference.
5. **Install & Tune 64" $\times$ 33" Stow Lock:** Bolt down the 4 lock towers, bump-stops, 5 `Igus KSTI-08` pillow blocks, under-slung `LP38-50` + Delrin anti-pitch slide, 90° bellcranks, 2-pin dogbones, and slip-on cross-pinned collars. Match-verify the kinematic round/slot/clearance lock tabs and both IP67 proximity sensors (`2/2 LOCKED`).
6. **Final Integration & Bench Test:** Mount the 90" HDPE windscreen and Renogy 590W panel, wire the ESP32 controller + anemometer, calibrate Hall zero points in flash, and verify ROOF GUARD and two-stage soft-stop wind stow before RV roof mounting.