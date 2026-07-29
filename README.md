# Ubuntu Wireless Display Guide

A complete step-by-step guide to configure **Ubuntu 22.04 LTS** for:

- NVIDIA RTX GPU Driver (Open Kernel Modules)
- PRIME Hybrid Graphics
- PipeWire Screen Sharing
- Wayland Portal Configuration
- Weylus Wireless Display Streaming
- Mobile / Tablet Screen Mirroring

---

# Tested Environment

| Component | Version |
|-----------|---------|
| OS | Ubuntu 22.04 LTS |
| Desktop | GNOME 42 (Wayland) |
| GPU | NVIDIA GeForce RTX 5060 Laptop |
| Driver | 595-open |
| PipeWire | Enabled |
| Weylus | 0.11.4 |

---

# Features

- NVIDIA Open Driver Installation
- PRIME Hybrid Graphics
- Wayland Screen Sharing
- PipeWire Configuration
- Weylus Setup
- Mobile Browser Streaming
- Qt GPU Acceleration
- Troubleshooting

---

# Step 1 : Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

---

# Step 2 : Check Recommended NVIDIA Driver

```bash
ubuntu-drivers devices
```

Expected output:

```
driver : nvidia-driver-595-open (recommended)
```

Important: If Secure Boot is enabled, Ubuntu may ask you to enroll a Machine Owner Key (MOK) during NVIDIA driver installation. For development systems, it is recommended to disable Secure Boot in the BIOS before installing the NVIDIA driver to simplify the installation.

Install recommended driver:

```bash
sudo apt install nvidia-driver-595-open
sudo reboot
```

---

# Step 3 : Verify NVIDIA Installation

```bash
nvidia-smi
```

Expected output:

```
Driver Version: 595.xx

GPU:
NVIDIA GeForce RTX 5060 Laptop GPU
```

---

# Step 4 : Verify PRIME Mode

```bash
sudo prime-select query
```

Expected:

```
on-demand
```

---

# Step 5 : Verify Intel Renderer

### Install OpenGL Utilities

Install `mesa-utils` to use `glxinfo`:

```bash
sudo apt install mesa-utils
```

```bash
glxinfo | grep "OpenGL renderer"
```

Expected:

```
Mesa Intel Graphics
```

---

# Step 6 : Verify NVIDIA Renderer

```bash
__NV_PRIME_RENDER_OFFLOAD=1 \
__GLX_VENDOR_LIBRARY_NAME=nvidia \
glxinfo | grep "OpenGL renderer"
```

Expected:

```
NVIDIA GeForce RTX 5060 Laptop GPU
```

---

# Step 7 : Install Weylus

Download the latest `.deb` package from the official GitHub releases:

https://github.com/H-M-H/Weylus/releases

Install it:

```bash
sudo apt install ./Weylus-*.deb
```

Launch:

```bash
weylus
```
<img src="https://github.com/ksec-robo/Ubuntu-Wireless-Display-Guide/blob/main/images/launch_weylus.png" width="648" height="504">

---

# Step 8 : Install Required Wayland Portal Packages

Without these packages, Weylus cannot capture the screen on Wayland.

```bash
sudo apt install \
xdg-desktop-portal \
xdg-desktop-portal-gnome
```

Reboot the system.

```bash
sudo reboot
```

---

# Step 9 : Verify Portal Services

```bash
systemctl --user status xdg-desktop-portal
```

Expected:

```
Active: active (running)
```

Verify GNOME Portal:

```bash
systemctl --user status xdg-desktop-portal-gnome
```

Expected:

```
Active: active (running)
```

---

# Step 10 : Verify PipeWire

```bash
systemctl --user status pipewire
```

Expected:

```
Active: active (running)
```

Verify Media Session:

```bash
systemctl --user status pipewire-media-session
```

Expected:

```
Active: active (running)
```

---

# Step 11 : Launch Weylus

