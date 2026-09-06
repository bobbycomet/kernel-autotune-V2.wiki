# NVIDIA Desktop & Compositor Configuration

Kernel Autotune does **not** require any of the compositor-specific settings on this page.

These configurations are optional NVIDIA, Wayland, X11, and compositor tuning intended to improve **frame pacing, desktop responsiveness, power-state handling, and application compatibility**.

Use only the section that matches your desktop environment and display server.

Why aren't these settings automated?

These configurations are intentionally manual.

Kernel Autotune can detect your hardware and desktop environment, but automatically modifying global environment variables, compositor configuration, NVIDIA module parameters, initramfs configuration, or system services carries a higher risk of producing unintended behavior.

A configuration that improves one NVIDIA/desktop combination may cause problems on another because driver versions, display servers, GPUs, kernels, and compositor versions vary considerably.

Therefore, Kernel Autotune does not automatically apply these settings. This page provides tested configurations that users can review and apply themselves.

KWin is the primary tested configuration. Other compositor configurations are provided for users running those environments but should be treated as environment-specific recommendations rather than universal requirements.

> **Important:** Do not blindly apply every configuration on this page. NVIDIA settings can behave differently depending on your driver version, compositor, desktop environment, and whether you are running X11 or Wayland.

---

## Before You Begin

If you are unsure, determine which desktop environment and display server you are using.

You can check your current session with:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

Typical results:

| Desktop | Display Server |
|---|---|
| KDE Plasma | X11 or Wayland |
| GNOME | Wayland |
| Hyprland | Wayland |
| Sway | Wayland |
| Cinnamon | X11 |
| MATE | X11 |
| XFCE | X11 |

The configurations below are organized around those environments.

---

# KWin — KDE Plasma on X11

This configuration is **optional** and is not required for Kernel Autotune.

For KDE Plasma running KWin on X11, the following NVIDIA settings can be used to tune frame pacing and reduce buffering-related latency.

## `/etc/environment`

Open the environment configuration:

```bash
sudo nano /etc/environment
```

Add the following section at the bottom:

```ini
# KWin + NVIDIA X11 tuning
KWIN_TRIPLE_BUFFER=1
__GL_YIELD="USLEEP"
__GL_MAX_FRAMES_ALLOWED=1
```

Do **not** replace your existing `/etc/environment` file. Only add the settings shown above.

Your file may contain other variables already. The important part is that these entries are added as additional environment variables.

### Save in nano

1. Press **Ctrl + O** to write the file.
2. Press **Enter** to confirm `/etc/environment`.
3. Press **Ctrl + X** to exit.

---

# NVIDIA Power-Management Configuration

The following configuration is independent of the compositor.

It allows the NVIDIA driver to preserve video memory allocations across suspend/resume operations and specifies a location for temporary NVIDIA state.

Create:

```bash
sudo nano /etc/modprobe.d/nvidia-power-management.conf
```

Add:

```ini
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_TemporaryFilePath=/var/tmp
```

Save and exit nano.

### Enable NVIDIA power-management services

Enable the NVIDIA systemd services:

```bash
sudo systemctl enable nvidia-suspend.service
sudo systemctl enable nvidia-hibernate.service
sudo systemctl enable nvidia-resume.service
```

On Ubuntu, Debian, Pop!_OS, and Linux Mint, rebuild the initramfs:

```bash
sudo update-initramfs -u
```

Finally, reboot:

```bash
sudo reboot
```

> **Note:** These services and module parameters are for NVIDIA power-management behavior. They are not Kernel Autotune requirements.

---

# GNOME — Mutter on Wayland

GNOME uses Mutter and normally runs on Wayland on modern installations.

For Firefox and NVIDIA VA-API support, the following environment variables may be useful:

```ini
# Firefox + NVIDIA Wayland
NVD_BACKEND="direct"
MOZ_DISABLE_RDD_SANDBOX=1
LIBVA_DRIVER_NAME="nvidia"
```

### NVIDIA / Wayland compatibility

If your environment requires explicit NVIDIA Wayland configuration, these variables can also be used:

```ini
__GLX_VENDOR_LIBRARY_NAME="nvidia"
GBM_BACKEND="nvidia-drm"
```

### Optional cursor workaround

Some NVIDIA + Mutter configurations can experience cursor stuttering, flickering, or disappearing.

If that happens, try:

```ini
MUTTER_DEBUG_DISABLE_HW_CURSORS=1
```

Do **not** add this unless you actually experience hardware-cursor problems.

---

# Hyprland & Sway — wlroots-based Wayland

Hyprland and Sway should generally configure compositor-specific environment variables through the compositor configuration rather than globally through `/etc/environment`.

For NVIDIA Wayland systems, the following environment is commonly useful:

```ini
LIBVA_DRIVER_NAME=nvidia
__GLX_VENDOR_LIBRARY_NAME=nvidia
GBM_BACKEND=nvidia-drm
NVD_BACKEND=direct
XDG_SESSION_TYPE=wayland
ELECTRON_OZONE_PLATFORM_HINT=auto
MOZ_DISABLE_RDD_SANDBOX=1
```

## Hyprland

For Hyprland, place environment variables in `hyprland.conf`:

```ini
env = LIBVA_DRIVER_NAME,nvidia
env = __GLX_VENDOR_LIBRARY_NAME,nvidia
env = GBM_BACKEND,nvidia-drm
env = NVD_BACKEND,direct
env = XDG_SESSION_TYPE,wayland
env = ELECTRON_OZONE_PLATFORM_HINT,auto
env = MOZ_DISABLE_RDD_SANDBOX,1
```

