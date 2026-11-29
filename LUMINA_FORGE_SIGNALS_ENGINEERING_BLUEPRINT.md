# Lumina Forge — Signals Engine Engineering Review & Architecture Blueprint

**Status:** Phase 0 — architecture and scope definition  
**Date:** 30 November 2026  
**Legacy codebase inspected:** MosimiDouglas/Aether-Mesh-  
**Working branch:** lumina-forge/signals-architecture-2026-11  
**Implementation status:** No application code changed in this review

---

## 1. Executive decision

Lumina Forge should not grow by adding more controls to the existing monolithic HTML page. Its first serious engineering milestone should be a **correct, deterministic signal engine with a thin visual shell**.

The Aether-Mesh prototype already demonstrates the right instinct: make signals visible, let parameters change, and connect signal processing to computation. The next step is to make the model underneath the visualization trustworthy.

The most important correction is to separate three clocks and domains that the current prototype blends:

1. **Physical/continuous time** — the model of an analogue signal or circuit, represented by \(t\) and continuous-time equations.
2. **Discrete simulation time** — the sample index \(n\), sample period \(T_s=1/f_s\), and digital recurrence.
3. **Display time** — browser rendering frames, which determine when pixels are refreshed, not when the simulated system produces samples.

A simulation must produce the same samples when the browser renders at 30, 60, 90, or 120 frames per second. The screen is an observer of the model, not the clock that defines the model.

**Decision:** scope Phase 1 around a single validated path:

**Signal source → optional analogue anti-alias stage → sampler → quantizer → discrete-time processor → oscilloscope and spectrum view.**

Do not introduce cryptography, distributed consensus, machine-learning inference, or a general circuit solver into this first vertical slice. Keep those as separate modules with honest boundaries.

---

## 2. What the current prototype already contains

The current main page, index.html, includes:

- Sine, square, and ECG-like synthetic sources.
- Frequency, sample-rate, noise, and moving-average window controls.
- A nominal Nyquist indicator.
- A moving-average FIR calculation.
- A canvas plot of raw and filtered sample buffers.
- A toy ARX bit-mixing routine that labels its output as encrypted telemetry.
- A toy digest and simulated peer-state propagation.
- A measured JavaScript update duration and a fabricated RAM indicator.

The second HTML page is a separate control-deck version of substantially the same idea. It repeats signal generation, moving-average processing, bit mixing, and peer-state simulation. The two pages should not become two competing implementations of the same signal engine.

The code is useful as a proof of interaction and visual direction. It is not yet a reference implementation of a sampling system, analogue circuit, cryptographic primitive, or distributed network.

---

## 3. Engineering audit — issues that must be corrected before expansion

### 3.1 The sample-rate control does not control the sample-production clock

The main page computes time as:

\[
t_n=\frac{n}{f_s}
\]

That is the correct relationship between sample index and sample rate. However, the simulation advances one sample per browser animation-frame callback. The animation loop is therefore the producer of samples.

This makes the displayed sample rate a parameter inside the waveform equation, rather than the actual rate at which the engine emits samples. A 100 Hz setting does not guarantee 100 generated samples per second. The effective production rate is coupled to browser scheduling and display refresh.

**Consequence:** timing, visual frequency, and any performance measurements can vary with device load and screen refresh rate.

**Correction:** make the simulation engine advance by an explicit sample count or simulation-time interval. Use requestAnimationFrame only to draw the most recent completed buffer. A fixed-block processor can generate, for example, 128 or 256 samples per engine step, while the renderer reads a snapshot.

### 3.2 The Nyquist indicator checks only the selected base frequency

For a single sinusoid, the Nyquist frequency is:

\[
f_N=\frac{f_s}{2}
\]

The current indicator compares the selected base frequency to a threshold derived from this value. That is a useful introductory warning, but it does not inspect the actual spectrum of the selected waveform.

A square wave is not a single-frequency signal. Its ideal form contains a fundamental and odd harmonics. An ECG-like pulse also contains substantial higher-frequency content. A base frequency can sit below Nyquist while some harmonics exceed it.

**Consequence:** the interface can say SAFE while the generated waveform is already spectrally under-sampled.

**Correction:** distinguish a **tone-frequency check** from a **waveform-bandwidth check**. For a periodic waveform, report the harmonic content retained by a stated bandwidth. For arbitrary input, estimate or expose the spectrum and show which components exceed \(f_s/2\). An analogue anti-alias filter must be modelled before the sampler when demonstrating a physical ADC front end.

The Nyquist criterion is a condition on the band-limited input, not a magic property created by setting a slider.

