# Master Engineering & Build Guide: 3-RPS Transverse Tubular Solar Tracker (Rev 1)

**Project:** RV Rooftop 2-Axis Solar Tracker for Renogy 590W Panel (Alternative Architecture Archive)  
**Architecture:** Asymmetric Transverse 3-RPS Parallel Manipulator + 3× Identical 450 mm Inline Tubular Actuators + Vertically Offset 2-Pin U-Joints with Axial Swivel  
**Companion 3D CAD Simulator:** `3rps-solar-tracker.html` *(1:1 coordinates, Follow U-Joint inspector, and bellcrank stow lock)*  
**Current Engineering Status:** **NOT GO FOR CAD YET** *(See Section 6 for Claude's Python statics audit blockers and required fixes before cutting metal)*

---

## 1. Executive Summary & Design Concept

The **3-RPS (Revolute–Prismatic–Spherical)** architecture was designed as a low-part-count alternative to the Option A diamond scissor lift, aiming to eliminate the 8 scissor arms, 8 Wire-EDM gear sectors, co-planar gimbal cross, and drawbar springs by using **three identical high-force inline tubular linear actuators** to control Lift, Pitch, and Roll simultaneously.

* **Transverse Roof Orientation:** Mounts the Renogy 590W panel ($89.7\text{ in}$ E–W $\times$ $44.6\text{ in}$ N–S $\times$ $1.38\text{ in}$ thick; $\approx 100\text{ lb}$ total moving mass with welded upper truss) transversely across the RV roof, placing the $90\text{ in}$ aerodynamic windscreen along the North ($+Y$) leading edge.
* **Stowed Height:** **$12.38\text{ in}$ ($\approx 12.4\text{ in}$)** panel top (windscreen crest at **$12.50\text{ in}$**), staying comfortably below a standard $13.5\text{--}14.0\text{ in}$ RV rooftop A/C unit.
* **Wide Highway Stow Lock:** $64\text{ in} \times 33\text{ in}$ four-corner shoot-bolt lock stance ($X = \pm 32.0\text{ in}$, $Y = \pm 16.5\text{ in}$) driven by a single tucked under-slung `LP38-50` actuator and twin $90^\circ$ bellcranks.

---

## 2. Master Geometry & Coordinate System (1:1 with Simulator)

* **Engineering Coordinate Frame:** $+X = \text{East}$, $+Y = \text{North (Front / Windscreen)}$, $+Z = \text{Up from RV roof deck } (Z = 0.00\text{ in})$.
* **RV Roof Envelope:** $98.0\text{ in}$ wide E–W; lower base frame inset to $83.5\text{ in}$ E–W $\times$ $34.5\text{ in}$ N–S.

### 2.1 Base Revolute Hinges ($B_i$) & Upper Platform U-Joint Pins ($P_i$)

| Leg | Base Revolute Hinge $B_i$ ($Z = 2.25\text{ in}$) | Upper U-Joint X-Pin $P_i$ ($Z_{\text{stow}} = 9.25\text{ in}$) | Flat-Stow Horizontal Span $\Delta R$ | Revolute Plane Normal ($n_i$) |
| :--- | :--- | :--- | :--- | :--- |
| **Leg 0 (Center N–S)** | $(0.00\text{ in}, -16.50\text{ in}, 2.25\text{ in})$ | $(0.00\text{ in}, +9.40\text{ in}, 9.25\text{ in})$ | $25.90\text{ in}$ | $(-1.000,\; 0.000)$ |
| **Leg 1 (East)** | $(+41.00\text{ in}, +1.00\text{ in}, 2.25\text{ in})$ | $(+16.50\text{ in}, -7.40\text{ in}, 9.25\text{ in})$ | $25.90\text{ in}$ | $(+0.324,\; -0.946)$ |
| **Leg 2 (West)** | $(-41.00\text{ in}, +1.00\text{ in}, 2.25\text{ in})$ | $(-16.50\text{ in}, -7.40\text{ in}, 9.25\text{ in})$ | $25.90\text{ in}$ | $(+0.324,\; +0.946)$ |

### 2.2 Flat-Stow & Tracking Envelope (Modeled in Rev 1)
* **Upper U-Joint Vertical Pin Offset:** $1.00\text{ in}$ (Upper X-Pin at $Z = 9.25\text{ in}$, Lower Y-Pin at $Z = 8.25\text{ in}$).
* **Flat-Stow Actuator Pin-to-Pin ($L_{\min}$):** $25.58\text{ in}$ ($\Delta Z = 6.00\text{ in}$ to lower U-joint pin $\rightarrow$ **$13.0^\circ$** flat-stow elevation angle).
* **Full-Extension Pin-to-Pin ($L_{\max}$):** $43.30\text{ in}$ ($450\text{ mm} / 17.72\text{ in}$ stroke).
* **Max Flat Center Height ($Z_c$):** $\approx 38.2\text{--}39.0\text{ in}$.
* **Target Tracking Range:** $\pm 36^\circ$ Pitch (N–S) and $\pm 42^\circ$ Roll (E–W) *(Note: Claude's audit confirmed that a $450\text{ mm}$ stroke reaches $\approx \pm 35^\circ$ Roll; see Section 6)*.

---

## 3. Complete Mechanical Architecture

### 3.1 Streamlined Lower Base Frame & Gusseted Base Hinges
* **Base Frame:** Single clean $83.5\text{ in}$ E–W $\times$ $34.5\text{ in}$ N–S perimeter welded from $1.5\text{ in} \times 1.5\text{ in} \times 1/8\text{ in}$ 6061-T6 aluminum tubing (all-$90^\circ$ square cuts, rails centered at $X = \pm 41.0\text{ in}$ and $Y = \pm 16.5\text{ in}$).
* **Internal Bracing:** One center E–W tie-bar at $Y = +1.0\text{ in}$ reacting the opposing horizontal thrust of East/West Legs 1 & 2, plus three N–S cross-stringers at $X = -32.0\text{ in},\; 0.0\text{ in},\; +32.0\text{ in}$.
* **Heavy-Duty Base Revolute Hinges (Qty 3):** $5.6\text{ in} \times 4.0\text{ in} \times 0.25\text{ in}$ baseplates with twin $0.50\text{ in}$ thick clevis ears, longitudinal ($1.85\text{ in}$) and lateral ($1.05\text{ in}$) triangular aluminum gussets, bronze/PTFE bushings, and $1/2\text{ in}$ 316 SS through-pins.

### 3.2 Three Identical 450 mm Inline Tubular Actuators
* **Why Inline Tubular:** Parallel-motor actuators have a side-mounted motor canister that hangs down into the RV roof at $13^\circ$ flat stow. Inline tubular units keep the motor coaxial with the barrel.
* **Modeled Envelope (1:1 in Simulator):** $\varnothing 50\text{ mm}$ ($1.97\text{ in}$) motor housing, $\varnothing 44\text{ mm}$ ($1.73\text{ in}$) outer barrel, $\varnothing 25\text{ mm}$ ($0.98\text{ in}$) 316 SS piston rod, $450\text{ mm}$ ($17.72\text{ in}$) stroke, $3{,}500\text{--}4{,}000\text{ N}$ dynamic force, $\ge 6{,}000\text{ N}$ static hold, IP67, Dual Hall sensors, Deutsch DT06-6S connectors.
* **Dead-Length Reality Check:** Rev 1 modeled a $200\text{--}225\text{ mm}$ dead length ($L_{\min} = 25.58\text{ in}$). Real $4{,}000\text{ N}$ inline actuators (such as **TiMOTION JP4**) run closer to **$289\text{ mm}$ ($11.38\text{ in}$) dead length** ($L_{\min} \approx 29.10\text{ in}$), which requires shifting the hinge points $\approx 5\text{ in}$ outward before CAD.

### 3.3 Upper 3-DOF Vertically Offset 2-Pin U-Joint + Axial Swivel
Standard off-the-shelf Heim/spherical rod ends bind around $20^\circ\text{--}30^\circ$, and industrial driveline U-joints are rated for torque rather than $900\text{ lb}$ axial push/pull.

* **Vertically Offset 2-Pin U-Joint ($\Delta Z = 1.00\text{ in}$, $\pm 60^\circ$ swing):**
  * **Upper X-Pin:** Solid $1/2\text{ in}$ 316 SS through-pin seated in twin upper-truss clevis ears with Igus iglide G flanged PTFE bushings.
  * **CNC Center Block (Qty 3):** Simple $1.35\text{ in} \times 1.35\text{ in} \times 2.05\text{ in}$ 6061-T6 block with two perpendicular bores offset vertically by $1.00\text{ in}$ (zero pin intersection, $\approx \$15\text{--}\$25$ each CNC-machined).
  * **Lower Y-Pin:** Solid $1/2\text{ in}$ 316 SS through-pin seated in a pivoting lower clevis fork.
* **Mandatory 3rd-Axis Axial Swivel ($\gamma$):**
  * Because linear actuator piston rods are internally keyed against rotation, combined Pitch + Roll requires a $360^\circ$ axial swivel between the actuator rod tip and lower clevis fork.
  * **Audit Upgrade Required:** Must use a **captured flanged thrust collar / castle nut with cotter pin** (never a plain locknut, which can unscrew under cyclic twisting).

### 3.4 Wide 64" $\times$ 33" Highway Stow Lock & Under-Slung LP38-50
* **Lock Stance:** 4× gusseted dual-ear shoot-bolt lock towers + rubber bump-stops at $X = \pm 32.0\text{ in},\; Y = \pm 16.5\text{ in}$ ($Z_{\text{pin}} = 8.75\text{ in}$), cutting 80 mph highway wing overhang on the $89.7\text{ in}$ panel from $32\text{ in}$ down to $12.85\text{ in}$ per side.
* **Single-Ended Under-Slung `LP38-50`:** Mounted horizontally inside the South perimeter rail at $Z = 6.75\text{ in}$ ($2.00\text{ in}$ directly below the South $1/2\text{ in}$ 316 SS tie-rod, leaving $1.00\text{ in}$ open air gap above the $\varnothing 38\text{ mm}$ motor housing). Rear clevis pins to the $X = -18.0\text{ in}$ South riser; front rod tang drives a vertical clevis dog clamped to the South tie-rod ($50\text{ mm} / 1.94\text{ in}$ stroke).
* **Twin 90° Bellcranks & N–S Transfer Rod:** Pivots at $X = +8.5\text{ in},\; Y = \pm 14.2\text{ in}$ ($R = 2.30\text{ in}$, $\pm 25^\circ$ sweep). South rod slides East ($+X$) to lock SE/SW pins; South bellcrank drives N–S transfer rod North ($+Y$); North bellcrank pulls North rod West ($-X$) to lock NE/NW pins.
* **5× Bolt-On Polymer Pillow Blocks:** 4× mid-span E–W tie-rod guides ($X = \pm 18.0\text{ in},\; Y = \pm 16.5\text{ in}$) + 1× center N–S transfer rod guide ($X = +10.8\text{ in},\; Y = +1.0\text{ in}$). *(Must order inch-bore **`Igus KSTI-08`** for $1/2\text{ in}$ rod, not metric `KSTM-08`.)*
* **Verification:** 2× mandatory IP67 inductive proximity sensors at the far locking towers (`SE` and `NW`).

### 3.5 Upper Welded Ladder Truss & 90" North Windscreen
* **Upper Truss:** $86.0\text{ in}$ E–W $\times$ $42.8\text{ in}$ N–S welded from $1.0\text{ in} \times 1.0\text{ in} \times 1/8\text{ in}$ 6061-T6 tubing (all-$90^\circ$ square cuts), with $1.0\text{ in} \times 1.5\text{ in}$ lock cross-bars at $Y = \pm 16.5\text{ in}$ carrying 4× bored $0.65\text{ in}$ thick lock tabs.
* **90" Aerodynamic Windscreen:** $-28^\circ$ matte HDPE ramp ($Y_{\text{crest}} = +23.0\text{ in},\; Z_{\text{crest}} = 12.50\text{ in}$), split into two bolted $\approx 45\text{ in}$ halves backed by 8 triangular aluminum gussets.

---

## 4. Control Architecture & Two-Stage Stow Firmware

* **Coupled 3-RPS Inverse Kinematics (ESP32):** Computes parasitic $(X_c, Y_c, \text{Yaw})$ via Newton–Raphson iteration so all 3 leg planes remain aligned with the base revolute hinges, then outputs exact leg lengths $(L_0, L_1, L_2)$ to the 3 Dual-Hall actuators.
* **Analytical `ROOF GUARD`:** Continuously checks the tilted panel, truss, lock tabs, all 4 lock towers, the $90\text{ in}$ windscreen, and all 3 actuator barrels/base clevises—auto-lifting or clamping tilt to stay $\ge 2.2\text{ in}$ off the RV roof, $\ge 1.2\text{ in}$ off lock towers, and $\ge 1.0\text{ in}$ off the windscreen and actuator housings.
* **Two-Stage Stow Sequence:**
  1. Level Pitch & Roll to $0^\circ / 0^\circ$ while elevated ($Z \ge 17.0\text{ in}$).
  2. Retract all 3 identical actuators **in lockstep** down to flat stow using **Hall count + soft current-limit touchdown** onto the 4 rubber bump-stops (never stalling at full $4{,}000\text{ N}$ into the stops).
  3. Drive `LP38-50` until both IP67 proximity sensors read **`2/2 LOCKED`**.
* **Wind Auto-Stow:** Triggered automatically at $\ge 35\text{ mph}$ anemometer gusts.

---

## 5. Fabrication, Sourcing & TIG Welding Plan

### 5.1 Outsourced Precision Parts
* **Offset U-Joint Center Blocks (Qty 3) & Lower Clevis Forks (Qty 3):** CNC-machined 6061-T6 aluminum (JLCCNC / PCBWay; $\approx \$45\text{--}\$75$ for 3 blocks).
* **Base Hinge Plates, Gussets, Bellcranks & Lock Towers:** Laser/waterjet-cut $1/4\text{ in}$–$1/2\text{ in}$ 6061-T6 aluminum (SendCutSend).

### 5.2 Off-the-Shelf Hardware
* **Main Actuators:** 3× identical $450\text{ mm}$ stroke, $3{,}500\text{--}4{,}000\text{ N}$ IP67 inline tubular 12V actuators (Dual Hall, Deutsch DT06-6S).
* **Stow-Lock Actuator:** 1× `LP38-50` ($50\text{ mm}$ stroke, $2{,}000\text{ N}$, IP67).
* **Bearings & Bushings:** **Igus iglide G** flanged PTFE bushings for all $1/2\text{ in}$ U-joint and base hinge pins; 5× **Igus igubal `KSTI-08`** ($1/2\text{ in}$ inch bore) self-aligning polymer pillow blocks for the stow-lock tie-rod guides.
* **Fasteners & Rods:** $1/2\text{ in}$ 316 SS through-pins, $1/2\text{ in}$ 316 SS tie-rods, bronze/PTFE thrust washers, and 316 SS hardware (McMaster-Carr).

### 5.3 In-House TIG Welding Plan (6061-T6 Base & Upper Truss)
* **Filler Rod:** Use **$3/32\text{ in}$ ER4043 or ER5356** aluminum TIG filler rod on the 6061-T6 frames *(never use ER308L stainless rod on aluminum)*.
* **Tungsten Electrode:** **$3/32\text{ in}$ ($2.4\text{ mm}$) 2% Lanthanated (Blue / WL20)** on AC ($\approx 120\text{--}210\text{ A}$) with pure argon shielding.
* **Tungsten Prep (Dry Grinding Only):** Grind lengthwise ($22.5^\circ\text{--}30^\circ$ taper) with a $\approx 1/32\text{ in}$ truncated flat tip on a dedicated dry diamond wheel (e.g., TOOLIOM enclosed sharpener). Never grind wet—coolant/water causes thermal micro-cracking and weld contamination.

---

## 6. Critical Audit Findings (Claude Rev 1 Python Statics Audit) — Must Resolve Before Building

Before moving the 3-RPS design to CAD or ordering parts, an independent Python statics audit of `3rps-solar-tracker.html` identified **three fundamental physics blockers** and **five fixable mechanical details**:

### 6.1 Three Major Blockers
1. **Severe Actuator Side-Loading ($50\text{--}1{,}200\text{ lb}$ Gravity / $250\text{--}2{,}200\text{ lb}$ Wind):** Because the 3-RPS legs carry all lateral and yaw loads on the panel at shallow elevation angles, massive cantilever bending is pushed directly into the inline actuator rods and seals (which are rated for near-zero side load).
   * *To fix:* Must add a **passive central telescoping column + gimbal** (converting to a 3-UPS + 1-PU) to absorb all lateral/yaw loads off the 3 actuators.
2. **Near-Singular Poses Inside the Tracking Range:** At shallow lift heights with steep Pitch (e.g., $+24^\circ$ Pitch near minimum lift), the asymmetric transverse triangle approaches kinematic singularity, causing leg axial forces to spike to **$\approx 7{,}900\text{ lb}$** under $100\text{ lb}$ of gravity alone.
3. **Actuator Dead Length & Roll Limit:** Real $4{,}000\text{ N}$ inline units (e.g., TiMOTION JP4) have a **$289\text{ mm}$** dead length rather than $200\text{ mm}$, requiring $\approx 5\text{ in}$ hinge relocation—and a $450\text{ mm}$ stroke only reaches **$\approx \pm 35^\circ$ Roll**, not $\pm 42^\circ$.

### 6.2 Five Fixable Mechanical & Firmware Details
1. **Captured Axial Swivel:** Replace the plain locknut on the 3-DOF swivel stud with a captured flanged collar / castle nut + cotter pin so cyclic twisting cannot unscrew it.
2. **Articulated Bellcrank Links:** Add **2-pin dogbone links or slotted clevis eyes** between the $90^\circ$ bellcranks and $1/2\text{ in}$ tie-rods to absorb the $0.215\text{ in}$ arc cosine offset without bending the tie-rods past yield.
3. **Inch-Bore Polymer Pillow Blocks:** Order **`Igus KSTI-08`** ($1/2\text{ in}$ bore), **not** `KSTM-08` ($8\text{ mm}$ metric bore).
4. **Kinematic Shoot-Bolt Hole Pattern:** Machine the 4 upper-truss lock tabs as **1 tight round hole + 1 slotted hole + 2 clearance holes** so weld distortion and thermal expansion never bind the pins.
5. **Soft-Stop Stow Firmware:** Stop the 3 actuators on Hall count / soft current limit at bump-stop touchdown instead of driving full force into the rubber stops.

---

## 7. Step-by-Step Build Sequence (If Reviving 3-RPS After Resolving Section 6)

1. **Resolve Section 6 Blockers in CAD:** Add a passive central telescoping column/gimbal (or re-optimize leg geometry/stroke for $289\text{ mm}$ dead length), verify zero singularities in Python statics, and update the 5 mechanical details.
2. **Order Hardware & CNC Parts:** Order the 3× $450\text{ mm}$ inline actuators, 1× `LP38-50`, 3× CNC offset U-joint blocks + lower forks, waterjet gussets/bellcranks, `Igus KSTI-08` pillow blocks, and `Igus iglide G` bushings.
3. **Weld Structural Frames:** Cut all $90^\circ$ 6061-T6 tubes, fixture flat, and TIG weld the lower base frame ($83.5\text{ in} \times 34.5\text{ in}$) and upper ladder truss ($86.0\text{ in} \times 42.8\text{ in}$).
4. **Assemble Base Hinges, U-Joints & Actuators:** Bolt down the 3 gusseted base revolute clevises, install the 3 offset U-joints + captured axial swivels on the upper truss, pin the 3 identical actuators, and bench-verify full-stroke bind-free articulation.
5. **Install & Tune 64" $\times$ 33" Stow Lock:** Mount the 4 lock towers, bump-stops, 5 `Igus KSTI-08` pillow blocks, under-slung `LP38-50` with anti-pitch slide guide, $90^\circ$ bellcranks, 2-pin dogbone links, and both IP67 proximity sensors (`2/2 LOCKED`).
6. **Final Integration & Bench Test:** Mount the $90\text{ in}$ HDPE windscreen and Renogy 590W panel, flash the ESP32 3-RPS IK + `ROOF GUARD` + soft-stop stow firmware, and test wind auto-stow before RV roof installation.