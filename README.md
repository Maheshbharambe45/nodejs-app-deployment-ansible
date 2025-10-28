Node.js Application Deployment with Ansible
Prerequisites

Before running this playbook, make sure you have:

1.AWS account <br>
2.Ubuntu EC2 instance 
 ![Website Screenshot](assets/Screenshot%202025-10-28%20095258.png)

3.Security group attached to the instance with the following inbound rules:<br>
4.SSH (port 22)<br>
5.HTTP (port 80) or your app port (e.g., 3000)<br>
security gropup inbound rules<br>
 ![Website Screenshot](assets/Screenshot%202025-10-28%20095332.png)

SSH key pair for accessing the instance:

```bash
ssh-keygen 
```

inventory file (inventory.ini) with your instance IP:

```bash
[web]
43.204.232.166
```

Copy your private key to the remote host:

```bash
ssh-copy-id -f -i ~/MY-KEY.pem ubuntu@43.204.232.166
```

Run the playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Output expected
![Website Screenshot](assets/Screenshot%202025-10-28%20100140.png)

Module explanation

```bash
Updating system – apt: Updates the system package cache.

Installing software – apt: Installs required packages.

Clone the repo – git: Clones or updates the project repository.

Run a command inside node-app folder – shell: Installs project dependencies.

Start application – shell: Runs the application in the background.
```

output

Access using public ip ---> 43.204.232.166:3000
 ![Website Screenshot](assets/Screenshot%202025-10-28%20095357.png)
