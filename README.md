# 🔧 Dotfiles

> Mes fichiers de configuration pour un environnement de développement optimisé sur macOS et Linux

[![macOS](https://img.shields.io/badge/macOS-000000?style=flat&logo=apple&logoColor=white)](https://www.apple.com/macos/)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)](https://www.linux.org/)
[![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red.svg)](https://github.com/xaviergregor/dotfiles)

## 📖 À propos

Ce dépôt contient l'ensemble de mes fichiers de configuration (dotfiles) pour créer un environnement de développement cohérent et reproductible sur plusieurs machines. Que vous configuriez un nouveau Mac ou une distribution Linux, ces dotfiles vous permettent d'être opérationnel en quelques commandes.

## ✨ Fonctionnalités

- 🍎 **Compatible macOS** — Configuration complète avec Homebrew, Brewfile et préférences système
- 🐧 **Compatible Linux** — Fonctionne sur Debian, Ubuntu et Fedora (avec support Ghostty)
- 🔄 **sysupdate** — Script de mises à jour et de montées de version majeures pour Debian, Ubuntu et Fedora
- 👻 **Ghostty** — Configuration terminal liée symboliquement sur macOS et Linux
- 🐚 **Oh My Zsh** — Shell configuré avec syntax highlighting, autosuggestions et completions
- ⚡ **vim-plug** — Gestionnaire de plugins Vim prêt à l'emploi
- 🖥️ **Tmux** — Configuration liée avec TPM (Tmux Plugin Manager)
- 📦 **Brewfile** — Gestion déclarative des dépendances macOS via `brew bundle`
- 🔗 **Liens symboliques** — Tous les fichiers de config sont liés depuis le dépôt vers `$HOME`
- 🐚 **Un seul `.zshrc`** — commun macOS / Linux, les différences sont gérées via `$OSTYPE`

## 🚀 Installation rapide

### Prérequis

- Git installé sur votre système
- Make (généralement préinstallé sur macOS et Linux)
- Homebrew (macOS uniquement — voir `make brew`)

### Cloner le dépôt

```bash
git clone https://github.com/xaviergregor/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

---

## 📋 Commandes disponibles

À lancer depuis `~/dotfiles`. Chaque commande peut être relancée sans risque.

| Commande | Description |
|---|---|
| `make apt` | Paquets système Debian / Ubuntu : `grc`, `bat`, `zsh`, `htop`, `golang`, `curl`, `vim`, `tmux`, `gcc`, `g++`, `ranger`, `fzf` (+ `eza` s'il existe dans les dépôts, `ghostty` sous Ubuntu uniquement) |
| `make dnf` | Paquets système Fedora : mêmes outils (`vim-enhanced`, `gcc-c++`, `eza` inclus) + `ghostty` via un dépôt COPR non officiel |
| `make sysupdate` | Installe le script `scripts/sysupdate.sh` dans `/usr/local/sbin/sysupdate` (Linux uniquement, ignoré sur macOS) |
| `make brew` | Installe Homebrew (macOS) |
| `make brew-install` | Installe les paquets du `Brewfile` (macOS) |
| `make shell` | Installe Oh My Zsh |
| `make zsh-plugins` | Installe zsh-syntax-highlighting, zsh-completions et zsh-autosuggestions |
| `make vim` | Installe vim-plug |
| `make tmux` | Installe TPM (Tmux Plugin Manager) |
| `make link` | Crée les liens symboliques (tableau ci-dessous) |
| `make prefs-mac` | Préférences système macOS, à lancer **sans** sudo. Crée `scripts/local.env` en posant les questions s'il manque |

Pour le Brewfile : `brew bundle check` vérifie ce qui manque, `brew bundle cleanup` liste ce qui n'y est plus.

### Fichiers liés (`make link`)

| Source (dépôt) | Destination |
|---|---|
| `.zshrc` | `~/.zshrc` |
| `.vimrc` | `~/.vimrc` |
| `.tmux.conf` | `~/.tmux.conf` |
| `config/htop/htoprc` | `~/.config/htop/htoprc` |
| `config/ghostty/config` | `~/.config/ghostty/config` |

---

## 🍎 Installation complète macOS

```bash
make brew
make brew-install
make shell          # remplace ~/.zshrc (sauvegardé en ~/.zshrc.pre-oh-my-zsh)
make zsh-plugins
make vim
make tmux
make link           # après make shell, pour remettre le .zshrc du dépôt
make prefs-mac      # optionnel
```

## 🐧 Installation complète Linux

```bash
make apt            # Debian / Ubuntu — ou : make dnf sur Fedora
make sysupdate
make shell
make zsh-plugins
make vim
make tmux
make link
```

Ensuite : `:PlugInstall` dans vim, `prefix + I` dans tmux.

---

## 🔄 sysupdate

Script de maintenance pour Debian, Ubuntu et Fedora, installé par `make sysupdate` dans `/usr/local/sbin/sysupdate`. Il doit être lancé avec `sudo`.

| Commande | Description |
|---|---|
| `sudo sysupdate` | Menu interactif |
| `sudo sysupdate -u` | Mises à jour courantes (APT ou DNF, Snap, Flatpak) |
| `sudo sysupdate -u -y` | Mises à jour courantes sans question, utilisable en cron |
| `sudo sysupdate -s` | État du système : paquets en attente, sécurité, noyau, espace disque, redémarrage requis |
| `sudo sysupdate -m` | Montée de version majeure (indisponible en mode `-y`) |

**Mises à jour courantes** — vérifie l'espace disque et l'état de dpkg, liste les paquets à mettre à jour (dont les mises à jour de sécurité), prévient si `full-upgrade` doit supprimer des paquets, nettoie les paquets orphelins, les anciennes révisions Snap et les runtimes Flatpak inutilisés, puis indique si un redémarrage est nécessaire. En mode `-y`, needrestart redémarre automatiquement les services concernés.

**Montées de version majeures** — Ubuntu via `do-release-upgrade`, Debian par bascule des sources APT (dépôts tiers désactivés pendant l'opération, restauration en cas d'échec), Fedora via `dnf system-upgrade`. Le script exige d'avoir un snapshot ou une sauvegarde, sauvegarde `/etc` et la liste des paquets dans `/var/backups/sysupdate`, et déconseille de lancer l'opération en SSH hors `tmux` ou `screen`.

Toute l'activité est journalisée dans `/var/log/sysupdate.log` (rotation mensuelle, 12 mois conservés).

### Alias (`.zshrc`, Linux uniquement)

Définis seulement si le script est installé :

| Alias | Commande |
|---|---|
| `sysupdate` | `sudo sysupdate` (menu) |
| `maj` | `sudo sysupdate -u` |
| `majy` | `sudo sysupdate -u -y` |
| `majstat` | `sudo sysupdate -s` |
| `majversion` | `sudo sysupdate -m` |

---

## 🤝 Contribution

Les suggestions et améliorations sont les bienvenues ! N'hésitez pas à :

- 🐛 Signaler des bugs
- 💡 Proposer de nouvelles fonctionnalités
- 🔀 Soumettre des pull requests

## 📝 Licence

Ce projet est sous licence MIT — voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 🙏 Remerciements

Inspiré par la communauté [dotfiles](https://dotfiles.github.io/) et les nombreux développeurs qui partagent leurs configurations.

---

<div align="center">

Fait avec ❤️ par Xavier Gregor

</div>
