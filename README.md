# My Fedora 

My custom ansible roles combined in one playbook for initial Desktop Fedora (Gnome) config, which fits my needs.

Currently supported Fedora version: **45 (Gnome)**

---

Things these roles do:
- change gnome icons, cursor
- configures gnome settings via dconf
- installs several gnome extensions
- `/etc/ssh_config`
- VSCode installation and `.json` config
- flatpak remote and installs several flatpaks
- syncthing installation
- git config in my home directory
- installs several rmp packages with dnf and deletes defaults that I don't need
- sets hostname
- updates whole system

---

Requirements:
- ansible

---

`myfedora45.yaml` combines all roles and tasks. To run it use this command:
```bash
ansible-playbook myfedora45.yaml -K
```

Or you can run only specific role:
```bash
ansible-playbook myfedora45.yaml -K --tags dnf
```
