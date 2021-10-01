Ansible initially is a SCM(software configuration management) tool. 
It helps us to run some commands, install and configure software on hardware(any linux or windows machines or even some routers and switches and so on). 

Ansible has a lot of very good doc. 

Here is all ansible concepts and terminology: https://docs.ansible.com/ansible/latest/user_guide/basic_concepts.html#basic-concepts


You can use three different ways to run ansible:
- ad-hoc commands. It helps run any ansible tasks as oneliner. Usually used to run some command on a few remote nodes. 
- playbooks. It's a list of ansible tasks, which run one after one. It could be used for fast and simple configuration of nodes.
- playbooks with roles. Roles is like a package for tasks/files/templates/variabes/handlers. It's a way to simple share ansible code and organise common tasks in one package. For example, OpenVPN role is a role which stores all required tasks for install and configure OpenVPN server and agent, you just need to use this role in playbook and set required variables.
