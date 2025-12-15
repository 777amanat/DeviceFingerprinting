# Cursor & Device Fingerprinting Dashboard

An experimental, browser-based dashboard for **real-time cursor behavior analysis**, **system signal collection**, and **probabilistic device identification** using modern Web APIs.

Web Version :
https://id-preview--892d6854-12e6-4d3a-bc49-a2574a21e65f.lovable.app

This project demonstrates how web applications can **allocate a stable device identifier** and analyze user behavior **without invasive permissions**, making it suitable for:

- Fraud & abuse protection
- Bot detection research
- Behavioral biometrics
- Security experimentation
- Advanced frontend analytics

---

## 🚀 Core Functionality

### 1. Cursor Behavior Tracking
- Real-time mouse movement capture
- Velocity and speed estimation (px/sec)
- Cursor trail & heat-style visualization
- Event-based interaction logging
- Exportable logs (JSON)

These signals are commonly used in **behavioral biometrics** to differentiate:
- Humans vs bots
- Natural vs scripted movement
- Consistent vs anomalous behavior

---

### 2. System & Browser Signal Collection
The dashboard extracts **privacy-respecting signals** available to standard web pages:

- Browser & rendering engine
- Operating system & platform
- Screen resolution & pixel ratio
- Logical CPU cores
- Network connection type
- Battery status (when supported)
- Timezone & language

No permissions, cookies, or external APIs are used.

---

## 🆔 Device ID Allocation (AI / ML-Inspired)

### ⚠️ Important Clarification
This project does **not** claim to generate a hardware ID.  
Instead, it creates a **probabilistic device fingerprint**, similar to techniques used in fraud prevention systems.

---

### 🔬 Fingerprint Signal Sources

The Device ID is derived from a **high-entropy feature vector**, including:

#### 🖼️ Canvas Fingerprinting
- Text rendering
- Font rasterization
- GPU-dependent drawing differences

#### 🎮 WebGL Fingerprinting
- GPU vendor & renderer
- WebGL version & shading language
- Driver-level variations

#### 🔊 Audio Fingerprinting
- Offline AudioContext processing
- Oscillator + compressor behavior
- Floating-point signal differences

#### 🧠 Environment Signals
- User agent / UA hints
- Language & timezone
- Screen properties
- CPU core count

---

### 🧮 Feature Fusion & Hashing

All collected signals are:

1. **Normalized**
2. **Concatenated into a feature string**
3. **Hashed using SHA-256**
4. **Stored locally in `localStorage`**

```text
Final Device ID = SHA256(
  canvas_fp +
  webgl_fp +
  audio_fp +
  system_signals
)
