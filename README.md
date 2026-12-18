# RHEL Kernel Version Check

This Ansible playbook reports the running kernel version on RHEL 8 and RHEL 9 hosts.

## Run

Update `inventory.ini` with the actual hostnames or IP addresses, configure SSH access, and run:

```bash
ansible-playbook -i inventory.ini check_kernel.yml
```

The playbook verifies that each host runs Red Hat Enterprise Linux 8 or 9 before reporting `uname -r`.
