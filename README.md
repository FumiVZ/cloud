# Cloud-1 — Automated deployment of Inception

Déploiement **automatisé** d'un site WordPress (nginx + WordPress + MariaDB +
phpMyAdmin) sur une instance **Ubuntu 22.04**, via **Ansible** et **Docker Compose**.

> "There is no cloud, it's just someone else's computer."

## 🎯 Objectif

Reproduire le projet *Inception* (un WordPress dans des conteneurs Docker), mais
déployé sur un **vrai serveur cloud**, de façon **100 % automatisée**, **idempotente**
et **portable**.

## 🧱 Architecture (1 process = 1 conteneur)

| Conteneur   | Rôle                                      |
|-------------|-------------------------------------------|
| `nginx`     | Reverse proxy, TLS, routage par URL        |
| `wordpress` | Site WordPress (PHP-FPM)                   |
| `mariadb`   | Base de données SQL                        |
| `phpmyadmin`| Interface d'administration de la base      |

## 🛠️ Prérequis (machine de développement)

- Python 3 + venv
- Docker

### Installation de l'environnement

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

## ▶️ Déploiement

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml
```

## ✅ Tests (Molecule)

```bash
molecule test -s <scenario>
```

## 📚 Structure

- `roles/` : rôles Ansible (common, docker, tls, stack)
- `playbooks/` : playbook principal `site.yml`
- `inventory/` : liste des serveurs cibles
- `group_vars/` : variables centralisées

---

*Projet 42 — Cloud-1.*
