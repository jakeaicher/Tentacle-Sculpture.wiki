To get started with Biome, you need to set up your computer. Our current computer is a Rockpi 5B running Armbian XFCE (latest). GNOME will also work, and may be preferred due to its better user experience, but we have tested the majority of our software on the XFCE spin. Follow these steps to ensure that your computer is configured correctly:

1. To begin, install Miniconda from https://docs.conda.io/en/latest/miniconda.html. Since the Rockpi has an arm chip, you'll want to download "Miniconda3 Linux-aarch64 64-bit."
2. Create a new environment named 'tentacle' with Python version 3.7 by running the following command in your terminal: `conda create -n "tentacle" python=3.7`.
3. To ensure proper functionality and isolate the packages from the rest of the system, install the required packages using pip within the "tentacle" conda environment:
    - Mediapipe as `mediapipe` (OpenCV is a dependency and will be installed automatically with Mediapipe)
    - SMbus as `smbus`
    - Python Periphery as `python-periphery`
4. Downgrade protobufs with pip using `pip install -v "protobuf<3.20"`.
5. Add your user to the i2c group with `sudo usermod -a -G i2c user` (this change will require you to log out of your user account before it takes effect).
6. Activate i2c in `armbian-config`.
7. Connect your Arduino to the blue SDA and SCL pins for bus0.
8. Install the Python extension for Codium. If you don't need Jupyter Notebooks, you can disable after the installation.
9. For WiFi, run the following command in your terminal: `sudo wget -P /lib/firmware https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/iwlwifi-ty-a0-gf-a0-59.ucode`
10. To set the correct time, complete the following steps:
    - Add your device's hardware address to SCAD Clearpass.
    - Connect to the UX network.
    - Add the NIST timeserver to `/etc/chrony/chrony.conf` in the following format: `pool time.nist.gov iburst maxsources 2`.
    - Restart Chrony by running the following command in your terminal: `systemctl restart chrony`.

We hope you find this documentation useful as you explore the world of Biome! If you have any questions or feedback, please don't hesitate to reach out to our team.