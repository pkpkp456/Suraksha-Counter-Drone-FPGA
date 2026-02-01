---
name: Pull Request
about: Submit changes to the Suraksha project
title: '[TYPE] Brief description'
labels: ''
assignees: ''
---

## 📝 Description

<!-- Provide a clear and concise description of your changes -->

**Summary:**


**Motivation:**
<!-- Why is this change needed? What problem does it solve? -->


## 🔧 Type of Change

<!-- Check the relevant option(s) -->

- [ ] 🐛 Bug fix (non-breaking change that fixes an issue)
- [ ] ✨ New feature (non-breaking change that adds functionality)
- [ ] 💥 Breaking change (fix or feature that causes existing functionality to not work as expected)
- [ ] 📚 Documentation update
- [ ] 🎨 Code style/formatting (no functional changes)
- [ ] ♻️ Code refactoring (no functional changes)
- [ ] ⚡ Performance improvement
- [ ] ✅ Test addition/update
- [ ] 🔨 Build/CI update
- [ ] 🏗️ Architecture change

## 🔗 Related Issues

<!-- Link related issues. Use "Fixes #123" to auto-close issues when PR is merged -->

Fixes #
Related to #

## 📋 Changes Made

<!-- List the specific changes in bullet points -->

- 
- 
- 

## 🧪 Testing

<!-- Describe the testing you've done -->

### Test Environment
- **FPGA Board:** (e.g., ZCU102, ZC702, or Simulation only)
- **Vivado Version:** (e.g., 2023.2)
- **OS:** (e.g., Ubuntu 22.04)

### Tests Performed
- [ ] Unit tests
- [ ] Integration tests
- [ ] Simulation tests
- [ ] Synthesis verification
- [ ] Hardware testing (if applicable)

### Test Results
<!-- Describe the test results -->

```
# Paste test output or link to test artifacts
```

## 📊 Performance Impact

<!-- How do your changes affect system performance? -->

### Resource Utilization (FPGA)
<!-- Fill if applicable -->

| Resource | Before | After | Change |
|----------|--------|-------|--------|
| LUTs     |        |       |        |
| FFs      |        |       |        |
| BRAM     |        |       |        |
| DSPs     |        |       |        |

### Timing
<!-- Fill if applicable -->

- **Worst Negative Slack (WNS):** 
- **Worst Hold Slack (WHS):** 
- **Maximum Operating Frequency:** 
- **Timing met?** [ ] Yes [ ] No

### Power Consumption
<!-- Fill if applicable -->

- **Estimated Power:** 
- **Change from baseline:** 

### Processing Latency
<!-- Fill if applicable -->

- **Detection Latency:** 
- **Change from baseline:** 

## 📸 Screenshots/Waveforms

<!-- If applicable, add screenshots or simulation waveforms -->

### Simulation Waveforms
<!-- Attach waveform screenshots -->


### Synthesis Reports
<!-- Attach or link to synthesis/implementation reports -->


### Block Diagrams
<!-- If architecture changes, show before/after diagrams -->


## ✅ Checklist

<!-- Mark completed items with [x] -->

### Code Quality
- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my code
- [ ] I have commented complex/unclear code sections
- [ ] My code generates no new warnings
- [ ] I have removed all debug/test code

### Testing
- [ ] I have added tests for my changes
- [ ] All new and existing tests pass
- [ ] I have verified synthesis completes successfully
- [ ] I have verified timing constraints are met
- [ ] I have tested on actual hardware (if applicable)

### Documentation
- [ ] I have updated relevant documentation
- [ ] I have updated README.md (if needed)
- [ ] I have added/updated code comments
- [ ] I have updated the CHANGELOG.md (for releases)
- [ ] I have added docstrings (for Python code)

### Repository
- [ ] My branch is up-to-date with the target branch
- [ ] I have resolved all merge conflicts
- [ ] Commit messages follow the convention
- [ ] I have signed off my commits (DCO)

### Security & Compliance
- [ ] My changes don't expose sensitive information
- [ ] I comply with export control regulations
- [ ] I haven't included copyrighted material without permission

## 🎯 Migration Guide

<!-- If this is a breaking change, provide migration instructions -->

**Breaking Changes:**
<!-- List breaking changes -->

**Migration Steps:**
<!-- How should users update their code? -->

```verilog
// Before:
old_module_instance inst();

// After:
new_module_instance #(.NEW_PARAM(value)) inst();
```

## 🔮 Future Work

<!-- What related work should be done in the future? -->

- [ ] 
- [ ] 

## 📚 References

<!-- Add links to relevant documentation, papers, or discussions -->

- 
- 

## 💬 Additional Notes

<!-- Any additional information for reviewers -->


## 🙏 Acknowledgments

<!-- Credit anyone who helped with this work -->


---

## For Reviewers

### Review Focus Areas
<!-- Help reviewers know what to focus on -->

- [ ] Correctness of algorithm implementation
- [ ] Resource utilization efficiency
- [ ] Timing closure
- [ ] Test coverage
- [ ] Code readability
- [ ] Documentation completeness

### Specific Review Requests
<!-- Any specific aspects you'd like reviewed? -->


---

**By submitting this PR, I confirm that:**
- [x] My contribution is my original work
- [x] I have the right to submit this contribution
- [x] I agree to the project's license terms
- [x] I have read and followed the [Contributing Guidelines](CONTRIBUTING.md)
- [x] I have read and agree to the [Code of Conduct](CODE_OF_CONDUCT.md)

---

🇮🇳 **Jai Hind!** Contributing to India's defense technology.