# System Requirements for Qwen Academy

This document outlines the system requirements for participating in the Qwen Academy curriculum across different tracks.

## Minimum System Requirements (All Tracks)

### Operating System
- 64-bit version of Windows 10+ or macOS 10.14+ or Linux (Ubuntu 18.04+, RHEL 7+, or equivalent)

### Hardware
- **CPU**: Dual-core processor or better
- **RAM**: 8 GB minimum, 16 GB recommended
- **Storage**: 25 GB free disk space minimum, 50 GB recommended
- **Network**: Broadband internet connection

### Software
- Git version control system (Git 2.20 or higher)
- Modern web browser (Chrome, Firefox, Edge, or Safari)
- Text editor or IDE (VS Code recommended)

## Track-Specific Requirements

### AI-Native Software Engineering Track
- **Operating System**: Any of the above
- **Hardware**:
  - RAM: 16 GB minimum, 32 GB recommended for deep learning work
  - Storage: Additional 10-20 GB for datasets and models
  - Optional: NVIDIA GPU with CUDA support (for accelerated deep learning)
- **Software**:
  - Python 3.8 or higher
  - Package manager (pip or conda)
  - Jupyter Notebook or JupyterLab
  - AI/ML libraries as specified in each workshop

### Cloud & Reliability Engineering Track
- **Operating System**: Any of the above
- **Hardware**:
  - RAM: 16 GB recommended for container work
  - Storage: Additional space for container images
- **Software**:
  - Docker Desktop or equivalent
  - Cloud CLI tools (AWS CLI, Azure CLI, or gcloud)
  - Container orchestration tools (kubectl for Kubernetes)
  - Infrastructure as Code tools (Terraform, ARM templates, etc.)

### IoT, Edge & Embedded Intelligence Track
- **Operating System**: Any of the above
- **Hardware**:
  - USB ports for connecting development boards
  - Additional RAM if running hardware simulators
- **Software**:
  - Development environment for embedded systems (Arduino IDE, PlatformIO, etc.)
  - Serial communication tools
  - Hardware debugging tools
  - Emulators/simulators as needed

### SAP Cloud Engineering Track
- **Operating System**: Any of the above
- **Hardware**: Standard requirements (SAP systems run in cloud)
- **Software**:
  - SAP Business Application Studio (web-based) or equivalent
  - Node.js runtime (for CAP development)
  - Java Development Kit (for Java CAP implementations)
  - SAP Cloud SDK tools

## Recommended Development Setup

### Development Environment
- **IDE**: VS Code with appropriate extensions for your track
- **Terminal**: Native terminal or PowerShell/Git Bash
- **Version Control**: Git with a GitHub account

### Additional Tools by Track
- **AI Track**: Anaconda or Miniconda for environment management
- **Cloud Track**: Docker, Kubernetes tools (kubectl)
- **IoT Track**: Hardware debugging tools, oscilloscope simulator
- **SAP Track**: SAP-specific development tools

## Network Requirements

### Required Ports
- Standard web ports (80, 443) for accessing cloud services
- Development server ports (3000, 8080, etc.) for local testing
- SSH port (22) for remote access to cloud instances

### Bandwidth Recommendations
- Minimum: 10 Mbps download, 1 Mbps upload
- Recommended: 50+ Mbps download, 10+ Mbps upload
- For AI/ML workloads: Higher bandwidth may be needed for dataset downloads

## Testing Your Setup

Before beginning your first workshop, you can verify your system meets requirements by:

1. Running the basic commands from the setup guide
2. Testing connectivity to required cloud platforms
3. Verifying necessary software tools are properly installed
4. Checking available disk space and memory

## Troubleshooting System Issues

If you encounter system compatibility issues:

1. Try the minimum requirements first rather than recommended
2. Use cloud-based development environments when local resources are insufficient
3. Check the [troubleshooting guide](troubleshooting.md) for specific issues
4. Reach out to the community for assistance with system-specific issues