### 3.3 A discrete moving-average filter is not an analogue RC circuit

The moving-average stage is a discrete-time FIR filter:

\[
y[n]=\frac{1}{N}\sum_{k=0}^{N-1}x[n-k]
\]

Its transfer function is:

\[
H(z)=\frac{1}{N}\sum_{k=0}^{N-1}z^{-k}
=\frac{1}{N}\frac{1-z^{-N}}{1-z^{-1}}
\]

It is a finite impulse response system with linear phase and a group delay of \((N-1)/2\) samples. Its frequency response has regularly spaced nulls; its response is not the same as a first-order RC low-pass filter.

A first-order analogue RC low-pass has:

\[
H(s)=\frac{1}{1+sRC}, \qquad
f_c=\frac{1}{2\pi RC}, \qquad
\tau=RC
\]

These are different models in different domains. A discrete filter may approximate the behaviour of an analogue filter under a chosen discretisation, but the approximation method and sample rate must be stated.

**Correction:** show the FIR moving average as a digital filter. Add an independent RC circuit model later, then compare the analogue response with a discretised implementation (for example, backward Euler or the bilinear/Tustin transform). Never label one as the other.

### 3.4 The “ECG” source is a teaching waveform, not a physiological model

The current piecewise pulse generator is a synthetic periodic shape. It is not a validated electrocardiogram model and should not be presented as diagnostic or clinically representative data.

**Correction:** rename it **ECG-like synthetic pulse**. Later, allow imported public sample traces with provenance and licensing metadata. The engine should not imply medical validity.

### 3.5 The noise model must match its label

The current generator adds uniform random noise. One page labels the noise as uniform; the older control-deck page calls its deviation Gaussian.

Uniform and Gaussian noise have different probability distributions and statistical properties.

**Correction:** expose distinct noise generators with explicit definitions, deterministic seeds, and displayed parameters. A seeded pseudo-random generator is essential so a learner can reproduce the same experiment and compare two filters against identical input noise.

### 3.6 The cryptography panel is a bit-manipulation demonstration, not encryption

The current routine uses a fixed 16-bit key, a counter, four rounds of add/rotate/XOR operations, and no corresponding authenticated decryption or security analysis. It is not a recognised secure cipher. The separate simpleHashHex routine is also not a cryptographic hash.

**Consequence:** the user interface risks teaching that a custom short ARX loop or a short hexadecimal digest provides security.

**Correction:** label the current panel **toy bit-mixing demonstration — not cryptographically secure**. If this becomes a cryptography module, use established algorithms and test vectors for actual cryptographic exercises. Keep bitwise logic demonstrations separate from security claims.

### 3.7 The peer-consensus display is not a distributed system

The current page calculates one value locally, then updates four visual peer labels with timers. No messages traverse a network, no node has independent state, and no consensus protocol is executed.

**Correction:** call this a **simulated propagation animation**. A later distributed-systems module must model independent node state, message delay/loss, partitions, conflicting proposals, and a named consensus algorithm before using the word consensus.

### 3.8 Some displayed metrics are synthetic

The JavaScript update duration is a real measurement of one update callback, but it is not a complete CPU-performance benchmark. The RAM value is generated from a sine function and is not a measurement of browser or process memory.

**Correction:** keep measured metrics and illustrative values visually distinct. Remove the synthetic RAM value or mark it as an explicitly hypothetical workload indicator. Report the measurement method, sample count, and aggregation statistic for performance results.

### 3.9 The implementation is tightly coupled to the page

Signal generation, filter state, cryptographic mixing, peer animation, DOM updates, and canvas drawing coexist in one inline script with shared mutable variables. This is fast to prototype but makes independent testing and module reuse difficult.

**Correction:** separate the mathematical engine from the user interface. The same engine must run in tests without a browser DOM.

---

## 4. Proposed system architecture

The design should be modular without becoming an enterprise framework prematurely.

### Layer A — Domain and units

Every signal and parameter carries explicit meaning:

- Time: seconds.
- Frequency: hertz.
- Amplitude: volts or a declared normalised unit.
- Sample rate: samples per second.
- Sample period: seconds per sample.
- Quantisation: bits, code range, and full-scale range.
- Filter coefficients: dimensionless unless the model states otherwise.

A graph connection should not silently connect incompatible quantities. A normalised amplitude must not be displayed as volts without a conversion or an explicit scale.

Represent time-domain identity explicitly: continuous-time signal \(x(t)\) and discrete-time sequence \(x[n]\) are not interchangeable data types.

### Layer B — Typed signal graph

