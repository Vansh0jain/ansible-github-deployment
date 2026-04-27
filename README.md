# Automated GitHub Repository Deployment Using Ansible on Linux

A beginner-friendly Ansible project that automates cloning a GitHub repository to a Linux machine using **Roles**, **Handlers**, **Collections**, **Pre Tasks**, **Post Tasks**, and **Tags**.

---

## 📁 Project Structure

```
ansible-github-deployment/
├── inventory.ini               # Target hosts
├── playbook.yml                # Main playbook (full flow)
├── setup.yml                   # Install required packages only
├── deploy.yml                  # Clone/update the GitHub repo only
├── verify.yml                  # Check if deployment was successful
├── cleanup.yml                 # Remove deployed files
├── requirements.yml            # Ansible collections required
├── group_vars/
│   └── webservers.yml          # Variables for webservers group
└── roles/
    └── website/
        ├── tasks/
        │   └── main.yml        # Main tasks (install, create folder, clone)
        ├── handlers/
        │   └── main.yml        # Handler (runs only when repo changes)
        └── vars/
            └── main.yml        # Repo URL and destination path
```

---

## 📋 Playbooks Explained

| Playbook | Purpose | When to use |
|---|---|---|
| `playbook.yml` | Full deployment (setup + deploy + verify) | Run everything at once |
| `setup.yml` | Install git and curl | First time setup only |
| `deploy.yml` | Clone or update the GitHub repo | When you want to deploy |
| `verify.yml` | Check if files are deployed correctly | After deployment |
| `cleanup.yml` | Remove the deployed folder | When you want to clean up |

---

## 🚀 How To Use

### 1. Install Ansible (on Linux)
```bash
sudo apt update
sudo apt install ansible git -y
```

### 2. Install required collections
```bash
ansible-galaxy collection install -r requirements.yml
```

### 3. Update your variables
Edit `roles/website/vars/main.yml`:
```yaml
repo_url: "https://github.com/github/training-kit.git"
dest_path: "/home/student/code/mysite"
```
Change `dest_path` to where you want the repo on your machine.

### 4. Run the full playbook
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass
```

---

## ▶️ Run Individual Playbooks

Install packages only:
```bash
ansible-playbook -i inventory.ini setup.yml --ask-become-pass
```

Clone the repo only:
```bash
ansible-playbook -i inventory.ini deploy.yml --ask-become-pass
```

Verify the deployment:
```bash
ansible-playbook -i inventory.ini verify.yml
```

Clean up deployed files:
```bash
ansible-playbook -i inventory.ini cleanup.yml --ask-become-pass
```

---

## 🏷️ Run Using Tags

Run only setup tasks:
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass --tags setup
```

Run only deploy tasks:
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass --tags deploy
```

Run only verify tasks:
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass --tags verify
```

---

## 🧩 Concepts Used

| Concept | Description |
|---|---|
| **Roles** | Organises tasks, handlers, and vars into a clean folder structure |
| **Handlers** | Runs only when notified — prints success message when repo changes |
| **Collections** | Uses `ansible.builtin` and `ansible.posix` official modules |
| **Pre Tasks** | Runs before the role — checks ping and prints start message |
| **Post Tasks** | Runs after the role — verifies deployment and prints finish message |
| **Tags** | Allows running specific parts of the playbook independently |
| **Vars** | Stores repo URL and destination path in one easy-to-edit place |
| **group_vars** | Variables automatically applied to all hosts in a group |

---

## 🖥️ Requirements

- Linux (Ubuntu/Debian recommended)
- Ansible 2.9+
- Git
- Internet connection

---

## 👤 Author

Made as a beginner Ansible automation project on Linux.
