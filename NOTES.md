# 🚘 Automated Number Plate Recognition (ANPR) System

## 📌 Overview

Developed a real-time **Automated Number Plate Recognition (ANPR)** system capable of detecting vehicle license plates and extracting registration numbers from live camera feeds.

The system was optimized for **edge deployment** on **NVIDIA Jetson Nano** using **NVIDIA DeepStream SDK (C++)** for low-latency inference and real-time processing.

---

# ⚙️ System Configuration

| Component | Details |
|---|---|
| 📷 Camera | CPPLUS 2MP 1080p Bullet Camera |
| 🖥️ Edge Device | NVIDIA Jetson Nano |
| 🎮 GPU Memory | 4 GB |
| 🧠 RAM | 4 GB |
| 💾 Storage | 16 GB eMMC |
| ⚡ Framework | NVIDIA DeepStream SDK (C++) |
| 🤖 Detection Model | YOLOv5 Small |
| 🗄️ Database | SQLite |
| 🔄 Processing Type | Real-Time Edge Inference |

---

# 🏗️ Architecture Overview

## 🔹 Two-Stage Deep Learning Pipeline

The system used a **two-model architecture** for efficient and accurate number plate recognition.

---

## 🥇 Stage 1 — Number Plate Detection

### 📥 Input Resolution

800 × 600

### 🤖 Model

YOLOv5 Small

### 🎯 Responsibilities

- Detect vehicles from live camera feed
- Localize number plates
- Crop detected plate regions
- Push cropped plates into processing queue

---

## 🥈 Stage 2 — OCR / Number Recognition

### 📥 Input Resolution

180 × 50

### 🎯 Responsibilities

- Receive cropped plate images
- Perform OCR inference
- Extract alphanumeric registration number
- Generate final ANPR result

---

# 🔄 Multi-Threaded Processing Pipeline

The application was implemented using a **producer-consumer multi-threaded architecture** in C++.

---

## 🧵 Thread 1 — Plate Detection Producer

### Responsibilities

- Continuously process RTSP/live camera stream
- Run YOLOv5 plate detection
- Crop detected number plates
- Push cropped plates into shared queue

---

## 🧵 Thread 2 — OCR Consumer

### Responsibilities

- Pop plate images from queue
- Run OCR inference
- Generate ANPR output
- Store results into SQLite database

---

# 📊 Performance Metrics

| Metric | Value |
|---|---|
| ⏱️ End-to-End Latency | ~250 ms |
| 🚀 Throughput | 8–9 FPS |
| 🖥️ Deployment Device | Jetson Nano 4 GB |
| ⚡ Inference Type | Real-Time Edge Inference |

---

# 🧠 Key Engineering Decisions

## 1️⃣ Two-Stage Detection Pipeline

Instead of directly running OCR on full camera frames:

- First model localized number plates
- Second model processed only cropped plate regions

### ✅ Benefits

- Reduced OCR noise
- Improved recognition accuracy
- Faster inference on edge hardware
- Better modularity

---

## 2️⃣ Queue-Based Asynchronous Architecture

Implemented a producer-consumer queue system:

- Detection thread continuously processed frames
- OCR thread independently consumed plate crops

### ✅ Benefits

- Reduced blocking operations
- Improved GPU utilization
- Better pipeline parallelism
- Stable real-time processing

---

## 3️⃣ Edge Optimization Using NVIDIA DeepStream

Used NVIDIA DeepStream SDK for:

- GPU-accelerated inference
- Efficient video decoding
- TensorRT optimization
- Low-latency streaming
- Real-time pipeline execution

---

# ⚠️ Technical Challenges Faced

## 📷 Real-World Camera Challenges

- Motion blur
- Low lighting conditions
- Reflection and glare
- Skewed number plates
- Small/distant plates

---

## 🖥️ Edge Hardware Constraints

### Jetson Nano Limitations

- Limited GPU memory (4 GB)
- Limited compute capability
- Thermal throttling concerns
- Real-time latency requirements

---

# ⚡ Optimization Decisions

## 🔹 Why YOLOv5 Small?

Chosen because:

- Lightweight architecture
- Faster inference speed
- Better FPS on edge hardware
- Lower memory consumption

---

## 🔹 Why SQLite?

Selected because:

- Lightweight embedded database
- Minimal memory overhead
- No separate DB server required
- Suitable for edge deployment

---

# 📌 Amazon Leadership Principle Mapping

| Leadership Principle | Project Alignment |
|---|---|
| 🔍 Deep Dive | Profiling latency, OCR debugging, GPU optimization |
| 💡 Invent and Simplify | Queue-based modular ANPR architecture |
| 🧑‍💻 Ownership | End-to-end edge deployment |
| ⚡ Bias for Action | Real-time deployment under hardware constraints |
| 🎯 Deliver Results | Achieved stable real-time inference on Jetson Nano |

---

# 🎤 Strong Interview Closing Line

> “One of the biggest learnings from this project was balancing accuracy and latency under constrained edge hardware. I had to deeply analyze bottlenecks across detection, OCR, threading, and GPU utilization to achieve stable real-time performance on Jetson Nano.”

# 📷 Reducing Motion Blur in ANPR Systems

## 1️⃣ Increase Shutter Speed (Most Important)

Motion blur occurs when moving vehicles remain exposed to the camera sensor for too long.

Use faster shutter speeds such as:

| Vehicle Speed | Recommended Shutter Speed |
|---|---|
| Slow vehicles | 1/250 s |
| Medium traffic | 1/500 s |
| Fast vehicles | 1/1000 s or faster |

### ✅ Benefits

- Sharper number plates
- Reduced motion streaking
- Improved OCR accuracy

---

# 2️⃣ Increase ISO (Compensates for Reduced Light)

Faster shutter speeds reduce the amount of light reaching the sensor.

To compensate:
- Increase ISO moderately

Example:
- ISO 100 → darker image
- ISO 800 → brighter image

### ⚠️ Tradeoff

Very high ISO can introduce:
- image noise
- graininess
- OCR degradation

---

# 3️⃣ Use External Illumination

Professional ANPR systems commonly use:
- IR illuminators
- LED lighting

### ✅ Benefits

- Lower ISO usage
- Faster shutter speeds
- Better nighttime plate visibility
- Improved image sharpness

---

# 4️⃣ Reduce Exposure Time

Shorter exposure time helps:
- freeze vehicle motion
- minimize blur artifacts
- improve plate readability

---

# 5️⃣ Use Higher FPS Cameras

Higher FPS cameras capture more frames per second.

### Recommended

- Minimum: 30 FPS
- Preferred: 60 FPS for highways/high-speed traffic

### ✅ Benefits

- Higher probability of capturing sharp frames
- Improved detection consistency

---

# 6️⃣ Lock Camera Settings

Avoid unstable auto-exposure behavior.

Use:
- Manual shutter speed
- Fixed ISO
- Fixed exposure settings

### ✅ Benefits

- Consistent frame quality
- Stable OCR performance
- Reduced exposure fluctuations

---

# 🎯 Recommended Camera Settings for ANPR

| Setting | Recommended Value |
|---|---|
| Shutter Speed | 1/500 – 1/1000 |
| ISO | 400–800 |
| FPS | 30+ |
| Exposure Mode | Manual |
| Focus | Fixed |
| Lighting | IR illumination preferred |

---

# 🎤 Interview-Friendly Explanation

> “To reduce motion blur, I primarily increased shutter speed so moving vehicles appeared sharper in each frame. Since faster shutter speeds reduce brightness, I compensated using moderate ISO increases while balancing image noise. We also tuned exposure settings to maintain OCR readability under real-world traffic conditions.”