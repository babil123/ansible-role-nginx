# Ansible Role: Nginx

This Ansible role installs and configures **Nginx** on a Linux server.  
It ensures the Nginx package is present, the service is running, and enabled on boot.

---

## 🧩 Role Structure

nginx/
├── defaults/ # Default variables for the role
├── files/ # Files to be copied to the target machine
├── handlers/ # Restart/reload service triggers
├── meta/ # Role metadata (author info, dependencies)
├── tasks/ # Main list of tasks (where the installation happens)
├── templates/ # Jinja2 templates for configuration files
├── tests/ # Test playbook for role validation
└── vars/ # Additional variable


---

## ⚙️ Requirements

- Supported OS: Amazon Linux, CentOS, Ubuntu, or Debian  
- Ansible version: 2.9+  
- Root or sudo privileges on the target machine  

---

## 🚀 Role Variables

Currently, no custom variables are required.  
You can extend the role later to include:
```yaml
nginx_port: 80
nginx_service_name: nginx

---
- name: Install and Start Nginx using Role
  hosts: all
  become: yes
  roles:
    - nginx

[web]
localhost ansible_connection=local


ansible-playbook -i inventory.yml test.yml


🧰 Author

Babil Babu
GitHub: babil123

📄 License

MIT License


---