Represent the experiment as a graph of source, transform, and sink nodes.

**Initial node families**

| Family | Phase 1 node |
|---|---|
| Sources | Sine, square, triangle, pulse, seeded noise |
| Analogue front end | First-order RC low-pass (optional initial demonstration) |
| Sampling | Ideal sampler / sample-and-hold |
| Conversion | Uniform quantiser with configurable bit depth |
| Digital processing | Moving-average FIR |
| Sinks | Time-domain oscilloscope, spectrum view, numeric probe |

Each node declares its input/output domain, units, parameters, state requirements, and supported execution modes.

A graph should be validated before execution. Invalid domain connections, missing parameters, unsupported loops, or incompatible channel counts should produce an actionable error—not a plausible-looking plot.

### Layer C — Deterministic engine

The engine owns the independent simulation clock.

For discrete-time processing, the fundamental state is the integer sample index \(n\), with \(t_n=nT_s\). The processor advances by a known block size and preserves filter state between blocks.

Use preallocated typed buffers. For the first implementation, Float64Array is a sensible default for transparent numerical experiments; Float32Array may be used where a clear performance or browser-audio boundary justifies it.

The renderer must never mutate engine state. A graph can be paused, stepped by one sample, advanced by one block, reset, or run at a selected simulation speed without changing its mathematical sample rate.

For reproducibility, the same graph configuration, seed, and initial state must yield the same output sequence.

### Layer D — Browser adapter and visualisation

Keep the visual layer responsible for:

- Parameter controls and validation feedback.
- A time-domain plot with labelled axes and units.
- A magnitude spectrum with frequency axis and clear window/normalisation settings.
- Cursor/probe readouts for a selected sample.
- Pause, single-step, reset, and block-advance controls.
- Export/import of experiment configurations and sampled data.

Use requestAnimationFrame to refresh plots. It must not determine the number or timing of mathematical samples.

Web Audio API may later provide sound input/output or real-time audio routing. It should be an adapter at the boundary, not the mathematical source of truth for the general-purpose signal simulator.

### Layer E — Verification and experiment records

Each experiment should be serialisable:

- Graph topology and node versions.
- Parameter values and units.
- Sample rate and block size.
- Random seed.
- Initial state.
- Output data and metadata.
- Numerical warnings and validation results.

A saved experiment must be reproducible on another device. Version the file format so later changes do not silently reinterpret old experiments.

---

## 5. Mathematical behaviour the first engine must get right

### Sampling and aliasing

For a sinusoid sampled at \(f_s\), the sampled sequence is:

\[
x[n]=A\sin\left(2\pi\frac{f}{f_s}n+\phi\right)
\]

Frequencies that differ by integer multiples of \(f_s\) generate indistinguishable sample sequences up to phase/sign conventions. A 55 Hz sinusoid sampled at 100 samples/s appears as a 45 Hz component in the sampled sequence (with phase inversion for the simple zero-phase sine example).

The interface should let the learner vary the input frequency and sample rate, then inspect the actual sampled sequence and its spectrum. Merely changing a warning label is insufficient.

### Quantisation

For an ideal uniform \(B\)-bit converter, the number of codes is \(2^B\). The mapping must state the input full-scale range, code convention, saturation behaviour, and quantisation step.

The familiar ideal full-scale-sinusoid estimate:

\[
\mathrm{SNR}_{q}\approx 6.02B+1.76\ \mathrm{dB}
\]

is only valid under its assumptions; do not present it as a universal SNR guarantee. Clipping, input amplitude, non-idealities, and signal statistics matter.

### Moving-average FIR

For an \(N\)-tap moving average:

- DC gain is 1.
- The impulse response contains \(N\) equal coefficients of \(1/N\).
- Linear-phase group delay is \((N-1)/2\) samples.
- Frequency response must be plotted against frequency, not inferred only from a smoother time waveform.

The implementation should be checked against a simple reference convolution. A running-sum or ring-buffer implementation can be considered after correctness is established.

### Analogue RC comparison

The RC model should expose \(R\), \(C\), \(\tau=RC\), and \(f_c=1/(2\pi RC)\). Its response to a step input is a useful first physical validation:

\[
v_C(t)=V_{\mathrm{final}}\left(1-e^{-t/RC}\right)
\]

The simulator must state whether it uses an exact first-order step update or a numerical integration scheme. It must not quietly present a discrete moving average as the physical capacitor voltage.

---

## 6. Phase plan — bounded and testable

### Phase 0 — this review

- Audit the existing prototype.
- Freeze the mathematical scope.
- Define signal domains, units, and execution semantics.
- Specify correctness tests before expanding the interface.