This keeps compositor-specific configuration inside Hyprland rather than making it global for every application.

### Hardware cursors

Do **not** automatically use:

```ini
WLR_NO_HARDWARE_CURSORS=1
```

Modern NVIDIA/Wayland configurations generally should not need this as a blanket setting.

If you experience cursor problems, use Hyprland's cursor configuration instead:

```ini
cursor {
    no_hardware_cursors = true
}
```

Only enable this if hardware cursor issues are actually present.

---

# XFCE, MATE & Cinnamon — X11

For traditional X11 desktops such as XFCE, MATE, and Cinnamon, the following NVIDIA settings can be used for frame-pacing and latency tuning:

```ini
# NVIDIA X11 tuning
__GL_YIELD="USLEEP"
__GL_MAX_FRAMES_ALLOWED=1
```

`CUDA_DISABLE_PERF_BOOST` can be added when specifically needed:

```ini
CUDA_DISABLE_PERF_BOOST="1"
```

However, this is **optional** and should not be treated as a universal performance recommendation.

### Firefox VA-API

For Firefox video acceleration with NVIDIA:

```ini
MOZ_DISABLE_RDD_SANDBOX=1
LIBVA_DRIVER_NAME="nvidia"
```

Again, these are optional compatibility settings and are not required by Kernel Autotune.

---

# Universal NVIDIA Power Management

The following configuration can be used regardless of whether you use KDE, GNOME, Hyprland, Sway, Cinnamon, MATE, or XFCE.

## 1. Create the NVIDIA module configuration

```bash
sudo tee /etc/modprobe.d/nvidia-power-management.conf > /dev/null <<EOF
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_TemporaryFilePath=/var/tmp
EOF
```

## 2. Enable NVIDIA power-management services

```bash
sudo systemctl enable nvidia-suspend.service
sudo systemctl enable nvidia-hibernate.service
sudo systemctl enable nvidia-resume.service
```

## 3. Ubuntu / Debian / Pop!_OS / Linux Mint

Rebuild the initramfs:

```bash
sudo update-initramfs -u
```

## 4. Reboot

```bash
sudo reboot
```

---

# Recommended Configuration by Desktop

If you just want to know what applies to your system, use this table:

| Environment | Configuration |
|---|---|
| KDE Plasma X11 | KWin X11 tuning |
| KDE Plasma Wayland | NVIDIA Wayland configuration |
| GNOME Wayland | NVIDIA Wayland configuration |
| Hyprland | Hyprland `env` configuration |
| Sway | Sway environment configuration |
| Cinnamon X11 | NVIDIA X11 tuning |
| MATE X11 | NVIDIA X11 tuning |
| XFCE X11 | NVIDIA X11 tuning |

The **NVIDIA power-management configuration** can be used independently of these compositor-specific settings.

---

# `/etc/environment` Example

If you are using a desktop where global environment variables are appropriate, your configuration might contain entries similar to:

```ini
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"

NVD_BACKEND="egl"
MOZ_DISABLE_RDD_SANDBOX=1
LIBVA_DRIVER_NAME="nvidia"
CUDA_DISABLE_PERF_BOOST="1"

# KWin + NVIDIA X11 tuning
KWIN_TRIPLE_BUFFER=1
__GL_YIELD="USLEEP"
__GL_MAX_FRAMES_ALLOWED=1
```

> **Do not copy this entire block into `/etc/environment`.**
>
> Your existing `PATH` and other variables may be different. Add only the variables appropriate for your system.

---

# Troubleshooting

## The desktop became less smooth

Remove the optional compositor tuning variables and test again.

In particular, test these individually rather than enabling everything simultaneously:

```ini
KWIN_TRIPLE_BUFFER=1
__GL_YIELD="USLEEP"
__GL_MAX_FRAMES_ALLOWED=1
```

Different NVIDIA driver and compositor combinations can respond differently to these settings.

## Cursor problems on Wayland

Do not immediately disable hardware cursors globally.

First determine whether the problem is specific to your compositor. If necessary, use the compositor's native hardware-cursor option.

## Firefox video acceleration is not working

Verify:

```bash
echo "$LIBVA_DRIVER_NAME"
```

It should report:

```text
nvidia
```

Also verify that your NVIDIA driver is correctly installed and that the required VA-API components are available for your distribution.

## Suspend/resume causes NVIDIA problems

Verify the power-management services:

```bash
systemctl status nvidia-suspend.service
systemctl status nvidia-resume.service
systemctl status nvidia-hibernate.service
```

Also verify the module configuration:

```bash
cat /etc/modprobe.d/nvidia-power-management.conf
```

It should contain:

```ini
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_TemporaryFilePath=/var/tmp
```

---

# Important: What Kernel Autotune Actually Needs

**None of the compositor-specific configurations on this page are required for Kernel Autotune to function.**

Kernel Autotune can operate without:

- KWin tuning
- Mutter tuning
- Hyprland tuning
- Sway tuning
- Cinnamon/XFCE/MATE tuning
- Firefox VA-API environment variables
- Electron Wayland environment variables
- NVIDIA power-management overrides

These settings exist as **optional system integration and desktop-quality improvements**.

If your system is already working correctly, you do not need to apply them simply because Kernel Autotune is installed.

The best configuration is the smallest configuration that solves the problem you actually have.