# lab-rpi5 — Raspberry Pi 5 + bureau au choix (Ansible)

Provisionne un Raspberry Pi 5 (Raspberry Pi OS Lite) en bureau **GNOME** ou **KDE Plasma** via SSH/Ansible.

## Prérequis (machine de contrôle)

- Ansible (`brew install ansible`)
- `sshpass` (auth mot de passe) : `brew install hudochenkov/sshpass/sshpass`
- Collections : `ansible-galaxy collection install -r requirements.yml`

## Accès SSH (lab)

Auth **login / mot de passe** (pas de clé SSH) :

| | |
|---|---|
| Host | `192.168.1.234` |
| User | `louise` |
| Password | défini dans `inventory/group_vars/rpi5/secrets.yml` (fichier local, non versionné) |

```bash
cp inventory/group_vars/rpi5/secrets.yml.example inventory/group_vars/rpi5/secrets.yml
# éditer secrets.yml
```

## Choix du bureau

Variable `desktop_environment` dans `inventory/group_vars/rpi5/main.yml` :

- `gnome` (défaut) — GNOME + GDM3 (GNOME 48 sur Trixie)
- `plasma` — KDE Plasma + SDDM (Plasma 6 sur Trixie)

```bash
# Test de connexion
ansible rpi5 -m ping

# GNOME (valeur group_vars)
ansible-playbook playbooks/site.yml

# Plasma (surcharge)
ansible-playbook playbooks/site.yml -e desktop_environment=plasma
```

Sans redémarrage automatique :

```bash
ansible-playbook playbooks/site.yml -e reboot_after_install=false
```

Sur un Pi déjà en Plasma, un passage à GNOME installe GNOME et bascule GDM ; Plasma peut rester installé mais n’est plus le display manager par défaut (pas de purge automatique).

## Contenu

- `roles/common` — apt upgrade, outils de base, NetworkManager, GPU/audio, apps bureautiques partagées
- `roles/gnome` — `gnome-core`, GDM3, apps GNOME
- `roles/kde_plasma` — `kde-plasma-desktop`, SDDM, apps KDE

Sur **Bookworm** → Plasma 5.27 ; sur **Trixie** → Plasma 6 / GNOME 48.