### Phase 1 — first trusted vertical slice

Build only:

1. Sine source with amplitude, frequency, phase, and DC offset.
2. Explicit sample rate and sample index.
3. Optional seeded noise.
4. Ideal sampler and configurable quantiser.
5. Moving-average FIR with known transfer response.
6. Time plot, spectrum plot, and numeric sample probe.
7. Pause, step, reset, and deterministic replay.

### Phase 2 — physical-to-digital bridge

Add an analogue RC low-pass ahead of the sampler. Let the learner compare the continuous response, sampled response, and digital filter response. Show the anti-alias filter's role and its non-ideal transition band.

### Phase 3 — broader Signals and Systems

Only after the first slice passes tests, add:

- Impulse, step, ramp, exponential, and periodic signal families.
- Convolution and correlation.
- DFT/FFT with explicit windowing and amplitude scaling.
- FIR design and IIR biquads with pole/zero plots.
- AM/FM modulation and demodulation.
- Noise statistics and SNR measurements.
- LTI system response and stability experiments.

### Deferred

- General analogue circuit solving.
- Audio input/output and live streaming.
- GPU acceleration and WebAssembly optimisation.
- Machine-learning model integration.
- Cryptography and distributed consensus.

These are not rejected; they are kept outside the first correctness boundary.

---

## 7. Acceptance tests — the gate before adding features

| Test | Expected result |
|---|---|
| Deterministic replay | Same graph, seed, and initial state produce identical samples |
| Display independence | 30/60/120 Hz rendering produces the same sample sequence |
| Sample-clock test | A configured \(f_s\) determines simulation time regardless of UI frame rate |
| Nyquist/alias test | A 55 Hz sine at 100 samples/s is visibly represented by its 45 Hz alias |
| Harmonic warning | A square-wave source reports harmonics that exceed Nyquist |
| Quantiser endpoints | Minimum and maximum input map to the documented end codes; clipping is explicit |
| FIR impulse test | Output equals the expected \(N\)-tap impulse response |
| FIR DC test | A constant input converges to the same constant value |
| FIR delay test | Measured delay agrees with \((N-1)/2\) samples |
| RC step test | Response agrees with the analytic exponential within a declared numerical tolerance |
| State reset test | Reset returns all source/filter state to the documented initial condition |
| Domain validation | Analogue and discrete-time ports cannot be connected silently |

Performance tests come after correctness tests. Record browser, device, sample count, block size, warm-up, and median/tail timings. Never invent RAM or CPU measurements.

---

## 8. Research and platform references

### Fluxion — differentiable DSP runtime from training GPU to real-time edge

Matteo Spanio and Antonio Rodà, arXiv:2610.24622, posted 17 October 2026.

The paper is useful as a current architectural reference because it separates a typed graph representation from execution backends and distinguishes flexible training execution from a preallocated real-time engine. It also emphasises coefficient stability checks and a freeze/export boundary.

**What to borrow conceptually:** a shared graph representation, independent execution backends, explicit state, preallocation on real-time paths, and validation of deployed filter coefficients.

**What not to assume:** Fluxion is an audio DSP runtime, not a complete educational Signals and Systems simulator. The paper states that feedback is not yet lowered by its engines, and its reported evaluation is specific to its workloads and test hardware. It is a design reference, not a drop-in dependency.

Paper: https://arxiv.org/abs/2610.24622  
Project: https://github.com/matteospanio/fluxion

### W3C Web Audio API 1.1

The W3C Web Audio API 1.1 Working Draft dated 22 September 2026 defines browser-side audio routing around connected audio nodes. It is relevant if Lumina Forge later needs playback, live audio sources, or a real-time audio graph.

**Architectural implication:** keep browser audio I/O at the adapter boundary. A numerical teaching engine should remain testable without microphone access, speakers, or a real-time audio callback.

Specification: https://www.w3.org/TR/2026/WD-webaudio-1.1-20260922/

---

## 9. Final engineering position

The differentiator for Lumina Forge should not be the number of modules or the sophistication of its visual effects. It should be the ability to let an engineer change a physical or mathematical parameter, observe the consequence, inspect the internal state, and trust that the result follows the declared model.

The existing prototype has the visual seed of that idea. The next step is a small, correct engine—not a larger collection of loosely coupled simulations.

**Phase 1 is approved for specification, not yet implementation.** The first implementation gate is deterministic sampling independent of browser frame rate, followed by verified quantisation and FIR behaviour. When those pass, the analogue RC-to-ADC bridge becomes a meaningful engineering experiment rather than an animation.
