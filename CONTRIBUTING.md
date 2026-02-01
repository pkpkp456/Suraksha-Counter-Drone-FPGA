# Contributing to Suraksha Counter-Drone System

🙏 **Thank you for your interest in contributing to India's indigenous defense technology!**

## 🇮🇳 Our Mission

Suraksha is more than a project—it's a movement towards **Atmanirbhar Bharat** in defense technology. Every contribution, no matter how small, helps secure our nation's skies.

---

## 📜 Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive environment for all contributors, regardless of:
- Experience level (students to professionals)
- Educational background
- Geographic location
- Technical expertise

### Expected Behavior

✅ **DO:**
- Be respectful and constructive in discussions
- Help fellow contributors
- Focus on technical merit
- Acknowledge others' contributions
- Keep national security in mind
- Follow coding standards

❌ **DON'T:**
- Engage in personal attacks or trolling
- Share sensitive defense information publicly
- Violate export control regulations
- Submit malicious code
- Plagiarize others' work

---

## 🎯 Ways to Contribute

### 1. 🐛 Bug Reports

Found a bug? Help us fix it!

**Before Submitting:**
- Check if the bug is already reported in [Issues](https://github.com/yourusername/suraksha-fpga/issues)
- Verify it's reproducible on the latest version

**Bug Report Template:**
```markdown
**Bug Description:**
Clear description of the issue

**Environment:**
- FPGA Board: Xilinx ZCU102
- Vivado Version: 2023.2
- OS: Ubuntu 22.04

**Steps to Reproduce:**
1. Run command X
2. Observe behavior Y
3. Expected Z, got W

**Logs/Screenshots:**
[Attach relevant files]

**Proposed Solution (optional):**
Your thoughts on fixing it
```

### 2. 💡 Feature Requests

Have an idea for enhancement?

**Template:**
```markdown
**Feature Title:** Brief description

**Problem Statement:**
What problem does this solve?

**Proposed Solution:**
How would you implement it?

**Impact:**
- Performance: +10% detection rate
- Complexity: Medium
- Priority: High

**Alternatives Considered:**
Other approaches you evaluated
```

### 3. 🔧 Code Contributions

#### Areas of Development

| Component | Language | Difficulty | Impact |
|-----------|----------|------------|--------|
| RF Processor | Verilog | Medium | High |
| Radar Pipeline | Verilog | Medium-Hard | High |
| Acoustic DoA | Verilog | Hard | Medium |
| AI Accelerator | Verilog/HLS | Hard | High |
| Sensor Fusion | Verilog/C++ | Hard | Very High |
| Algorithm Dev | MATLAB/Python | Medium | High |
| Testing Framework | Python | Easy-Medium | High |
| Documentation | Markdown | Easy | Critical |
| Web UI | JavaScript | Medium | Medium |

#### Getting Started

1. **Pick an Issue**
   - Browse [Good First Issues](https://github.com/yourusername/suraksha-fpga/labels/good%20first%20issue)
   - Comment to claim it
   - Wait for maintainer assignment

2. **Set Up Development Environment**
   ```bash
   # Fork the repository
   git clone https://github.com/YOUR-USERNAME/suraksha-fpga.git
   cd suraksha-fpga
   
   # Add upstream remote
   git remote add upstream https://github.com/yourusername/suraksha-fpga.git
   
   # Install pre-commit hooks
   pip install pre-commit
   pre-commit install
   
   # Verify environment
   ./scripts/verify_env.sh
   ```

3. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # OR
   git checkout -b bugfix/issue-123
   ```

4. **Make Changes**
   - Follow coding standards (see below)
   - Add tests for new features
   - Update documentation

5. **Test Locally**
   ```bash
   # Run unit tests
   cd rtl/sim
   ./run_tests.sh
   
   # Check synthesis
   cd vivado/
   vivado -mode batch -source check_syntax.tcl
   
   # Verify documentation builds
   cd docs/
   make html
   ```

6. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat(rf): add improved CFAR detector
   
   - Implement 2D CFAR algorithm
   - Add adaptive threshold calculation
   - Update unit tests
   - Closes #123"
   ```

7. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```
   Then create Pull Request on GitHub

---

## 📝 Coding Standards

### Verilog/SystemVerilog

#### Module Structure
```verilog
// File: rtl/module_category/module_name.v
// Description: Brief description of module functionality
// Author: Your Name <your.email@example.com>
// Date: YYYY-MM-DD
//
// Parameters:
//   DATA_WIDTH - Width of data bus (default: 32)
//   DEPTH      - FIFO depth (default: 1024)
//
// Ports:
//   clk        - System clock
//   rst_n      - Active-low reset
//   ...

module module_name #(
    parameter DATA_WIDTH = 32,
    parameter DEPTH = 1024
)(
    input  wire                    clk,
    input  wire                    rst_n,
    
    // AXI4-Lite control interface
    input  wire [31:0]             s_axi_awaddr,
    input  wire                    s_axi_awvalid,
    output wire                    s_axi_awready,
    
    // Data input (AXI-Stream)
    input  wire [DATA_WIDTH-1:0]   s_axis_tdata,
    input  wire                    s_axis_tvalid,
    output wire                    s_axis_tready,
    
    // Data output (AXI-Stream)
    output wire [DATA_WIDTH-1:0]   m_axis_tdata,
    output wire                    m_axis_tvalid,
    input  wire                    m_axis_tready
);

// Internal signals (alphabetically organized)
reg  [7:0]  counter;
wire        enable;
reg  [DATA_WIDTH-1:0] data_buffer;

// Continuous assignments
assign enable = s_axis_tvalid && s_axis_tready;

// Sequential logic
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        counter <= 8'h0;
        data_buffer <= {DATA_WIDTH{1'b0}};
    end else begin
        if (enable) begin
            counter <= counter + 1'b1;
            data_buffer <= s_axis_tdata;
        end
    end
end

// Instantiate sub-modules
submodule #(
    .WIDTH(DATA_WIDTH)
) sub_inst (
    .clk(clk),
    .rst_n(rst_n),
    .data_in(data_buffer),
    .data_out(m_axis_tdata)
);

endmodule
```

#### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Modules | `snake_case` | `rf_processor`, `axi_lite_regs` |
| Parameters | `UPPER_CASE` | `DATA_WIDTH`, `FIFO_DEPTH` |
| Inputs | `lowercase` | `clk`, `rst_n`, `data_in` |
| Outputs | `lowercase` | `data_out`, `valid` |
| Wires | `lowercase` | `internal_signal` |
| Registers | `lowercase` + `_reg` | `counter_reg`, `state_reg` |
| Active-low | suffix `_n` | `rst_n`, `cs_n` |

#### Best Practices

✅ **DO:**
- Use non-blocking assignments (`<=`) in sequential blocks
- Use blocking assignments (`=`) in combinational blocks
- Always specify bit widths explicitly
- Use parameters for configurable values
- Add meaningful comments
- Reset all registers
- Use synchronous resets when possible

❌ **DON'T:**
- Mix blocking and non-blocking in same block
- Use delays in synthesizable code (`#10`)
- Create combinational loops
- Infer latches unintentionally
- Use `X` or `Z` in synthesizable code (sim only)

### Python Code

Follow [PEP 8](https://pep8.org/) style guide:

```python
"""
Module docstring explaining purpose.
"""

import numpy as np
import matplotlib.pyplot as plt
from typing import List, Tuple, Optional


class RadarProcessor:
    """
    Processes FMCW radar data.
    
    Attributes:
        sample_rate: ADC sampling rate in Hz
        chirp_duration: Chirp duration in seconds
    """
    
    def __init__(self, sample_rate: float, chirp_duration: float):
        """
        Initialize radar processor.
        
        Args:
            sample_rate: ADC sampling rate in Hz
            chirp_duration: Chirp duration in seconds
        """
        self.sample_rate = sample_rate
        self.chirp_duration = chirp_duration
    
    def process_chirp(self, data: np.ndarray) -> Tuple[np.ndarray, float]:
        """
        Process a single chirp.
        
        Args:
            data: Raw ADC samples
            
        Returns:
            Tuple of (range_profile, detected_range)
            
        Raises:
            ValueError: If data length doesn't match expected
        """
        # Implementation
        pass
```

### C/C++ Code

```cpp
/**
 * @file suraksha_driver.c
 * @brief Device driver for Suraksha FPGA hardware
 * @author Your Name <your.email@example.com>
 */

#include <stdio.h>
#include <stdint.h>
#include "suraksha_regs.h"

/**
 * Initialize the RF processor module
 * 
 * @param base_addr Base address of RF processor registers
 * @return 0 on success, negative error code on failure
 */
int rf_processor_init(volatile uint32_t *base_addr) {
    if (base_addr == NULL) {
        return -EINVAL;
    }
    
    // Reset module
    base_addr[REG_CONTROL] = CTRL_RESET;
    usleep(1000);
    
    // Configure parameters
    base_addr[REG_FFT_SIZE] = 8192;
    base_addr[REG_THRESHOLD] = 1000;
    
    // Enable
    base_addr[REG_CONTROL] = CTRL_ENABLE;
    
    return 0;
}
```

---

## 🧪 Testing Requirements

### Unit Tests

Every module must have a testbench:

```verilog
// File: rtl/module_category/tb/tb_module_name.v

`timescale 1ns / 1ps

module tb_module_name;

// Clock generation
reg clk;
initial clk = 0;
always #5 clk = ~clk;  // 100 MHz

// DUT signals
reg rst_n;
reg [31:0] data_in;
wire [31:0] data_out;
wire valid;

// Instantiate DUT
module_name #(
    .DATA_WIDTH(32)
) dut (
    .clk(clk),
    .rst_n(rst_n),
    .data_in(data_in),
    .data_out(data_out),
    .valid(valid)
);

// Test stimulus
initial begin
    // Initialize
    rst_n = 0;
    data_in = 0;
    
    // Reset sequence
    #100 rst_n = 1;
    
    // Test case 1: Basic functionality
    #100;
    data_in = 32'h12345678;
    
    // Wait for output
    wait(valid);
    
    // Check result
    if (data_out == 32'hEXPECTED) begin
        $display("✓ PASS: Test case 1");
    end else begin
        $display("✗ FAIL: Expected 0xEXPECTED, got 0x%h", data_out);
    end
    
    // More test cases...
    
    #1000 $finish;
end

// Monitor signals
initial begin
    $monitor("Time=%0t rst_n=%b data_in=%h data_out=%h valid=%b", 
             $time, rst_n, data_in, data_out, valid);
end

// Dump waveforms
initial begin
    $dumpfile("tb_module_name.vcd");
    $dumpvars(0, tb_module_name);
end

endmodule
```

### Integration Tests

Test module interactions:
- RF → AI → Fusion
- Radar → Fusion
- Multiple sensors → Fusion

### Coverage Requirements

- Line coverage: >90%
- Branch coverage: >80%
- Functional coverage: 100% of specified features

---

## 📚 Documentation Standards

### Code Comments

```verilog
// Single-line comment for simple explanations

/*
 * Multi-line comment for complex algorithms:
 * 1. First step explanation
 * 2. Second step explanation
 * 3. Mathematical formula: y = mx + c
 */
```

### README Files

Each major directory should have a README:
```markdown
# Module Name

## Purpose
Brief description

## Contents
- `file1.v` - Description
- `file2.v` - Description

## Usage
How to use this module

## Testing
How to test

## References
- Link to specification
- Related papers
```

### Technical Documentation

- Use diagrams for complex architectures
- Include timing diagrams for interfaces
- Provide example code
- List all assumptions
- Document limitations

---

## 🔄 Pull Request Process

### PR Template

When creating a PR, use this template:

```markdown
## Description
Brief summary of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring

## Related Issues
Fixes #123
Related to #456

## Changes Made
- Added CFAR detector module
- Updated RF processor pipeline
- Added unit tests for CFAR
- Updated documentation

## Testing Done
- [x] Unit tests pass
- [x] Integration tests pass
- [x] Synthesis successful
- [x] Timing constraints met
- [ ] Hardware tested (if applicable)

## Checklist
- [x] Code follows style guidelines
- [x] Self-review completed
- [x] Comments added for complex code
- [x] Documentation updated
- [x] No new warnings
- [x] Tests added/updated
- [x] All tests passing

## Screenshots/Waveforms (if applicable)
[Attach simulation waveforms, synthesis reports, etc.]

## Performance Impact
- Resource utilization: +5% LUTs, +3% FFs
- Timing: Meets 250 MHz target
- Power: +2W estimated

## Additional Notes
Any other information for reviewers
```

### Review Process

1. **Automated Checks** (must pass)
   - Linting (verilator, pylint)
   - Unit tests
   - Build verification

2. **Code Review** (by maintainers)
   - Functionality correctness
   - Code quality
   - Performance impact
   - Documentation completeness

3. **Testing Review**
   - Test coverage adequate?
   - Edge cases handled?
   - Hardware tested (if applicable)?

4. **Approval & Merge**
   - Requires 2 approvals for core modules
   - Requires 1 approval for docs/tests
   - Squash commits if requested

---

## 🏆 Recognition Program

### Contributor Levels

| Level | Contributions | Recognition |
|-------|--------------|-------------|
| 🥉 **Bronze** | 1-5 merged PRs | Name in CONTRIBUTORS.md |
| 🥈 **Silver** | 6-15 merged PRs | Badge + Certificate |
| 🥇 **Gold** | 16-30 merged PRs | Badge + Certificate + Recommendation Letter |
| 💎 **Diamond** | 31+ merged PRs | All above + Annual Award |
| ⭐ **Core Maintainer** | Long-term commitment | Direct repository access |

### Monthly Recognition

- 🌟 **Contributor of the Month**
- 📝 **Best Documentation Award**
- 🐛 **Bug Hunter Award**
- 💡 **Innovation Award**

---

## 🛠️ Development Tools

### Recommended IDE Setup

**For Verilog:**
- VS Code with extensions:
  - Verilog-HDL/SystemVerilog
  - WaveTrace
  - TerosHDL
- Emacs with verilog-mode
- Vim with verilog plugins

**For Python:**
- VS Code / PyCharm
- Jupyter Lab (for algorithms)

### Useful Scripts

```bash
# Check code style
./scripts/lint_verilog.sh rtl/

# Run all tests
./scripts/run_all_tests.sh

# Generate documentation
./scripts/gen_docs.sh

# Check resource utilization
./scripts/check_resources.sh
```

---

## 📞 Getting Help

### Questions?

- 💬 **GitHub Discussions**: General questions
- 🐛 **GitHub Issues**: Bug reports, feature requests
- 📧 **Mailing List**: suraksha-dev@googlegroups.com
- 💼 **Mentorship**: Request a mentor in discussions

### Stuck on Something?

Don't hesitate to ask! We're here to help:
1. Check existing issues and discussions
2. Search documentation
3. Ask in discussions with detailed context
4. Tag with appropriate labels

---

## 🎓 Learning Resources

### New to FPGA?

- [FPGA Tutorial Series](docs/tutorials/)
- [Verilog Quick Reference](docs/references/verilog_quick_ref.md)
- [Signal Processing Basics](docs/references/dsp_basics.md)

### New to Defense Tech?

- [Counter-Drone Fundamentals](docs/domain/counter_drone_101.md)
- [Radar Basics](docs/domain/radar_basics.md)
- [RF Signal Intelligence](docs/domain/rf_sigint.md)

---

## 📋 Checklist Before Submitting

- [ ] Code compiles without errors/warnings
- [ ] All tests pass
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (for releases)
- [ ] Commit messages follow convention
- [ ] Branch is up-to-date with main
- [ ] No merge conflicts
- [ ] PR template filled completely
- [ ] Self-review completed

---

## 🇮🇳 Final Note

By contributing to Suraksha, you're part of India's journey towards technological self-reliance in defense. Every line of code, every test, every documentation update brings us closer to a safer nation.

**Jai Hind!** 🇮🇳

---

## 📄 Legal

By contributing, you agree that:
1. Your contributions are your original work
2. You grant the project a perpetual license to use your contributions
3. You comply with export control regulations
4. You've read and agree to the Code of Conduct

---

*Questions about contributing? Email: contribute@suraksha-project.org*