```bash
weylus
```

<img src="https://github.com/ksec-robo/Ubuntu-Wireless-Display-Guide/blob/main/images/start_weylus.png" width="648" height="504">

Configure:

- Enable **Wayland / PipeWire Support**
- Leave **VAAPI** disabled
- Leave **NVENC** disabled

Click **Start**.

---


# Connect Mobile / Tablet acting as Display 

Find your laptop IP address:

```bash
hostname -I
```
or in Weylus application window you can see IP address with port on which streaming can be viewed

Example:

```
192.168.1.40
```

Open browser on phone/tablet, enter IP with suitable port:

```
http://192.168.1.40:1701
```

when you hit enter, you will be asked to select option for sharing type Entire Screen on Single Window

<img src="https://github.com/ksec-robo/Ubuntu-Wireless-Display-Guide/blob/main/images/screen_view_options.png" width="648" height="504">

<img src="https://github.com/ksec-robo/Ubuntu-Wireless-Display-Guide/blob/main/images/browser_setting.jpeg" width="" height="">
Since, we have to not enable input so unchecked all input options in browser for display view when you get pop for input issue ->

  - Enable Mouse
  - Enable Stylus
  - Enable Touch
  - Enable uinput

Make sure to select Pipewire Desktop, to view in Mobile/tablet or any other system browser.


---

# Verify Streaming

You should now see:

- Ubuntu Desktop
- Live Screen Updates
- FPS Counter
- Mobile Browser Connected

---

# Optional : Remote Input

If you only need **screen mirroring**, you can safely ignore:

```
ERROR Failed to create uinput device
```

This only affects:

- Mouse
- Keyboard
- Touch
- Stylus

Video streaming continues to work normally.

---

<!--
# Qt Creator (Optional)

Run Qt applications using NVIDIA GPU:

```bash
__NV_PRIME_RENDER_OFFLOAD=1 \
__GLX_VENDOR_LIBRARY_NAME=nvidia \
./YourApplication
```

Or configure these environment variables inside Qt Creator:

```
__NV_PRIME_RENDER_OFFLOAD=1
__GLX_VENDOR_LIBRARY_NAME=nvidia
```

---
-->

# Verification Checklist

Run the following commands:

```bash
nvidia-smi

sudo prime-select query

glxinfo | grep "OpenGL renderer"

__NV_PRIME_RENDER_OFFLOAD=1 \
__GLX_VENDOR_LIBRARY_NAME=nvidia \
glxinfo | grep "OpenGL renderer"

systemctl --user status pipewire

systemctl --user status xdg-desktop-portal

systemctl --user status xdg-desktop-portal-gnome

hostname -I
```

---

# Troubleshooting

## NVIDIA Driver Not Detected

Check:

```bash
ubuntu-drivers devices
```

Install the recommended **Open Driver**.

```bash
sudo apt install nvidia-driver-595-open
```

---

## Blank Screen in Weylus

Install the missing portal packages.

```bash
sudo apt install \
xdg-desktop-portal \
xdg-desktop-portal-gnome
```

Restart the system.

---

## Verify PipeWire

```bash
systemctl --user status pipewire
```

Must show:

```
Active: active (running)
```

---

## Verify Portal

```bash
systemctl --user status xdg-desktop-portal
```

Must show:

```
Active: active (running)
```

---

## Screen Sharing Dialog Does Not Appear

Verify:

- PipeWire
- xdg-desktop-portal
- xdg-desktop-portal-gnome

are all running.

---

# Known Limitation

This guide provides **wireless screen mirroring** using Weylus.

It **does not create a true extended desktop** (SpaceDesk-style second monitor) on Ubuntu 22.04 GNOME Wayland.

Support for a virtual second monitor will be documented in a future guide.

---

# License

MIT License

---

# Acknowledgements

- Ubuntu
- GNOME
- PipeWire
- Weylus
- NVIDIA
