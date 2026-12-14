# lab-rpi5 — Raspberry Pi 5 + selectable desktop (Ansible)

Provisions a Raspberry Pi 5 with **GNOME** or **KDE Plasma** over SSH/Ansible, plus optional **Argon ONE V5** case software (fan, power button, OLED).

## Hardware bootstrap: SD card (Desktop) → internal NVMe

For a Pi 5 with an **internal NVMe SSD** (e.g. Argon ONE V5 NVMe), prepare storage in this order:

1. Flash a microSD card with **Raspberry Pi OS with Desktop** (not Lite) using [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. In Imager, enable SSH and set the lab user (`louise`) / password.
3. Boot from the SD card, then use the desktop tools (e.g. **Raspberry Pi Imager** or disk utilities) to flash the OS onto the **internal NVMe**.
4. Set firmware/boot order so the Pi boots from NVMe, shut down, remove the SD card if desired.
5. Boot from NVMe, confirm SSH, then run this Ansible playbook against the host.

Using **Desktop** on the SD card matters: you need a working GUI on the Pi to flash and verify the internal NVMe.

Once the Pi boots from NVMe, point this inventory at that host and run Ansible to install GNOME or Plasma and Argon ONE V5 support.

## Argon ONE V5 (fan, power button, OLED)

This lab assumes an [Argon ONE V5](https://wiki.argon40.com/en/Product_Guides/ONE_V5/ArgonONEV5) case. The playbook role `argon_one_v5` downloads and runs the official installer:

```text
https://download.argon40.com/argon1v5.sh
```

That installs fan control, the power button daemon, and OLED support ([OLED module guide](https://wiki.argon40.com/en/Product_Guides/ONE_V5/OLED)).

- Toggle with `argon_one_v5_enable: true|false` in `inventory/group_vars/rpi5/main.yml`
- After install / reboot, configure with `argon-config` or **Argon Configuration** on the desktop
- OLED uses the **first 8 GPIO pins** — do not stack a conflicting HAT on those pins

Manual equivalent (if you prefer not to use Ansible for this part):

```bash
curl -A 'Mozilla/5.0' https://download.argon40.com/argon1v5.sh | bash
sudo reboot
```

## Control machine prerequisites

- Ansible (`brew install ansible`)
- `sshpass` (password auth): `brew install hudochenkov/sshpass/sshpass`
- Collections: `ansible-galaxy collection install -r requirements.yml`

## SSH access (lab)

Auth is **username / password** (no SSH key):

| | |
|---|---|
| Host | `192.168.1.234` |
| User | `louise` |
| Password | set in `inventory/group_vars/rpi5/secrets.yml` (local file, not versioned) |

```bash
cp inventory/group_vars/rpi5/secrets.yml.example inventory/group_vars/rpi5/secrets.yml
# edit secrets.yml
```

## Lab user display name

In `inventory/group_vars/rpi5/main.yml`:

```yaml
lab_user: louise
lab_user_firstname: Louise
lab_user_lastname: ""          # optional
lab_user_displayname: "Louise" # or leave default: Firstname + Lastname
```

Ansible sets the GECOS comment and AccountsService `RealName` (GDM label).

## French locale and apps

Default locale is `fr_FR.UTF-8` with keyboard `fr`. The `common` role also installs French packs for:

- LibreOffice (`libreoffice-l10n-fr`, help, hyphenation, thesaurus)
- Thunderbird (`thunderbird-l10n-fr`)
- Chromium (`chromium-l10n`)
- Spellcheck (`hunspell-fr`, `aspell-fr`)

GNOME / system UI follow `LANG` after logout or reboot.

## Desktop choice

Variable `desktop_environment` in `inventory/group_vars/rpi5/main.yml`:

- `gnome` (default) — GNOME + GDM3 (GNOME 48 on Trixie), **Dash to Dock**, Extension Manager, Tweaks
- `plasma` — KDE Plasma + SDDM (Plasma 6 on Trixie)

```bash
# Connectivity check
ansible rpi5 -m ping

# Full install (desktop + Argon ONE V5 by default)
ansible-playbook playbooks/site.yml

# Plasma (override)
ansible-playbook playbooks/site.yml -e desktop_environment=plasma

# Skip Argon software
ansible-playbook playbooks/site.yml -e argon_one_v5_enable=false
```

Without automatic reboot:

```bash
ansible-playbook playbooks/site.yml -e reboot_after_install=false
```

On a host that already has Plasma, switching to GNOME installs GNOME and switches to GDM; Plasma may remain installed but is no longer the default display manager (no automatic purge).

## Layout

- `roles/common` — apt upgrade, base tools, NetworkManager, GPU/audio, shared office apps, lab user display name
- `roles/gnome` — `gnome-core`, GDM3, GNOME apps, Dash to Dock + Extension Manager
- `roles/kde_plasma` — `kde-plasma-desktop`, SDDM, KDE apps
- `roles/argon_one_v5` — official Argon ONE V5 script (fan / power / OLED)

On **Bookworm** → Plasma 5.27; on **Trixie** → Plasma 6 / GNOME 48.
