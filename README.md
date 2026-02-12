# ansible-role-wazuh
An Ansible role that manages the installation and uninstallation lifecycle of Wazuh on Linux systems

# Installation
Before running the installation playbook, ensure that your Ansible inventory is properly configured in ```/etc/ansible/hosts```.

Update the playbook variables to match your environment:
- Set the source path to the Wazuh installer script on the Ansible control node.
- Adjust the destination path on the target server where the installer should be copied.
- Provide the appropriate relay IP address and password to connect to your Wazuh system.
- Once these values are configured, run the installation playbook to install the Wazuh agent on the target hosts.

# Uninstallation
The uninstallation playbook removes Wazuh from the target system by executing the vendor-provided uninstall script.

As long as Ansible can successfully connect to the target host, the uninstall process will run immediately.
No additional configuration is required, as the uninstall logic is straightforward.
