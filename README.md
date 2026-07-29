# GNSS_Introduction

# GNSS Fundamentals for Precise Robot Localization

_An introduction to the concepts behind the localization stack: how satellite positioning works, why it is not accurate enough on its own, and what RTK, PPP, dual antennas and INS fusion each add on top._

**Audience:** engineers joining the localization work who need the conceptual model before touching configuration values. **Scope:** theory and vocabulary only. Receiver-specific parameters live in the configuration documents, not here.

---

## Table of contents

1. [The problem in one page]
2. [What a GNSS receiver actually does]
3. [The two measurements: pseudorange and carrier phase]
4. [The error budget]
5. [Correction methods: the OSR and SSR families]
6. [How corrections reach the receiver: RTCM and NTRIP]
7. [Why two antennas]
8. [Why an IMU: GNSS/INS integration]
9. [Coordinate frames, datums and conventions]
10. [Reading solution quality]
11. [Common failure modes]
12. [Glossary]
13. [References]

---

## 1. The problem in one page

A robot navigating outdoors needs two things from its positioning system:

- **Position** — where the vehicle reference point is, in a known frame, to centimetres.
- **Attitude** — which way it is facing (heading), and its pitch and roll.

A consumer GPS chip gives you neither at the required quality. It gives you a position good to a few metres, and no heading at all unless the vehicle is moving fast enough to infer direction of travel. Every technology in this document exists to close one of those two gaps:

