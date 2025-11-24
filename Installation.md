# Overview

AllSkyKamera is designed to run on **Raspberry Pi OS Bookworm**.

> Important: In the Raspberry Pi Imager the current default is **Trixie**.  
> You must manually select **Raspberry Pi OS (Bookworm)** when flashing the SD card.

**Recommended hardware:**

- Raspberry Pi 4 with **at least 4 GB RAM**
- **64 GB SD card** minimum (better: **128 GB** for long-term operation)

# Installation
To run an instance of **AllSkyKamera**, you need to perform the following actions:

Install git

    sudo apt-get install git

Clone the **AllSkyKamera** git repository

    git clone https://github.com/gottie29/AllSkyKamera.git

Note: If git prompts for a password, use the following command instead.

    GIT_ASKPASS=false git clone https://github.com/gottie29/AllSkyKamera.git

Navigate to the **AllSkyKamera** sub-directory

    cd AllSkyKamera/

Run install.sh to install the **AllSkyKamera** system

    ./install.sh