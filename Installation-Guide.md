# Installation Guide

## System Requirements

### Minimum Requirements
- Windows 10/11 (64-bit)
- 2 GB RAM
- 500 MB available disk space
- Microphone and speakers (for voice features)

### Recommended Requirements
- Windows 11 Pro
- 4 GB RAM or more
- 1 GB available disk space
- Good quality microphone and speakers

## Installation Methods

### Option 1: Windows Installer (Recommended)

1. Download the latest `.msi` file from [Releases](https://github.com/YOUR_USERNAME/windows-ai-assistant/releases)
2. Double-click the downloaded file
3. Follow the installation wizard
4. Launch the application from Start Menu

### Option 2: Portable Version

1. Download the portable zip file
2. Extract to desired location
3. Run `WindowsAIAssistant.exe`

### Option 3: Docker Installation

```bash
# Pull the latest image
docker pull YOUR_USERNAME/windows-ai-assistant:latest

# Run the container
docker run -d -p 8000:8000 --name ai-assistant YOUR_USERNAME/windows-ai-assistant:latest
