# 🏠 Home Assistant Configuration

Welcome to my Home Assistant configuration repository.

This repository contains the configuration files, automations, scripts and customisations used by my [Home Assistant](https://www.home-assistant.io/) smart home installation.

## 📁 Repository Structure

```text
homeassistant-config/
│
├── nest_trv_heating.yaml # Config for my Nest to have it work with my TRVZBs
├── configuration.yaml    # Main Home Assistant configuration
├── automations.yaml      # Automations
├── powercalc.yaml        # My PowerCalc config
├── scripts.yaml          # Scripts
├── scenes.yaml           # Scenes
├── .gitignore            # Files excluded from Git
└── README.md             # This file
```

*The actual structure may differ depending on the installation.*

## 🎯 Repository Purpose

This repository is used to:

- Keep a version-controlled copy of my Home Assistant configuration.
- Track changes to automations, scripts and integrations.
- Maintain a history of configuration changes.
- Easily restore previous versions of configuration files.
- Keep configuration files backed up remotely using GitHub.

## 🔧 Git Commands

The following commands are used to manage this repository from Linux.

### Check for changes

```bash
git status
```

### View changes

```bash
git diff
```

### Add changes

```bash
git add .
```

### Commit changes

```bash
git commit -m "Describe your changes"
```

### Upload changes to GitHub

```bash
git push
```

### Download changes from GitHub

```bash
git pull
```

## 🔒 Security and Sensitive Information

This repository should never contain passwords, API keys, access tokens or other sensitive information.

The following files and directories are excluded using `.gitignore`:

- `secrets.yaml`
- `.storage/`
- Database files
- Log files
- Backup files
- Temporary and generated files

Sensitive configuration values should be stored separately using Home Assistant's `!secret` mechanism.

**Important:** A private GitHub repository is not a secure password manager. Credentials accidentally committed must be rotated, even if the files are subsequently deleted.

## 💾 Backup Strategy

GitHub provides version control and an off-device copy of tracked configuration files.

It does not replace full Home Assistant backups.

Regular full backups of the Home Assistant installation should be maintained separately.

## 📝 Maintenance

- Commit configuration changes regularly.
- Use meaningful commit messages.
- Check configuration before restarting Home Assistant.
- Review changes before pushing to GitHub.
- Keep credentials and sensitive data out of the repository.

---

**Platform:** [Home Assistant](https://www.home-assistant.io/)

**Version control:** Git

**Remote repository:** GitHub

*Personal smart home configuration repository.*
