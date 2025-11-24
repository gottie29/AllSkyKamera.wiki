# Overview

AllSkyKamera is designed to run on **Raspberry Pi OS Bookworm**.

> ⚠️ Important: In the Raspberry Pi Imager, the default system is currently **Trixie**.  
> You must manually select **Raspberry Pi OS (Bookworm)** to ensure compatibility.

**Supported software interface:**

- Currently only the **Thomas Jacquin AllSky interface** is supported.  
  (Support for **INDI-Allsky** will follow later.)

**Recommended hardware:**

- Raspberry Pi 4 with **at least 4 GB RAM**
- **64 GB SD card** minimum (recommended: **128 GB**)

# Installation
To run an instance of **AllSkyKamera**, you need to perform the following actions:

Update your system

    sudo apt update && sudo apt upgrade -y

Install git

    sudo apt install -y git

Clone the **AllSkyKamera** git repository

    git clone https://github.com/gottie29/AllSkyKamera.git

Note: If git prompts for a password, use the following command instead.

    GIT_ASKPASS=false git clone https://github.com/gottie29/AllSkyKamera.git

Navigate to the **AllSkyKamera** sub-directory

    cd AllSkyKamera/

Run install.sh to install the **AllSkyKamera** system

    ./install.sh