|Gap|Technology that closes it|Section|
|---|---|---|
|Metre-level position → centimetre-level|Carrier phase + corrections (RTK / PPP)|[3](https://claude.ai/chat/d335a5c9-8285-4644-9165-68ce413ede8d#3-the-two-measurements-pseudorange-and-carrier-phase), [5](https://claude.ai/chat/d335a5c9-8285-4644-9165-68ce413ede8d#5-correction-methods-the-osr-and-ssr-families)|
|No heading when stationary|Dual antenna (GNSS attitude)|[7](https://claude.ai/chat/d335a5c9-8285-4644-9165-68ce413ede8d#7-why-two-antennas)|
|Dropouts under bridges, trees, buildings|Inertial sensors + wheel odometry (INS fusion)|[8](https://claude.ai/chat/d335a5c9-8285-4644-9165-68ce413ede8d#8-why-an-imu-gnssins-integration)|
|Corrections have to physically arrive|RTCM over NTRIP|[6](https://claude.ai/chat/d335a5c9-8285-4644-9165-68ce413ede8d#6-how-corrections-reach-the-receiver-rtcm-and-ntrip)|

Everything else is detail about _how well_ and _at what cost_.

---

## 2. What a GNSS receiver actually does

### 2.1 GNSS is not GPS

**GPS** is one constellation, operated by the United States. **GNSS** (Global Navigation Satellite System) is the umbrella term for all of them:

|Constellation|Operator|Notes|
|---|---|---|
|GPS|USA|The original; L1/L2/L5|
|GLONASS|Russia|FDMA on legacy signals, which complicates multi-constellation RTK|
|Galileo|EU|Best-in-class signal design, E1/E5|
|BeiDou|China|Largest constellation by satellite count|
|QZSS / NavIC|Japan / India|Regional augmentation|

A modern geodetic receiver tracks all of them simultaneously. More constellations means more satellites in view, better geometry, and faster ambiguity resolution — the practical effect is that a multi-constellation receiver fixes sooner and holds the fix in more difficult environments. The NovAtel data makes the same point for PPP: going from GPS-only to GPS+GLONASS measurably shortens convergence time and improves final accuracy, and the benefit grows at higher latitudes where a single constellation's geometry is weaker.

### 2.2 The three segments

```
   SPACE SEGMENT              CONTROL SEGMENT             USER SEGMENT
   ~30 satellites             monitoring stations         your receiver
   per constellation          master control station      (passive, receive-only)
        │                     ground uplink antennas
        │                            │
        │  broadcasts                │ uploads fresh ephemeris,
        │  signal ─────┐             │ clock corrections, health flags
        │              │             │
        └──────────────┴─────────────┘
```

The **control segment** matters more than people expect. It continuously tracks each satellite, estimates its true orbit and clock offset, and uploads a fresh **ephemeris** (a precise short-term orbit model) plus **health flags**. This is why a satellite can be _tracked_ by your receiver but _excluded_ from the position solution — the control segment marked it unhealthy, or its ephemeris is stale. If you ever see "10 satellites tracked, 8 used" in a receiver UI, this is usually the reason.

### 2.3 What a satellite transmits

Three layers, stacked on top of each other:

1. **Carrier wave** — a pure sine wave in the GHz L-band. GPS L1 is 1575.42 MHz, giving a wavelength of about **19 cm**.
2. **PRN ranging code** — a pseudo-random ±1 chip sequence modulated onto the carrier. Each satellite has a unique code, which is how one antenna separates thirty overlapping signals. The GPS L1 C/A chip is about 293 m long in space.
3. **Navigation message** — a slow (50 bps) data stream carrying the ephemeris, clock corrections, almanac and health flags.

### 2.4 Trilateration and the fourth unknown

If you know your distance to three satellites whose positions you know, you can trilaterate your position — three spheres intersect at a point. So why does a fix require **four** satellites?

Because the receiver's clock is a cheap crystal oscillator, not an atomic clock. It is offset from GNSS system time by an unknown amount, and light travels 300 m per microsecond, so even a tiny clock error corrupts every range measurement equally. The receiver therefore solves for **four unknowns**: _x, y, z,_ and _its own clock bias_. Four unknowns need four equations, hence four satellites.

This is also why the measured distance is called a **pseudorange**: it is the true range plus an unknown common offset. Not a range — a _pseudo_range.

### 2.5 Geometry matters: DOP

Two receivers with identical measurement quality can produce wildly different position errors depending on where the satellites are in the sky. If all visible satellites are clustered in one patch of sky, the intersecting spheres meet at a shallow angle and the solution smears out along one direction.

**DOP (Dilution of Precision)** quantifies this geometric amplification:

```
position error  ≈  DOP  ×  measurement error
```

- **GDOP / PDOP / HDOP / VDOP** — geometric, position, horizontal, vertical.
- PDOP below 2 is excellent; above 6 the geometry is poor.
- VDOP is always worse than HDOP, because you can only see satellites _above_ the horizon — never below. This is the fundamental reason GNSS height is roughly twice as bad as GNSS horizontal position.

DOP is also why performance collapses near buildings, walls and tree lines: you do not merely lose satellites, you lose them **non-uniformly**, which wrecks the geometry faster than it wrecks the satellite count.

---

## 3. The two measurements: pseudorange and carrier phase

Everything about precision comes down to this distinction. A receiver has exactly two ways to measure distance to a satellite, and they are mirror images of each other.

### 3.1 Pseudorange — timing the code

The receiver generates a local replica of the satellite's PRN code and slides it in time until it correlates with the incoming signal. The time shift, multiplied by the speed of light, is the pseudorange.

$$P = \rho + c(\delta t_r - \delta t^s) + I + T + \varepsilon_P$$

where $\rho$ is the true geometric range, $\delta t_r$ and $\delta t^s$ are receiver and satellite clock biases, $I$ and $T$ are ionospheric and tropospheric delays, and $\varepsilon_P$ is noise and multipath.

**Its virtue:** it is unambiguous. The code sequence is unique in time, so the measurement directly gives an absolute distance.

**Its limit:** correlation precision is roughly 0.2 % of a chip length. For GPS L1 C/A that is about **0.6 m** — and that is the _precision floor before any error sources are considered_. You cannot do centimetre positioning with code alone, no matter how good your corrections are.

### 3.2 Carrier phase — counting the wave

Instead of timing the modulation, the receiver measures the phase of the 19 cm carrier wave itself. A geodetic receiver resolves that phase to better than 1 % of a cycle — roughly **1–2 mm**.

$$\Phi = \rho + c(\delta t_r - \delta t^s) - I + T + \lambda N + \varepsilon_\Phi$$

Two things differ from the pseudorange equation, and both matter:

- **The ionospheric term flips sign.** The ionosphere delays the code but _advances_ the carrier. This sign difference is exploitable — it is the basis of several linear combinations used in ambiguity resolution.
- **A new term $\lambda N$ appears.** $N$ is an unknown **integer** number of whole wavelengths between satellite and antenna.

### 3.3 The integer ambiguity problem

The carrier phase measurement is exquisitely precise but tells you only _where you are within the current 19 cm cycle_ — not how many cycles away the satellite is. NovAtel's analogy is exactly right: carrier phase is a tape measure with beautifully fine graduations and **no numbers printed on it**.

Resolving $N$ is the entire game:

|Solution state|What happened|Typical accuracy|
|---|---|---|
|**Standalone**|Code only, no corrections|1.5–3 m|
|**Float**|Carrier phase in use, $N$ estimated as a real number|20–50 cm, drifting|
|**Fixed**|$N$ locked to its correct integer value|**1–2 cm**|

The jump from Float to Fixed is not gradual — it is a discrete event where the filter gains enough confidence to snap the ambiguities to integers. Everything downstream (heading reliability, EKF covariance, waypoint precision) changes character at that moment. The algorithm most commonly used to search the integer space is **LAMBDA** (Least-squares AMBiguity Decorrelation Adjustment).

**Cycle slips** are the enemy. If the receiver momentarily loses lock on a satellite — a passing branch, a lamp post, a sharp turn — the integer count resets and that satellite's ambiguity must be re-resolved. Frequent cycle slips are why a robot under a tree line can hold Float indefinitely and never reach Fixed.

### 3.4 How the two work together

Neither measurement is sufficient alone. The receiver uses both:

- **Pseudorange** provides the coarse, unambiguous scale — it tells the filter _which_ 19 cm interval it is in.
- **Carrier phase** provides the fine scale — _where within_ that interval.

**Dual-frequency reception accelerates this enormously.** By combining L1 and L2 (or L5) observations, the receiver forms linear combinations with useful properties: the **ionosphere-free combination** cancels the first-order ionospheric delay entirely, and the **wide-lane combination** synthesizes an effective wavelength of about 86 cm, whose ambiguity is far easier to resolve than a 19 cm one. Resolve wide-lane first, then step down to the narrow-lane. This is the single biggest reason a dual-frequency receiver fixes in seconds where a single-frequency one takes minutes or never fixes at all.

---

## 4. The error budget

Before corrections, the ranging error from each source (from the NovAtel white paper):

|Error source|Magnitude|Character|
|---|---|---|
|Satellite clock error|±2 m|Common to nearby receivers|
|Satellite orbit error|±2.5 m|Common to nearby receivers|
|Ionospheric delay|±5 m|Spatially correlated; decorrelates over ~tens of km|
|Tropospheric delay|±0.5 m|Spatially correlated; altitude-dependent|
|Receiver noise|±0.3 m|Local, uncorrelated|
|Multipath|±1 m|**Local, uncorrelated, and uncorrectable**|

The middle column is the headline, but **the right column is what actually determines the strategy.**

- Errors that are **common to two nearby receivers** cancel when you difference their measurements. That single fact is the whole of RTK.
- Errors that are **local to one antenna** — multipath and receiver noise — cancel for nobody. No correction service, no matter how good, removes multipath. It is defeated only by antenna choice, ground planes, mounting height, and site selection.

That distinction is worth internalizing, because it explains a frustrating field observation: you can have a perfect RTK-Fixed solution and still see centimetres of jitter when the robot sits next to a metal wall. The corrections are working; the multipath is local.

---

## 5. Correction methods: the OSR and SSR families

Every correction technique answers the same question — _how do I remove the error terms from the observation equation?_ — and there are exactly two philosophies.

```mermaid
graph TD
    A[GNSS Correction Methods] --> B["OSR<br/>Observation Space Representation<br/><i>'here is my total measured error'</i>"]
    A --> C["SSR<br/>State Space Representation<br/><i>'here is each error source, separately modelled'</i>"]

    B --> B1["DGNSS<br/>code only · sub-metre"]
    B --> B2["RTK<br/>single base · cm"]
    B --> B3["Network RTK<br/>VRS / MAC / FKP · cm"]

    C --> C1["SBAS<br/>~1 m · free · aviation integrity"]
    C --> C2["PPP<br/>cm–dm · global · slow convergence"]
    C --> C3["PPP-RTK<br/>cm · regional · fast convergence"]
```

### 5.1 The OSR family — "correct my observations"

A reference station at a **precisely surveyed** location computes, for each satellite, the difference between the range it _measured_ and the range it _should have_ measured given its known coordinates. That lumped residual is broadcast to nearby rovers.

The rover does not know or care how the error breaks down between clock, orbit and atmosphere. It just subtracts the total. This works because the reference station and rover, being close together, look through nearly the same slice of atmosphere at nearly the same satellites.

**DGNSS** applies this to code measurements only. Result: sub-metre. Simple, robust, insufficient for a robot.

**RTK (Real-Time Kinematic)** applies it to carrier phase. The rover forms **double differences** — differencing between two receivers _and_ between two satellites — which eliminates both receiver clock biases and both satellite clock biases, leaves the atmospheric terms nearly cancelled, and preserves the integer nature of the remaining ambiguity. That integer preservation is what makes ambiguity resolution tractable and yields centimetre positioning.

The catch is **baseline length**. Error cancellation depends on the two receivers seeing the same atmosphere. As the baseline grows, the ionosphere decorrelates and the assumption breaks. The practical limit is around **40 km** under normal ionospheric conditions; RTK can be pushed to 100 km, but accuracy and time-to-fix both degrade noticeably.

**Network RTK** removes the single-base limitation by interpolating across a network of permanent stations:

|Variant|How it works|Rover requirement|
|---|---|---|
|**VRS** (Virtual Reference Station)|The network synthesizes observations for a fictitious base a few metres from the rover|**Rover must upload its position (GGA)**|
|**MAC** (Master–Auxiliary)|Broadcasts one master station plus correction differences to auxiliaries|Rover does the interpolation|
|**FKP** (Area Correction Parameters)|Broadcasts a spatial gradient model of the errors|Rover applies the model|

VRS is the most widely deployed and has the most common failure mode: **no GGA upload means no virtual station means no corrections**, even with a perfectly healthy network connection. The TCP session looks fine; nothing useful ever arrives.

### 5.2 The SSR family — "correct the world model"

Rather than one lumped residual, SSR broadcasts each error source _separately modelled_: precise satellite orbits, precise satellite clocks, code and phase biases, and (in the advanced variants) atmospheric models. The rover applies each to its own geometry.

The architectural consequence is significant: SSR is **one-way and location-independent**. One stream serves unlimited users over a continent, with no uplink from the rover.

**SBAS** — WAAS, EGNOS, MSAS, GAGAN. Geostationary satellites broadcast SSR-style corrections plus **integrity information** (the "can I trust this fix right now" flag that makes SBAS the aviation standard). Free, continental, roughly 1 m. Note that Saudi Arabia sits outside the dedicated SBAS service footprints, and 1 m is far short of what a robot needs regardless.

**PPP (Precise Point Positioning)** — a single receiver, no local base anywhere. It feeds on precise orbit and clock products (IGS, or a commercial service such as TerraStar) and eliminates the ionosphere directly using the dual-frequency ionosphere-free combination. The troposphere is partly modelled and partly estimated as a filter state; NovAtel's implementation uses the UNB model for the dry component and estimates the residual wet delay inside an **Extended Kalman Filter** alongside position, receiver clock and the carrier-phase ambiguities.

The price is **convergence time**. With no local corrections, the filter needs a long observation arc to separate the float ambiguities from the slowly-varying atmospheric states. NovAtel's published figures: about **12 minutes to 20 cm RMS and 25 minutes to 10 cm RMS**, varying by region with ionospheric activity — around 22 minutes in Calgary, 26 in the UK. Re-convergence after a short outage is much faster; recovery from a 60-second gap is nearly instant, while a 3-minute gap costs noticeably more.

For a robot that starts, stops, turns under trees and re-acquires, a 20–40 minute convergence penalty on every cold start is usually disqualifying. This is the core reason the stack targets RTK rather than PPP.

**PPP-RTK** — the convergence of both worlds, and where the industry is heading. It is PPP augmented with **local atmospheric corrections** (ionosphere and troposphere) modelled from a regional network and broadcast in SSR form. That local atmospheric information is exactly what PPP lacks, so ambiguity resolution becomes near-instantaneous like RTK, while keeping SSR's one-way, unlimited-user scalability and dropping the GGA-upload dependency and the baseline limit.

### 5.3 Side by side

|Method|Family|Accuracy|Convergence|Coverage|What is transmitted|
|---|---|---|---|---|---|
|Standalone|—|1.5–3 m|Instant|Global|Nothing|
|SBAS|SSR|~1 m|Instant|Continental|Orbit/clock + iono grid + integrity|
|DGNSS|OSR|0.5–1 m|Instant|~100s km|Code corrections|
|**RTK**|**OSR**|**1–2 cm**|**Seconds**|**≤40 km baseline**|**Raw carrier phase observations**|
|**Network RTK**|**OSR**|**1–2 cm**|**Seconds**|**Network footprint**|**Interpolated / virtual observations**|
|PPP|SSR|cm–dm|20–40 min|Global|Precise orbit + clock|
|PPP-RTK|SSR|cm|Seconds|Regional network|SSR + local atmosphere|

### 5.4 Choosing

NovAtel frames the RTK-versus-PPP choice as a trade between **operational simplicity and global availability** on the PPP side, and **accuracy and fast initialization** on the RTK side. Their summary of when each wins:

- **RTK** when the best accuracy is required and the setup requirements can be met — the base/rover or network infrastructure exists and the link is reliable. Initialization and recovery from outages are near-instantaneous.
- **PPP** when a base station is unavailable or impractical: offshore, remote areas, aerial mapping, or operations covering large distances. A single L-band-capable receiver and a subscription, and it works anywhere on Earth.

For a ground robot operating within a national CORS network's footprint, **Network RTK over NTRIP is the correct choice** — the highlighted rows above. Instant initialization matters far more than global coverage for a vehicle that never leaves the country.

---

## 6. How corrections reach the receiver: RTCM and NTRIP

Correction _content_ and correction _transport_ are separate concerns, and conflating them causes a lot of confused debugging.

**RTCM** (Radio Technical Commission for Maritime Services) is the **message format** standard. RTCM 3.x with **MSM (Multiple Signal Messages)** carries the multi-constellation, multi-frequency carrier-phase observations that modern RTK requires. If your correction stream predates MSM, you will get GPS-only RTK regardless of what your receiver can track.

**NTRIP** (Networked Transport of RTCM via Internet Protocol) is the **transport** — an HTTP-based streaming protocol that carries RTCM over TCP/IP.

```mermaid
graph LR
    S1[Reference<br/>station 1] --> C
    S2[Reference<br/>station 2] --> C
    S3[Reference<br/>station N] --> C
    C[NTRIP Caster<br/>e.g. national CORS] -->|"RTCM 3.x MSM<br/>on a mountpoint"| R[NTRIP Client<br/>in the receiver]
    R -->|"NMEA GGA position<br/>(required for VRS)"| C
    R --> P[RTK engine →<br/>Fixed solution]
```

The pieces:

- **Caster** — the server. It hosts a **source table** listing every available stream.
- **Mountpoint** — one specific correction stream. It may be a single physical station or a network service (VRS/MAC/FKP). _Which type you are connected to changes what the rover must do._
- **Client** — runs inside the receiver (or on the host). Authenticates, subscribes to a mountpoint, and pipes the RTCM into the RTK engine.
- **GGA upstream** — for VRS mountpoints, the rover must periodically send its approximate position as an NMEA GGA sentence so the network knows where to synthesize the virtual base.

**The debugging implication.** This chain has many independent links, and a failure at any one of them produces the same visible symptom: no Fixed solution. Physical layer → IP address → **gateway and DNS** → TCP reachability of the caster → credentials → mountpoint name → GGA upload → RTCM version compatibility. A receiver with a valid DHCP address but blank DNS fields cannot resolve the caster hostname, so the TCP session never opens, so zero RTCM ever reaches the ambiguity engine — and what you observe is a Standalone-dominated log with occasional Float and no Fixed. The corrections were not wrong. **They never arrived.** Diagnose the transport before you touch anything in the RTK configuration.

---

## 7. Why two antennas

This is the most commonly misunderstood part of the stack, so it is worth building carefully.

### 7.1 A single antenna cannot tell you where you are pointing

A single-antenna receiver measures **position** — one point in space. Ask it for heading and one of two things happens:

- It gives you **course over ground (COG)** — the direction of the velocity vector, derived from consecutive positions or Doppler. This is the direction the antenna is _travelling_, not the direction the vehicle is _facing_. For a car they coincide; for a differential-drive robot they do not. A robot spinning in place has a well-defined heading and zero COG. A robot reversing has a COG 180° from its heading. A robot stationary at a waypoint has **no COG at all**.
- Or it gives you nothing.

For a robot that must know its orientation while stationary — to align before starting a path, to hold a heading during a pause, to initialize an EKF — COG is structurally the wrong quantity.

### 7.2 Why not a magnetometer?

A magnetic compass is the classic answer and a poor one on a robot:

- Motors, battery current, steel chassis and payloads produce hard- and soft-iron distortions that dwarf the Earth's field.
- Those distortions **change** as motor current changes or a payload moves, so calibration goes stale.
- Nearby structures — rebar in concrete, fences, containers, vehicles — corrupt the field unpredictably.
- Magnetic north is not true north, and declination varies with location and slowly with time.

A magnetometer degrades exactly where a robot spends its time. GNSS attitude does not care about any of this.

### 7.3 How dual-antenna heading works

Mount two antennas on the vehicle, a fixed distance apart, both feeding one receiver. The receiver compares carrier-phase measurements at the two antennas for each satellite and solves for the **baseline vector** between them — a short RTK problem, internal to the vehicle, with a rigidly known length.

```
                       ▲ North
                       │
                       │        ╱ AUX antenna
                       │      ╱
                       │    ╱  baseline vector b
                       │  ╱    (solved in ENU)
                       │╱ ) ψ  ← heading
    MAIN antenna ●─────┴───────────► East
```

Once the baseline vector $\mathbf{b} = (b_E, b_N, b_U)$ is known in a local ENU frame:

$$\psi = \operatorname{atan2}(b_E,, b_N) \qquad \theta = \arcsin!\left(\frac{b_U}{|\mathbf{b}|}\right)$$

Heading from the horizontal components, pitch from the vertical. Because the baseline geometry is rigid and known, the ambiguity resolution for this internal baseline is far easier than for a rover-to-base RTK problem.

The properties that follow:

- **True geographic heading**, not magnetic — no declination, no calibration.
- **Available while stationary.** No motion required.
- **Immune to magnetic interference.**
- With two antennas you get **heading + one of pitch or roll**, determined by how the baseline is oriented on the vehicle. A baseline along the longitudinal axis yields heading and pitch. A lateral baseline yields heading and roll. Full 3-axis attitude requires three antennas, or two antennas fused with an IMU — which is what an integrated GNSS/INS unit does.

### 7.4 Accuracy scales with baseline length

The receiver determines the _endpoints_ of the baseline to some fixed accuracy — call it $\sigma_b$, typically a few millimetres for a fixed internal baseline. The angular error that produces depends on how long the lever is:

$$\sigma_\psi \approx \arctan!\left(\frac{\sigma_b}{L}\right)$$

Worked example with $\sigma_b = 3$ mm:

|Baseline $L$|Heading uncertainty|
|---|---|
|0.5 m|~0.34°|
|1.0 m|~0.17°|
|2.0 m|~0.09°|
|3.5 m|~0.05°|

**Doubling the baseline halves the heading error.** This is the single most important mounting decision, and it is made in hardware, not in software. Maximize the separation the platform allows.

Two practical constraints pull the other way: both antennas need clear sky (do not push one into a shadowed corner to gain length), and the cables should be of comparable length and quality. Keeping the antennas at similar heights simplifies the pitch/roll interpretation.

### 7.5 Mounting orientation and the heading offset

The receiver reports the heading **of the baseline**, not of the vehicle. If the Main→Aux baseline is not aligned with the vehicle's forward axis, every reported heading is offset by a constant.

- **Main rear, Aux front, along the longitudinal axis** — the conventional layout. Offset = 0°. Outputs heading and pitch.
- **Aux to the right of Main** (lateral baseline) — offset = +90°.
- **Aux to the left of Main** — offset = −90°.

This offset is a configuration parameter. Sign conventions differ between a receiver's web UI, its ASCII command set, and a ROS driver's YAML — verify against the specific document you are following rather than assuming. A 180° heading error in the field is almost always a sign convention, not a hardware fault.

### 7.6 What RTK does and does not do for heading

A recurring source of confusion, so stated plainly. **Heading availability, heading accuracy and position accuracy are three separate things with three separate governing factors:**

|Quantity|Governed by|Does RTK-Fixed help?|
|---|---|---|
|Heading **availability**|Multi-antenna mode enabled; heading licence present; both antennas tracking|**No.** Corrections cannot substitute for a licence or a second antenna.|
|Heading **accuracy**|Baseline length, primarily|**Marginally.** The internal baseline solution does not depend on external corrections.|
|**Position** accuracy|Correction quality and ambiguity resolution|**Yes — this is what RTK is for.**|

RTK-Fixed sharpens position and speeds ambiguity resolution generally. It does not make a short baseline behave like a long one, and it does not enable an unlicensed feature. Check the receiver's permitted-capabilities page before spending time debugging attitude output.

---

## 8. Why an IMU: GNSS/INS integration

### 8.1 The complementary failure modes

GNSS and inertial sensors fail in exactly opposite ways, which is why fusing them works so well:

||GNSS|IMU|
|---|---|---|
|Error over time|**Bounded** — no drift, ever|**Unbounded** — drifts, quadratically in position|
|Update rate|1–20 Hz|100–1000 Hz|
|Needs sky view|**Yes** — fails under bridges, in tunnels, near buildings|**No** — works anywhere|
|Output during outage|Nothing|Full pose, degrading|
|Attitude when stationary|Only with multiple antennas|Roll/pitch always (gravity); yaw drifts|

An IMU integrates accelerometer and gyroscope readings to propagate pose. Because integration accumulates error, a raw IMU solution is excellent for a second, usable for a few seconds, and worthless after a minute. GNSS is the opposite: noisy epoch to epoch, but it never drifts away.

Fuse them and each covers the other's weakness. GNSS **bounds** the IMU drift; the IMU **bridges** GNSS outages and **smooths** the high-rate output between fixes.

```mermaid
graph LR
    G[GNSS observables<br/>1–20 Hz] --> F
    I[IMU<br/>accel + gyro<br/>100–1000 Hz] --> F
    W[Wheel odometry / VSM<br/>velocity constraint] --> F
    F[Fusion filter<br/>EKF] --> O[Position · Velocity<br/>Attitude · Biases<br/>at IMU rate]
    O -.->|feedback: bias &<br/>attitude corrections| I
```

### 8.2 Loose versus tight coupling

- **Loosely coupled** — the GNSS receiver computes its own position/velocity solution, and the filter fuses that _solution_ with the IMU. Simple and modular, but it needs ≥4 satellites to produce anything; with 3 satellites the GNSS contributes nothing at all.
- **Tightly coupled** — the filter ingests raw pseudorange and carrier-phase _observables_ directly. Every individual satellite constrains the solution, so even 2 or 3 satellites in an urban canyon still help. This is what an integrated GNSS/INS receiver does internally, and it is a large part of why an integrated unit outperforms a separate receiver plus separate IMU.

### 8.3 Lever arms and orientation — the boring part that breaks everything

A fused system needs to know the **rigid-body geometry** of the vehicle: the sensors are not co-located, and rotation about the vehicle centre moves them differently.

- **Antenna lever arm** — vector from the IMU reference point to the antenna phase centre. For an integrated smart antenna this is fixed at the factory and calibrated internally; for a separate antenna and IMU it must be measured.
- **POI / output lever arm** — vector from the IMU reference point to the **point of interest** you actually want the solution reported at, usually the robot's base reference frame origin. Take this from CAD, not from a tape measure.
- **IMU orientation** — how the IMU axes are rotated relative to the vehicle axes. Almost always a set of 90°/180° rotations, and almost always the source of the first sign error you will chase.

An error of a few centimetres in a lever arm produces a few centimetres of position error in a static test — easy to miss — but during rotation it produces a _velocity_ error, which the filter partially absorbs into its bias states and which then corrupts the whole solution. Get this right on paper before trusting field data.

### 8.4 Constraining drift

During a GNSS outage the INS drifts. Several constraints slow that down:

- **Wheel odometry / velocity input.** Feeding measured vehicle velocity into the filter is the strongest practical drift constraint for a ground robot — it directly observes the quantity the IMU has to integrate. Septentrio receivers accept this as **VSM (Velocity Sensor Measurement)** input.
- **NHC (Non-Holonomic Constraints).** For a vehicle that cannot slip sideways or fly, lateral and vertical body-frame velocities are approximately zero — two free measurements every epoch. Note that this assumption holds for car-like steering and does **not** hold cleanly for a differential-drive skid-steer platform, which slips laterally by design; receiver support for skid-steer NHC varies, so check the firmware capability table before relying on it.
- **ZUPT (Zero-Velocity Update).** When the vehicle is detected as stationary, all three velocity components are known to be zero, which is an excellent opportunity to re-estimate gyro biases.

---

## 9. Coordinate frames, datums and conventions

Precision is meaningless if the numbers are expressed in a frame you have misidentified.

### 9.1 The frames

|Frame|Definition|Used for|
|---|---|---|
|**ECEF** (X, Y, Z)|Cartesian, origin at Earth's centre, rotating with the Earth|Internal GNSS computation|
|**Geodetic** (lat, lon, height)|Angular, relative to a reference ellipsoid|Reporting, mapping, NMEA/SBF output|
|**ENU / NED**|Local tangent plane at a chosen origin|Navigation, robotics|
|**Body frame**|Fixed to the vehicle|IMU, control|

A robot navigation stack works in a local Cartesian frame. Converting global coordinates to a local tangent plane requires choosing a **datum origin** and holding it fixed — if the origin moves, everything downstream shifts.

### 9.2 Ellipsoidal versus orthometric height

GNSS natively reports **ellipsoidal height** — height above the mathematical reference ellipsoid. Maps, altimeters and "sea level" use **orthometric height** — height above the geoid, the equipotential surface. The two differ by the **geoid undulation**, which reaches ±100 m globally.

$$H_{\text{orthometric}} = h_{\text{ellipsoidal}} - N_{\text{geoid}}$$

If your altitude is off by tens of metres and everything else looks perfect, this is why.

### 9.3 Datums move

RTK gives a position relative to the base station's coordinates, which are typically fixed to a **local/regional datum**. PPP gives a position in a **global frame** (ITRF/IGS), which rotates with the Earth but is independent of geophysical motion. Because tectonic plates move several centimetres per year, and because solid-earth tides displace the ground by decimetres twice daily, a global-frame position and a local-datum position for the same physical point differ — and the difference grows over years.

At centimetre precision, the datum is not bookkeeping. It is part of the measurement. Know which one your correction service publishes in, and do not mix RTK-derived and PPP-derived coordinates without transforming between frames.

### 9.4 ROS conventions

In a ROS-based stack the relevant standards are:

- **REP-103** — units and axis conventions: metres, radians, **x forward, y left, z up**, and yaw counter-clockwise from the x axis. Note that this differs from the aviation/navigation convention (NED, heading clockwise from north). Converting a GNSS heading into a ROS yaw requires both an axis convention change and a sign/offset change; doing only one of the two is a classic bug.
- **REP-105** — the frame hierarchy: `map → odom → base_link`. `odom` is continuous but drifts; `map` is globally consistent but can jump when a new global fix arrives. Global GNSS position belongs on the `map` side; smooth local motion belongs on the `odom` side.

A rule worth stating explicitly: **exactly one node should publish any given transform.** If both the GNSS driver and the state estimator publish the same TF, the tree is ambiguous and consumers get whichever arrived last.

---

## 10. Reading solution quality

What to look at, and what "good" looks like.

**Fix mode** — the headline. Standalone → DGNSS → Float → Fixed. The metric that matters for a robot is not just "did it reach Fixed" but **what percentage of epochs were Fixed**, and **how long the time-to-first-fix was**. A log that is 80 % Standalone tells a completely different story from one that is 95 % Fixed with brief Float excursions.

**Position standard deviation (σX, σY, σZ)** — the filter's own uncertainty estimate. In Fixed mode expect centimetres; in Float, decimetres. Watch for σ that _looks_ good while the fix mode is Float — the filter is confident about a solution that has not resolved its integers.

**DOP** — geometric health. If DOP is bad, no amount of correction quality helps.

**C/N₀ (carrier-to-noise density)** — signal strength per satellite, in dB-Hz. Above ~45 dB-Hz is a strong open-sky signal; below ~35 dB-Hz the satellite is marginal and prone to cycle slips. A skyplot coloured by C/N₀ immediately reveals obstructions and multipath sources.

**Tracked versus used satellite counts** — a gap indicates satellites excluded by health flags, elevation mask, or quality screening.

**Correction age / differential age** — seconds since the last usable correction message. Should stay in the low single digits. A climbing correction age means the NTRIP link is stalling, and the solution will silently degrade from Fixed to Float as the corrections go stale.

A useful diagnostic habit: **before blaming the corrections, confirm the GNSS environment is healthy.** Good C/N₀ across four constellations, sensible DOP, no receiver errors, but 0 % Fixed → the problem is the correction link, not the sky.

---

## 11. Common failure modes

|Symptom|Likely cause|Where to look|
|---|---|---|
|Never reaches Fixed; mostly Standalone|Corrections never arriving|DNS/gateway on the receiver, caster reachability, credentials, mountpoint name|
|Reaches Float, never Fixed|Corrections arriving but ambiguities not resolving|Baseline too long, cycle slips from obstruction, single-frequency operation, multipath|
|Was Fixed, degraded to Float|Correction stream stalled or sky view lost|Correction age, C/N₀ trend|
|Connected to caster, still no corrections|VRS mountpoint without GGA upload|Enable NMEA GGA output to the caster|
|Heading shows N/A|Multi-antenna mode not enabled, or licence absent|Receiver capability/licence page first, then attitude mode|
|Heading off by exactly 90° or 180°|Antenna mounting offset not configured, or sign convention wrong|Heading offset parameter; verify against the specific document's convention|
|Heading noisy|Baseline too short, or one antenna obstructed|Baseline length; per-antenna C/N₀|
|Position good, altitude off by tens of metres|Ellipsoidal versus orthometric height|Geoid model applied downstream|
|Position jumps when the robot rotates|Lever arm wrong|POI lever arm from CAD; IMU orientation|
|Solution drifts under a bridge and does not recover cleanly|Weak INS constraints|Wheel odometry / VSM input; re-convergence behaviour|

---

## 12. Glossary

**Almanac** — coarse, long-validity orbital data for the whole constellation; used to plan acquisition. **Ambiguity (integer)** — the unknown whole number of carrier cycles between satellite and antenna. **Baseline** — the vector between two antennas; internal (dual-antenna attitude) or external (rover to base). **C/N₀** — carrier-to-noise density ratio in dB-Hz; per-satellite signal quality. **CORS** — Continuously Operating Reference Station; a permanent GNSS base station, usually part of a national network. **Cycle slip** — a loss of carrier tracking that resets the integer count and forces re-resolution. **DOP** — Dilution of Precision; geometric amplification of ranging error into position error. **Double difference** — differencing between two receivers and two satellites; cancels both clock biases and preserves the integer ambiguity. **Ephemeris** — precise short-validity orbit and clock model for one satellite, broadcast in the navigation message. **Fixed / Float** — ambiguities resolved to integers / estimated as real numbers. **GGA** — the NMEA sentence carrying position; uploaded to the caster by VRS clients. **Ionosphere-free combination** — a dual-frequency linear combination that cancels first-order ionospheric delay. **LAMBDA** — the standard algorithm for searching the integer ambiguity space. **Lever arm** — the rigid vector between two points on the vehicle (IMU to antenna, IMU to reference point). **MSM** — Multiple Signal Messages; the modern multi-constellation RTCM 3.x message set. **Mountpoint** — a single correction stream offered by an NTRIP caster. **Multipath** — reflected signals reaching the antenna; local, uncorrelated, and not removable by corrections. **NHC** — Non-Holonomic Constraints; the assumption that a vehicle does not move sideways or vertically in its body frame. **NTRIP** — the HTTP-based protocol for streaming RTCM corrections over the internet. **OSR / SSR** — Observation Space / State Space Representation; the two correction philosophies. **PPP** — Precise Point Positioning; global corrections, single receiver, slow convergence. **PRN** — Pseudo-Random Noise code; the per-satellite ranging sequence. **Pseudorange** — code-derived range, offset by the receiver clock bias. **RTCM** — the correction message format standard. **RTK** — Real-Time Kinematic; carrier-phase differential positioning against a nearby base. **VRS** — Virtual Reference Station; network RTK synthesizing a base near the rover, requiring GGA upload. **VSM** — Velocity Sensor Measurement; external velocity input (e.g. wheel odometry) to the INS filter. **Wide-lane** — a dual-frequency combination with ~86 cm effective wavelength; an easier ambiguity to resolve first. **ZUPT** — Zero-velocity Update; a stationary-detection constraint used to re-estimate sensor biases.

---

## 13. References

**Primary sources for this document**

- NovAtel, _Precise Positioning with NovAtel CORRECT Including Performance Analysis_, white paper, April 2015. — Error budget table, RTK/PPP error-mitigation comparison, PPP convergence and re-convergence performance data, code-versus-carrier precision. `https://hexagondownloads.blob.core.windows.net/public/Novatel/assets/Documents/Papers/NovAtel-CORRECT-PPP/NovAtel-CORRECT-PPP.pdf`
- Septentrio Support — _GNSS/INS Solutions_ topic. Receiver-side attitude, INS integration and configuration guidance. `https://customersupport.septentrio.com/s/topic/0TO4y000000U6NcGAK/gnssins-solutions`


*

