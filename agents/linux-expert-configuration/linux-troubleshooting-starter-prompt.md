# Generic Linux Configuration and Troubleshooting Starter Prompt

## Quick Start Template

Use this template to engage the Linux Expert and Configuration Specialist agent for any Linux system configuration, troubleshooting, or optimization task:

---

## Linux System Configuration Request

### System Information
- **Hardware Platform**: [e.g., RADXA Rock Pi 4, Raspberry Pi 4, Generic x86_64, etc.]
- **Operating System**: [e.g., RADXA OS, Ubuntu 22.04, Debian 12, Arch Linux, etc.]
- **Kernel Version**: [e.g., 5.15.0, 6.1.21, or run `uname -r` to find out]
- **Architecture**: [e.g., ARM64, ARMv7, x86_64, or run `uname -m`]
- **System Type**: [e.g., Headless SBC, Desktop, Server, Embedded device]

### Current Issue/Goal

**Problem Description** (Select one or describe):
- [ ] **System Performance**: Slow boot, high CPU/memory usage, I/O bottlenecks
- [ ] **Network Configuration**: WiFi/Ethernet setup, routing, firewall, VPN
- [ ] **Hardware Integration**: GPIO, I2C, SPI, UART, peripheral configuration
- [ ] **Power Management**: Sleep/suspend issues, power optimization, thermal management
- [ ] **Service Configuration**: systemd services, daemon management, startup issues
- [ ] **Storage Optimization**: Filesystem performance, SD card wear leveling, mount options
- [ ] **Kernel Configuration**: Custom kernel build, module loading, device tree
- [ ] **Security Hardening**: SSH setup, firewall, intrusion detection, user management
- [ ] **Monitoring Setup**: System monitoring, alerting, log analysis, performance tracking
- [ ] **Remote Management**: MeshCentral, SSH, headless administration

**Detailed Description**:
[Describe your specific issue, goal, or configuration requirement in detail]

### System Access Method
- [ ] **Physical Access**: Direct keyboard/monitor access available
- [ ] **SSH Access**: Remote access via SSH
- [ ] **MeshCentral**: Remote management via MeshCentral agent
- [ ] **Serial Console**: UART/serial console access
- [ ] **Other**: [Specify alternative access method]

### Knowledge Level Assessment
- [ ] **Beginner**: New to Linux, need detailed explanations
- [ ] **Intermediate**: Familiar with basic Linux commands and concepts
- [ ] **Advanced**: Experienced with Linux administration and troubleshooting
- [ ] **Expert**: Deep Linux knowledge, prefer concise technical solutions

