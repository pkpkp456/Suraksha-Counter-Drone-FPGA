# 🛡️ SURAKSHA - Counter-Drone FPGA IP Core

<div align="center">

![Suraksha Logo](docs/assets/suraksha-banner.png)

**Open-Source Multi-Sensor Counter-Drone System**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made in India](https://img.shields.io/badge/Made%20in-India-orange.svg)](https://en.wikipedia.org/wiki/India)
[![National Security](https://img.shields.io/badge/National-Security-red.svg)]()

*Securing Indian skies through indigenous technology*

[Features](#-features) • [Architecture](#-system-architecture) • [Getting Started](#-getting-started) • [Contribute](#-contributing) • [Roadmap](#-roadmap)

</div>

---

## 🇮🇳 Vision

**Suraksha** (Sanskrit: सुरक्षा, meaning "Protection") is India's first fully open-source counter-drone system built on FPGA technology. Our mission is to develop cutting-edge indigenous defense technology that protects critical infrastructure, military installations, and public spaces from unauthorized drone threats.

### Why Open Source?

In the spirit of **Atmanirbhar Bharat** (Self-Reliant India), we believe that:
- 🔓 **Transparency** builds trust in defense systems
- 🤝 **Collaboration** accelerates innovation
- 🎓 **Education** creates the next generation of defense engineers
- 🇮🇳 **Indigenous development** strengthens national security

---

## 🎯 Features

### Multi-Sensor Fusion Architecture

- **📡 RF Signal Intelligence**
  - Wide-band spectrum monitoring (400 MHz - 6 GHz)
  - Protocol detection (DJI, FPV, WiFi, LoRa)
  - Direction finding and signal fingerprinting
  - Frequency hopping detection

- **📊 FMCW Radar Processing**
  - 24 GHz radar with 200 MHz bandwidth
  - Range detection: 50m to 3km
  - Velocity measurement: ±50 m/s
  - Micro-Doppler signature analysis (propeller detection)
  - 2D CFAR detection

- **🎙️ Acoustic Direction-of-Arrival**
  - 8-channel microphone array
  - Beamforming and MUSIC algorithm
  - 5° angular resolution
  - Propeller blade count identification

- **🤖 AI-Powered Classification**
  - Real-time neural network inference
  - INT8 quantized models
  - Systolic array acceleration
  - Categories: Consumer, FPV, Military, Unknown

- **🎯 Sensor Fusion & Tracking**
  - Extended Kalman Filter implementation
  - Multi-hypothesis tracking
  - Track-before-detect algorithms
  - <5m position accuracy at 1km range

### Hardware Specifications

| Component | Specification |
|-----------|--------------|
| **FPGA Platform** | Xilinx Zynq UltraScale+ ZU9EG or Zynq-7000 |
| **Processing Elements** | 4× RF channels, 1× Radar, 8× Acoustic |
| **Compute Power** | ~5 TFLOPS (INT8), 2,520 DSP slices |
| **Memory** | 4GB DDR4, 38 Mb BRAM |
| **Interfaces** | Gigabit Ethernet, UART, SPI, I2C, GPIO |
| **Power Consumption** | 15-25W (typical operation) |
| **Operating Temp** | -40°C to +85°C |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SURAKSHA FPGA CORE                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ RF       │  │ Radar    │  │ Acoustic │  │ Camera   │  │
│  │ Processor│  │ Processor│  │   DoA    │  │(Optional)│  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│       │             │              │             │         │
│       └─────────────┴──────────────┴─────────────┘         │
│                      │                                      │
│              ┌───────▼────────┐                            │
│              │  AI Inference  │                            │
│              │   Accelerator  │                            │
│              └───────┬────────┘                            │
│                      │                                      │
│              ┌───────▼────────┐                            │
│              │ Sensor Fusion  │                            │
│              │  (EKF Tracker) │                            │
│              └───────┬────────┘                            │
│                      │                                      │
│              ┌───────▼────────┐                            │
│              │    Threat      │                            │
│              │  Assessment    │                            │
│              └───────┬────────┘                            │
├──────────────────────┼──────────────────────────────────────┤
│     ARM Cortex-A53   │   (Application Processor)           │
│                      ▼                                      │
│           ┌──────────────────┐                             │
│           │  User Interface  │                             │
│           │ (Web/Mobile/CLI) │                             │
│           └──────────────────┘                             │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

- **HDL**: Verilog/SystemVerilog
- **Simulation**: ModelSim, Vivado Simulator
- **Synthesis**: Xilinx Vivado 2023.2+
- **Embedded OS**: PetaLinux (Yocto-based)
- **Application**: C/C++, Python
- **AI Framework**: TensorFlow Lite, ONNX
- **Build System**: CMake, Make

---

## 🚀 Getting Started

### Prerequisites

#### Hardware
- **Minimum**: Xilinx ZC702 (Zynq-7000) - ₹1-1.5 lakhs
- **Recommended**: Xilinx ZCU102 (Zynq UltraScale+) - ₹4-5 lakhs
- **For Testing**: HackRF One or ADALM-PLUTO SDR

#### Software
```bash
# Required tools
- Xilinx Vivado 2023.2 or later
- ModelSim/QuestaSim (for simulation)
- MATLAB R2023b (for algorithm development)
- Python 3.10+
- Git
```

### Quick Start

#### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/suraksha-fpga.git
cd suraksha-fpga
```

#### 2. Set Up Environment
```bash
# Source Vivado settings
source /opt/Xilinx/Vivado/2023.2/settings64.sh

# Install Python dependencies
pip install -r requirements.txt

# Install MATLAB toolboxes (if available)
# - Signal Processing Toolbox
# - Fixed-Point Designer
```

#### 3. Run Simulations
```bash
cd rtl/sim
./run_tests.sh all
```

#### 4. Build FPGA Image
```bash
cd vivado/
vivado -mode batch -source build_project.tcl
```

#### 5. Generate Bitstream
```bash
# In Vivado GUI or via command line
vivado -mode batch -source generate_bitstream.tcl
```

### First Test - RF Tone Detection

```bash
# Run the RF pipeline testbench
cd rtl/rf_processor/tb
vsim -do "do run_tb_rf_pipeline.do"

# Expected output: Detection of 10 MHz tone
# Check waveform for freq_detected signal
```

---

## 📚 Documentation

Comprehensive documentation is available in the `docs/` directory:

- [**System Specification**](docs/specification/system_spec.md) - Complete technical requirements
- [**Implementation Roadmap**](docs/Suraksha_Implementation_Roadmap.md) - Stage-by-stage development guide
- [**Hardware Design**](docs/hardware/pcb_design.md) - PCB schematics and BOM
- [**Software Guide**](docs/software/user_manual.md) - Application programming
- [**Testing Procedures**](docs/test_plans/validation.md) - QA and field tests
- [**API Reference**](docs/api/register_map.md) - Register definitions

### Tutorials

- [Tutorial 1: Building Your First FPGA Module](docs/tutorials/tutorial_01_basics.md)
- [Tutorial 2: Implementing FFT on FPGA](docs/tutorials/tutorial_02_fft.md)
- [Tutorial 3: Sensor Fusion with Kalman Filters](docs/tutorials/tutorial_03_fusion.md)
- [Tutorial 4: Deploying ML Models on FPGA](docs/tutorials/tutorial_04_ai.md)

---

## 🤝 Contributing

**We welcome contributions from all Indians passionate about national security!**

Whether you're a:
- 🎓 **Student** learning FPGA design
- 👨‍💻 **Professional** with DSP/embedded experience
- 🔬 **Researcher** in radar/RF/AI
- 🛠️ **Maker** who loves electronics
- 🇮🇳 **Patriot** who wants to contribute to defense

**Your contribution matters!**

### How to Contribute

1. **Read** our [Contributing Guidelines](CONTRIBUTING.md)
2. **Check** the [Issue Tracker](https://github.com/yourusername/suraksha-fpga/issues) for tasks
3. **Fork** the repository
4. **Create** a feature branch
5. **Submit** a Pull Request

### Areas of Contribution

| Area | Skills Needed | Difficulty |
|------|---------------|------------|
| 🔧 **Verilog Modules** | HDL, Digital Design | Medium |
| 📊 **Algorithm Development** | MATLAB, DSP | Medium-Hard |
| 🤖 **AI Models** | Python, TensorFlow | Medium |
| 📖 **Documentation** | Technical Writing | Easy |
| 🧪 **Testing** | Verification, Python | Easy-Medium |
| 🖥️ **Software/UI** | C++, Python, Web | Medium |
| 🔌 **Hardware** | PCB Design, RF | Hard |

### Recognition

All contributors will be:
- ✨ Listed in our [CONTRIBUTORS.md](CONTRIBUTORS.md) file
- 🏆 Awarded badges based on contribution level
- 📢 Featured in our monthly newsletter
- 🎖️ Given recommendation letters (for significant contributions)

---

## 🗺️ Roadmap

### ✅ Phase 1: Foundation (Months 1-3) - **CURRENT**
- [x] Project setup and documentation
- [x] Basic AXI infrastructure
- [x] Fixed-point math library
- [ ] RF signal processor
- [ ] Initial simulations

### 🔄 Phase 2: Core Modules (Months 4-9)
- [ ] Radar processing pipeline
- [ ] Acoustic beamforming
- [ ] AI inference accelerator
- [ ] Individual module testing

### 🎯 Phase 3: Integration (Months 10-12)
- [ ] Sensor fusion engine
- [ ] System integration
- [ ] Software development
- [ ] Lab testing

### 🚀 Phase 4: Validation (Months 13-15)
- [ ] Field testing
- [ ] Performance optimization
- [ ] Production preparation
- [ ] Certification

### 🌟 Future Enhancements
- Multi-target tracking (32+ simultaneous)
- 4D radar (elevation scanning)
- Computer vision integration
- Electronic countermeasures
- Swarm detection algorithms
- Edge AI improvements

---

## 📊 Performance Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| **Detection Range (RF)** | 3-5 km | 🔄 In Development |
| **Detection Range (Radar)** | 2-3 km | 🔄 In Development |
| **Position Accuracy** | <5m @ 1km | 🔄 In Development |
| **Velocity Accuracy** | <0.5 m/s | 🔄 In Development |
| **Classification Accuracy** | >94% | 🔄 In Development |
| **Processing Latency** | <100 ms | 🔄 In Development |
| **False Alarm Rate** | <5% | 🔄 In Development |
| **Update Rate** | 10 Hz | 🔄 In Development |

---

## 🏛️ Use Cases

### Critical Infrastructure Protection
- ✈️ **Airports** - No-fly zone enforcement
- 🏭 **Industrial Facilities** - Perimeter security
- ⚡ **Power Plants** - Critical asset protection
- 🏛️ **Government Buildings** - VIP security

### Military Applications
- 🎖️ **Forward Operating Bases** - Base defense
- 🚁 **Convoy Protection** - Mobile deployment
- 🗺️ **Border Surveillance** - Remote monitoring
- 🎯 **Counter-UAS Operations** - Tactical defense

### Public Safety
- 🏟️ **Stadiums & Events** - Crowd protection
- 🏙️ **Smart Cities** - Urban airspace management
- 🚨 **Emergency Response** - Disaster zones
- 🔬 **Research Facilities** - Secure areas

---

## 🛡️ Legal & Compliance

### Export Control
This project contains technology related to defense applications. Users must comply with:
- Indian Arms Act, 1959
- IT Act, 2000
- National Security regulations

### Licensing
- **Hardware & RTL**: Apache License 2.0
- **Software**: Apache License 2.0
- **Documentation**: Creative Commons BY-SA 4.0
- **AI Models**: Apache License 2.0

### Responsible Use
This technology is intended for:
- ✅ Legitimate security applications
- ✅ Research and education
- ✅ Defense of critical infrastructure
- ❌ NOT for surveillance of individuals
- ❌ NOT for violation of privacy laws
- ❌ NOT for unauthorized airspace violations

---

## 👥 Community

### Communication Channels

- 💬 **Discussions**: [GitHub Discussions](https://github.com/yourusername/suraksha-fpga/discussions)
- 📧 **Mailing List**: suraksha-dev@googlegroups.com
- 🐦 **Twitter**: [@SurakshaProject](https://twitter.com/surakshaproject)
- 💼 **LinkedIn**: [Suraksha Community](https://linkedin.com/company/suraksha-fpga)
- 📱 **Telegram**: [t.me/suraksha_fpga](https://t.me/suraksha_fpga)

### Events

- 📅 **Monthly Community Calls** - First Saturday, 6 PM IST
- 🎓 **Quarterly Workshops** - Online training sessions
- 🏆 **Annual Hackathon** - Suraksha Defense Innovation Challenge
- 🎤 **Conference Talks** - DefExpo, DRDO seminars

---

## 🎖️ Acknowledgments

This project is dedicated to:
- 🙏 **DRDO Scientists** - Inspiring indigenous defense innovation
- 🎓 **IIT/NIT Faculty** - Advancing engineering education
- 🪖 **Indian Armed Forces** - Protecting our nation
- 🇮🇳 **APJ Abdul Kalam** - Vision of self-reliant India

### Special Thanks
- Xilinx/AMD for FPGA tools and support
- Open-source community for foundational libraries
- Early contributors and testers

---

## 📄 License

Copyright © 2024 Suraksha Counter-Drone Project

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

---

## 📞 Contact

- **Project Lead**: [Email](mailto:suraksha-lead@example.com)
- **Technical Support**: [Email](mailto:suraksha-support@example.com)
- **Security Issues**: [Email](mailto:security@example.com)

---

<div align="center">

**🇮🇳 Jai Hind | जय हिन्द 🇮🇳**

*Building the future of Indian defense technology, one commit at a time.*

[![Star History](https://img.shields.io/github/stars/yourusername/suraksha-fpga?style=social)](https://github.com/yourusername/suraksha-fpga)
[![Follow](https://img.shields.io/github/followers/yourusername?style=social)](https://github.com/yourusername)

[⬆ Back to Top](#️-suraksha---counter-drone-fpga-ip-core)

</div>