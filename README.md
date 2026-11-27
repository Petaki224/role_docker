# role_docker

Ansible role (lab 6 IaC): installeert Docker en Docker Compose op Ubuntu en start Docker.

```yaml
- hosts: all
  become: true
  roles:
    - petaki224.role_docker
```
