# Server Maintenance Automation using Ansible

## Project Overview

This is a simple Ansible-only project created for server maintenance automation.

In this project, Ansible connects to a remote Linux server, performs pre-checks, restarts the server, waits for it to come online again, performs post-checks, checks SSH service status, and creates a restart report.

## Use Case

The use case of this project is server restart automation.

In real environments, servers may need to be restarted after updates, maintenance activity, or configuration changes. Instead of doing this manually, Ansible can automate the process.

## Tools Used

- WSL Ubuntu
- Ansible
- SSH
- Linux server / AWS EC2
- VS Code

## Files Used

```text
ansible-server-restart-project/
│
├── inventory.ini
├── restart-server.yml
├── restart-server-backup.yml
├── server_restart_report.txt
└── README.md