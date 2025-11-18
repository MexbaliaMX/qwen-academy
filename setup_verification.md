# Setup Verification for Qwen Academy

This document provides steps to verify that your development environment is properly set up for the Qwen Academy curriculum.

## Verification Checklist

### General Verification Steps

1. **Verify Git Installation**
   ```bash
   git --version
   # Should return version information (Git 2.20 or higher)
   ```

2. **Verify Internet Connectivity**
   - Access to GitHub repository
   - Access to cloud platforms (as required by your track)
   - Ability to install packages from package repositories

3. **Verify Text Editor/IDE**
   - Can open and edit text files
   - Appropriate extensions/plugins installed for your track

4. **Verify Web Browser**
   - Modern browser that supports web applications
   - JavaScript enabled
   - Ability to access cloud-based tools

### Track-Specific Verification

#### AI-Native Software Engineering Track
1. **Verify Python Installation**
   ```bash
   python --version
   # Should return Python 3.8 or higher
   ```

2. **Verify Package Management**
   ```bash
   pip --version
   # or if using conda
   conda --version
   ```

3. **Verify Jupyter Installation**
   ```bash
   jupyter --version
   # Should return version information
   ```

4. **Test Basic Python Environment**
   ```bash
   python -c "import pandas, numpy, matplotlib; print('AI track dependencies verified')"
   ```

#### Cloud & Reliability Engineering Track
1. **Verify Docker Installation**
   ```bash
   docker --version
   # Should return Docker version information
   ```

2. **Verify Container Runtime**
   ```bash
   docker run hello-world
   # Should run successfully with "Hello from Docker!" message
   ```

3. **Verify Cloud CLI Tools**
   ```bash
   # For AWS
   aws --version
   # For Azure
   az --version
   # For Google Cloud
   gcloud version
   ```

4. **Verify Kubernetes Tools (if applicable)**
   ```bash
   kubectl version --client
   # Should return client version information
   ```

#### IoT, Edge & Embedded Intelligence Track
1. **Verify Development Environment**
   ```bash
   # For Arduino
   arduino --verify examples/01.Basics/Blink/Blink.ino
   # For PlatformIO
   pio --version
   ```

2. **Verify Serial Communication**
   - Check device manager for connected boards
   - Verify appropriate drivers are installed

3. **Verify Hardware Connection**
   - Connect development board to computer
   - Verify board is detected by the system

#### SAP Cloud Engineering Track
1. **Verify SAP Business Application Studio Access**
   - Log into SAP BTP cockpit
   - Access SAP Business Application Studio
   - Verify account has appropriate permissions

2. **Verify Node.js Installation**
   ```bash
   node --version
   npm --version
   # Should both return version information
   ```

3. **Verify Java Installation (if applicable)**
   ```bash
   java -version
   javac -version
   # Should return Java version information
   ```

### Web-Based Tools Verification

For tracks that utilize web-based tools:
- SAP Business Application Studio
- Cloud-based IDEs
- Online development platforms
- Verify you can log in and access the required services

### Network Verification

1. **Verify External Access**
   - Access to GitHub repository
   - Access to package repositories (PyPI, npm, etc.)
   - Access to cloud platforms (AWS, Azure, GCP, SAP, etc.)

2. **Verify Required Ports**
   - Standard web ports (80, 443)
   - Development server ports (3000, 8080, etc.)
   - SSH port (22) if applicable

### Test Project Creation

Create a simple project to verify your setup:

**AI Track**:
```bash
mkdir qwen-test-ai
cd qwen-test-ai
python -c "print('AI setup verified')"
```

**Cloud Track**:
```bash
mkdir qwen-test-cloud
cd qwen-test-cloud
docker run --rm hello-world
```

**IoT Track**:
```bash
# Create and compile a simple "Blink" program for your development board
```

**SAP Track**:
```bash
# Access SAP Business Application Studio and create a simple CAP project
```

## Common Verification Issues and Solutions

### Git Verification Issues
- **Issue**: Git command not found
- **Solution**: Install Git from git-scm.com

### Python Verification Issues
- **Issue**: Wrong Python version
- **Solution**: Install Python 3.8+ from python.org

### Cloud Access Issues
- **Issue**: Cannot access cloud CLI tools
- **Solution**: Install appropriate CLI tools and configure credentials

### Hardware Detection Issues
- **Issue**: Development board not detected
- **Solution**: Install appropriate drivers and check USB connections

## Verification Report

After completing the verification steps, document:
- Which checks passed
- Which checks failed
- Any issues encountered
- Steps taken to resolve issues

## Getting Help

If verification fails:
1. Check the [troubleshooting guide](troubleshooting.md)
2. Search the [community forum](community_forum.md) for similar issues
3. Create an issue in the [issue tracker](issue_tracker.md)
4. Reach out during office hours for direct assistance

## Next Steps

Once verification is complete:
1. Choose your track
2. Begin with the prerequisite verification
3. Start with the first workshop in your chosen track
4. Update your verification status in your learning dashboard