# Execution Environment for Ansible.

# Ansible Execution Environment configuration.

## Functional Ansible Execution Environment definition file, to create a bare-bones container for running Ansible playbooks.

## To install Ansible on an AWS node follow the instructions here: https://github.com/aquistrepo95/aws_terraform_ansible_execution_environment_configuration

## Built with:
* Docker
* Ansible

## This section will describe: how to build the Execution Environment image on the already provisioned node.

* Activate the Python Venv
  ```
  $ source <venv name>/bin/activate
  ```
* Build Ansible Execution Environment
  ```
  $ ansible-builder build --tag start_ee
  ```
  NB: Add new collections to the requirements.yaml to use modules, plugins, Roles and playbooks related to those collections.
  NB: Add new packages to bindep.txt file to install new system packages.
  NB: Add new Python dependencies to requirements.txt file to install any Python files.

* Create and run playbooks. 
  
