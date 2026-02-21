# INDUSTRY‑GRADE RF DRONE DETECTION SYSTEM
## Detailed Technical Specification & Parameter Report (FPGA Target)

---

# 1. SYSTEM OVERVIEW

This document defines the complete industry‑grade RF detection architecture targeting FPGA inference. The system is designed for:

• Ultra‑low latency (< 3 ms inference)
• High detection accuracy (>97–99%)
• Swarm-capable multi‑target tracking
• Deterministic timing
• INT8 fixed‑point deployment
• Fully streamable hardware architecture

System pipeline:

RF IQ → Spectral Conditioning → Spectrogram Stack → FPGA Multiscale CNN → Tracking & Lock Engine → Structured Outputs

---

# 2. RF FRONT-END & PREPROCESSING (INDUSTRY GRADE)

## 2.1 Input
• Wideband IQ input
• Sampling: configurable (e.g., 20–80 MSPS)
• Fixed-point representation (Q1.15 or Q2.14)

## 2.2 Adaptive DC Cancellation
Equation:
μ[n] = α μ[n−1] + (1−α)x[n]
y[n] = x[n] − μ[n]

Parameters:
• α = 0.995
• Latency: 1 clock
• Resource: 2 adders + 1 register

## 2.3 Automatic Gain Control (AGC)
• Target RMS normalization
• Fast attack / slow decay mode
• Fixed-point scaling

## 2.4 Windowed FFT
• Size: 128 or 256
• Overlap: 50%
• Window: Hanning
• Pipelined FFT IP core

## 2.5 Magnitude Calculation
|X(f)| = sqrt(I² + Q²)
Implemented via magnitude approximation to reduce DSP usage.

## 2.6 Recursive Noise Floor Estimator
N_t(f) = α N_{t−1}(f) + (1−α)X_t(f)

Parameters:
• α = 0.95–0.99
• Per-bin adaptive

## 2.7 Spectral Whitening
X'(f) = X(f) / N(f)
Implemented as scaled multiplication using reciprocal LUT.

## 2.8 Spectral Difference Filter
D(f) = X(f) − (X(f−1) + X(f+1)) >> 1

Purpose:
• Enhance peaks
• Suppress broadband interference

## 2.9 Local Contrast Normalization
Local 3-bin max scaling

## 2.10 Log Scaling
S(f) = log2(1 + X(f))
LUT-based approximation

Output:
Spectrogram frame (INT8)

---

# 3. CNN INPUT FORMAT

Input Size:
• 128 × 128 × 3 (Log Spectrogram + Persistence + Percentile)
• Data Type: INT8

Memory per frame:
~49 KB

---

# 4. FPGA-OPTIMIZED MULTISCALE CNN

## 4.1 Design Principles
• Depthwise separable convolutions
• Dilated convolution (no large 5×5)
• Residual bottlenecks
• Lightweight SE attention
• Temporal sliding convolution
• INT8 quantized
• Winograd optimized 3×3

---

# 5. LAYER-BY-LAYER ARCHITECTURE

## Stage 1 – Initial Extraction
Depthwise 3×3 (32 ch)
Pointwise 1×1 (32 ch)
ReLU6

Parameters:
~1.5K weights

---

## Stage 2 – Multiscale Block
Branch A:
3×3 Depthwise

Branch B:
3×3 Depthwise (dilation=2)

Concatenate → 64 channels

Parameters:
~3K weights

---

## Stage 3 – SE Attention Block
Global Average Pool
1×1 Conv (64→16)
1×1 Conv (16→64)
Sigmoid (LUT)
Channel scaling

Parameters:
~2K weights

---

## Stage 4 – Residual Bottleneck Block
1×1 (64→32)
3×3 Depthwise
1×1 (32→64)
Residual Add

Parameters:
~4K weights

---

## Stage 5 – Temporal Stabilization
1D Conv (kernel=3)
Across 3 frame buffer

Parameters:
<1K weights

---

## Stage 6 – Global Average Pooling
No parameters

---

## Stage 7 – Multi-Head Output

Heads:
1. Detection (1 neuron)
2. Drone Type (N classes)
3. Signal Quality
4. Lock Stability
5. Confidence Calibration

Dense layers kept shallow.

Total parameters:
~150K–300K (configurable)

---

# 6. FPGA OPTIMIZATION STRATEGY

## 6.1 Quantization
• INT8 weights
• INT8 activations
• INT16 accumulators
• Per-layer scaling

## 6.2 Structured Pruning
• Channel pruning up to 30%
• Maintain regular topology

## 6.3 Winograd Convolution
• Applied to 3×3 layers
• Reduces MAC count by ~2×

## 6.4 LUT-Based Activations
• ReLU6
• Sigmoid (piecewise LUT)
• Log scaling via LUT

---

# 7. TRACKING & LOCK ENGINE

## 7.1 Lock State Machine
States:
IDLE → CANDIDATE → LOCKED → MAINTAIN → REACQUIRE

## 7.2 Lock Score Formula
LockScore = w1*Detection + w2*Stability + w3*SNR + w4*Persistence

## 7.3 Temporal Confidence Decay
P_t = βP_{t−1} + (1−β)Detection_t

---

# 8. PERFORMANCE TARGETS

Inference Latency:
1–3 ms (128×128 input)

Throughput:
>300 FPS equivalent

DSP Utilization:
Optimized via depthwise + Winograd

BRAM Usage:
< 2 MB total (weights + buffers)

Accuracy Target:
>97–99% detection

---

# 9. INDUSTRY-GRADE CHARACTERISTICS

✔ Deterministic latency
✔ Fixed-point deployment
✔ Multi-head outputs
✔ Swarm-capable tracking
✔ Adaptive spectral conditioning
✔ Structured pruning
✔ Hardware-friendly operations
✔ Quantization-aware trained

---

# 10. CONCLUSION

This architecture combines:
• Adaptive spectral whitening
• Contrast enhancement
• Efficient multiscale CNN
• Structured pruning
• Winograd acceleration
• Temporal stabilization
• Multi-head decision outputs

It represents an industry-grade FPGA-deployable RF drone detection and tracking system.

---

END OF SPECIFICATION

