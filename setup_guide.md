# Setup Guide for Qwen Academy

This guide will help you set up your development environment to participate in the Qwen Academy curriculum.

## System Requirements

### Basic Requirements
- 64-bit operating system (Windows 10+, macOS 10.14+, or Linux)
- 8GB RAM minimum (16GB recommended)
- 50GB free disk space minimum
- Stable internet connection

### Development Environment
- Git version control system
- Modern web browser (Chrome, Firefox, Safari, or Edge)
- Code editor (VS Code recommended)
- Terminal/shell access

## Track-Specific Setup

### AI-Native Software Engineering Track
1. Install Python 3.8 or higher
   - Download from [python.org](https://www.python.org/downloads/)
   - Verify installation: `python --version`

2. Set up package management
   - Install pip (usually included with Python)
   - Install Conda for environment management (optional but recommended)

3. Install development tools
   ```bash
   pip install jupyter notebook pandas numpy matplotlib
   ```

4. Set up AI coding assistant (GitHub Copilot, CodeWhisperer, etc.)

### Cloud & Reliability Engineering Track
1. Set up cloud platform account
   - AWS, Azure, or GCP (free tier accounts are sufficient for most workshops)
   - Install cloud CLI tools for your chosen platform

2. Install containerization tools
   - Docker Desktop ([docker.com](https://www.docker.com/))
   - Verify installation: `docker --version`

3. Install Infrastructure as Code tools
   - Terraform ([terraform.io](https://www.terraform.io/))
   - Ansible ([ansible.com](https://www.ansible.com/))

### IoT, Edge & Embedded Intelligence Track
1. Install Arduino IDE or PlatformIO
   - Arduino IDE: [arduino.cc](https://www.arduino.cc/en/software)
   - PlatformIO: [platformio.org](https://platformio.org/)

2. Install ESP-IDF for ESP32 development (if needed)
   - Follow installation guide at [espressif.github.io/esp-idf](https://espressif.github.io/esp-idf/)

3. Install hardware debugging tools
   - USB drivers for your development boards
   - Serial communication tools

### SAP Cloud Engineering Track
1. Set up SAP BTP free tier account
   - Register at [developers.sap.com](https://developers.sap.com/)

2. Install SAP development tools
   - SAP Business Application Studio
   - SAP Cloud SDK
   - SAP Fiori tools

3. Install required runtimes
   - Node.js 14+ for CAP development
   - Java Development Kit 11+ for Java CAP implementation

## Common Development Tools

### Version Control
```bash
# Install Git
# Windows: Download from git-scm.com
# macOS: Install Xcode command line tools with `xcode-select --install`
# Linux: Install via package manager (apt, yum, etc.)

git --version
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Code Editor Setup
For VS Code, recommended extensions include:
- Python extension pack
- Docker extension
- GitLens
- SAP CAP Tools
- Markdown All in One

### CLI Tools
```bash
# Install Node.js and npm (for web development and SAP CAP)
# Download from nodejs.org

node --version
npm --version

# Install common command line tools
# jq for JSON processing
# httpie for HTTP requests (alternative to curl)
```

## Environment Verification

After setup, verify your environment with these commands:
```bash
git --version
python --version  # If AI track installed
node --version    # If SAP track installed
docker --version  # If Cloud track installed
```

## Troubleshooting

### Environment Issues
- If Python packages fail to install, try using a virtual environment:
  ```bash
  python -m venv venv
  source venv/bin/activate  # On Windows: venv\Scripts\activate
  pip install package-name
  ```

### Permission Issues
- On Linux/macOS, you may need to use `sudo` for system-wide installations
- On Windows, run command prompt as administrator for system installations

### Network Issues
- If downloads are slow, check your internet connection
- Some enterprise networks may require proxy configuration
- Ensure ports 80, 443, and 8080 are not blocked

## Getting Started

1. Clone the Qwen Academy repository:
   ```bash
   git clone https://github.com/MexbaliaMX/qwen-academy.git
   cd qwen-academy
   ```

2. Verify your setup against the prerequisites for your chosen track

3. Begin with the first workshop in your selected track

For questions about setup, visit our [community forum](community_forum.md) or check the [FAQ](faq.md).