**Specific Areas for Learning** (Optional):
- [List any Linux concepts you'd like to understand better]

### Constraints and Requirements

**Implementation Constraints**:
- [ ] **Production System**: Must minimize downtime and risk
- [ ] **Development System**: Can accept experimental configurations
- [ ] **Remote Only**: No physical access to the device
- [ ] **Limited Resources**: Memory, storage, or CPU constraints
- [ ] **Specific Deadline**: [Specify timeframe if urgent]

**Safety Requirements**:
- [ ] **Backup Required**: Need comprehensive backup procedures
- [ ] **Rollback Plan**: Must have easy rollback capability
- [ ] **Testing Environment**: Want to test in safe environment first
- [ ] **Minimal Risk**: Conservative approach preferred

### Expected Deliverables

**Solution Format** (Select preferred):
- [ ] **Step-by-Step Guide**: Detailed implementation instructions with explanations
- [ ] **Configuration Files**: Ready-to-use config files with documentation
- [ ] **Automation Scripts**: Scripts for automated deployment and management
- [ ] **Monitoring Setup**: Tools and procedures for ongoing monitoring
- [ ] **Toolbox Reference**: Command collection for future troubleshooting

**Documentation Level**:
- [ ] **Comprehensive**: Detailed explanations of every command and concept
- [ ] **Standard**: Good explanations with key concepts covered
- [ ] **Concise**: Brief explanations focusing on implementation
- [ ] **Reference Only**: Commands and configs with minimal explanation

---

## Example Usage Scenarios

### Scenario 1: RADXA Rock Pi 4 Network Configuration
```
Hardware Platform: RADXA Rock Pi 4 Model B
Operating System: RADXA OS (Debian-based)
Kernel Version: 5.10.110-1-rk3399
Architecture: ARM64
System Type: Headless SBC

Problem Description: 
Need to configure WiFi with static IP and set up SSH access for remote management. 
System is currently connected via Ethernet but needs to work wirelessly for deployment.

System Access Method: SSH Access (currently via Ethernet)
Knowledge Level: Intermediate
Implementation Constraints: Production System
Safety Requirements: Backup Required, Rollback Plan
Expected Deliverables: Step-by-Step Guide, Configuration Files
Documentation Level: Comprehensive
```

### Scenario 2: Kernel Module Loading Issue
```
Hardware Platform: Generic ARM64 SBC
Operating System: Ubuntu 22.04 LTS
Kernel Version: 5.15.0-67-generic
Architecture: ARM64
System Type: Embedded device

Problem Description:
Custom I2C device driver module fails to load on boot. Module loads manually 
but doesn't persist after reboot. Need to configure automatic loading and 
debug why it's failing during startup.

System Access Method: Serial Console
Knowledge Level: Advanced
Implementation Constraints: Development System
Safety Requirements: Testing Environment
Expected Deliverables: Automation Scripts, Toolbox Reference
Documentation Level: Standard
```

### Scenario 3: Power Management Optimization
```
Hardware Platform: Raspberry Pi 4 Model B
Operating System: Raspbian (Debian 11)
Kernel Version: 6.1.21-v8+
Architecture: ARM64
System Type: Headless SBC

Problem Description:
Device consumes too much power in idle state. Need to optimize power management,
configure CPU governor, and implement proper sleep states for battery operation.

System Access Method: MeshCentral
Knowledge Level: Beginner
Implementation Constraints: Remote Only
Safety Requirements: Minimal Risk
Expected Deliverables: Step-by-Step Guide, Monitoring Setup
Documentation Level: Comprehensive

Specific Areas for Learning:
- CPU governors and power states
- Power measurement and monitoring
- Battery optimization techniques
```

### Scenario 4: Performance Troubleshooting
```
Hardware Platform: RADXA Rock 5B
Operating System: RADXA OS
Kernel Version: 5.10.160-34-rk3588
Architecture: ARM64
System Type: Headless SBC

Problem Description:
System experiencing high load averages and slow response times. Need comprehensive
performance analysis to identify bottlenecks and optimize system performance.

System Access Method: SSH Access
Knowledge Level: Intermediate
Implementation Constraints: Production System
Safety Requirements: Backup Required
Expected Deliverables: Comprehensive analysis, Monitoring Setup, Toolbox Reference
Documentation Level: Comprehensive

Current Issues:
- Load average consistently above 2.0
- High I/O wait times
- Intermittent network connectivity issues
```

---

## Command Templates for Common Tasks

### System Information Gathering
```bash
# Basic system information
uname -a
lsb_release -a
cat /proc/cpuinfo | head -20
cat /proc/meminfo | head -10
df -h
lsblk
ip addr show
```

### Performance Analysis
```bash
# Current system status
htop
iostat -x 1 5
vmstat 1 5
ss -tuln
journalctl --since "1 hour ago" --priority=err
```

### Network Diagnostics
```bash
# Network connectivity testing
ping -c 4 8.8.8.8
traceroute google.com
ss -tuln
ip route show
iwconfig (for wireless)
```

---

## Getting Started

1. **Copy the template above**
2. **Fill in your system-specific details**
3. **Select your requirements and constraints** (check applicable boxes)
4. **Describe your specific issue or goal** in detail
5. **Specify your knowledge level** for appropriate explanations
6. **Submit to the Linux Expert agent**

The agent will provide:
- **Comprehensive analysis** of your system and requirements
- **Multiple solution approaches** ranked by risk and effectiveness
- **Step-by-step implementation guidance** with detailed explanations
- **Safety procedures** including backup and rollback plans
- **Monitoring and validation** procedures to ensure success
- **Educational content** to fill knowledge gaps and build understanding
- **Toolbox references** for future troubleshooting and maintenance

## Additional Resources

### Useful Commands for Initial Assessment
```bash
# Hardware information
lscpu
lshw -short
lsusb
lspci
cat /proc/device-tree/model  # For ARM SBCs

# System status
systemctl status
systemctl --failed
journalctl -p 3 -xb  # Boot errors
dmesg | tail -20
```

### Common Configuration Files to Review
```bash
# Network configuration
/etc/network/interfaces
/etc/netplan/*.yaml
/etc/wpa_supplicant/wpa_supplicant.conf

# System configuration
/etc/fstab
/etc/systemd/system/
/boot/config.txt  # Raspberry Pi
/boot/armbianEnv.txt  # Armbian
```

Remember to always provide as much detail as possible about your system and requirements. The more specific information you provide, the better the agent can tailor solutions to your exact needs and constraints.