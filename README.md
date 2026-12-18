Demo Project 1

# Install Jenkins on AWS EC2

## Table of Contents
- [Project Description](#project-description)
- [Technology Used](#technology-used)
- [Project Architecture](#project-architecture)
- [Steps](#steps)
- [Conclusion](#conclusion)

---

## Project Description
This project demonstrates how to provision an Amazon Linux server on AWS EC2, configure swap memory to prevent crashes on free-tier instances, and deploy a persistent Jenkins CI/CD server inside official Jenkins LTS Docker image. By installing the Docker CLI inside the Jenkins image and mounting the host's Docker socket, Jenkins pipelines can build and push Docker images directly on the EC2 host.

---

## Technology Used
- **Cloud Provider:** AWS (EC2 - Amazon Linux)
- **Containerization:** Docker & Official Jenkins LTS Image
- **CI/CD Automation:** Jenkins (LTS)
- **System Optimization:** Linux Swap Memory (2GB)

---

## Project Architecture

```
Browser (port 8080)
       │
       ▼
AWS EC2 (Amazon Linux)
  ├── Firewall: ports 22, 8080, 50000 open
  └── Docker Engine
        └── Jenkins Container
              ├── Port 8080  ← Jenkins UI
              ├── Port 50000 ← Jenkins Agents
              └── Volume: jenkins_home → /var/jenkins_home
```

## Steps


1. Create and Connect to the EC2 Server

(1) Launch an Amazon Linux EC2 instance (e.g., t3.micro) in the AWS Console.
- OS Image (**AMI**): Amazon Linux **2023**
- Instance Type: t2.micro or t3.micro
- Key Pair: Create or select your .pem key pair so you can **SSH** in.
- Network / Security Group Inbound Rules: Allow inbound traffic on ports 22 (SSH), 8080 (Jenkins UI), and 50000 (Jenkins agents).
- **SSH** (Port 22) – Source: My IP
- Custom **TCP** (Port **8080**) – Source: Anywhere (0.0.0.0/0)
- Custom **TCP** (Port **50000**) – Source: Anywhere (0.0.0.0/0)

![EC2](screenshots/2.1.EC2.png)

(2) Connect to the server via terminal using your key pair:
```sh
ssh -i /path/to/your-key.pem ec2-user@<EC2_PUBLIC_IP>
```
- ssh -i /path/to/your-key.pem: Authenticates the SSH session using your private key file.
- `ec2-user@<EC2_PUBLIC_IP>`: Logs into the EC2 instance as the default Amazon Linux user (ec2-user).

2. Add 2GB Swap Space

An AWS t3.micro instance only includes 1 GB of physical RAM, which can easily fill up during simultaneous Jenkins, npm, and Docker build processes. Adding 2 GB of swap space uses disk storage as overflow memory, preventing Out-Of-Memory (OOM) crashes and server freezes.
```sh
sudo dd if=/dev/zero of=/swapfile bs=128M count=16
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab
```
- sudo dd if=/dev/zero of=/swapfile bs=**128M** count=16: Allocates a 2 GB file (**128MB** × 16) on the disk to be used as swap memory.
- sudo chmod **600** /swapfile: Restricts read/write permissions to root only for security.
- sudo mkswap /swapfile: Formats the file as a Linux swap area.
- sudo swapon /swapfile: Activates the swap file immediately.
- echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab: Ensures the swap space remains active automatically after an **EC2** reboot.

Verify the swap space is active:
```sh
free -h
```
- free -h: Displays available system RAM and active swap memory in human-readable format.

3. Install and Configure Docker

Update system packages, install Docker, and enable the service:
```sh
sudo yum update -y && sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
```
- sudo yum update -y && sudo yum install docker -y: Updates installed packages and installs Docker (-y auto-confirms prompts).
- sudo systemctl start docker: Starts the Docker daemon immediately.
- sudo systemctl enable docker: Configures Docker to start automatically on system boot.
- sudo usermod -aG docker ec2-user: Adds ec2-user to the docker group to run Docker commands without sudo (log out and back in for this to take effect).

4. Run Jenkins with Docker Socket Access and install Docker CLI

Security Note: Mounting /var/run/docker.sock gives the Jenkins container extensive control over the EC2 host's Docker daemon. Only run trusted Jenkins workloads on this instance. Find the host's Docker group ID (typically 993 on Amazon Linux) and launch the container:
```sh
DOCKER_GID=$(stat -c '%g' /var/run/docker.sock)

docker run -d \
  --name jenkins \
  --group-add $DOCKER_GID \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --restart unless-stopped \
jenkins/jenkins:lts
```

- DOCKER_GID=$(stat -c '%g' /var/run/docker.sock): Dynamically retrieves the exact group ID of the host's Docker socket (e.g., 993).
- --group-add $DOCKER_GID: Grants the jenkins user inside the container permission to communicate with the host's Docker socket.
- -p 8080:8080 & -p 50000:50000: Maps ports for the Jenkins web dashboard and build agents.
- -v jenkins_home:/var/jenkins_home: Mounts a named volume to persist Jenkins data.
- -v /var/run/docker.sock:/var/run/docker.sock: Shares the host's Docker daemon with the container so Jenkins can build/run Docker containers.
- --restart unless-stopped: Automatically restarts Jenkins whenever you stop and start your EC2 instance.

Install Docker CLI.
```sh
docker exec -u 0 jenkins apt-get update && docker exec -u 0 jenkins apt-get install -y docker.io
```

![Jenkins Container](screenshots/2.2.JenkinsServer.png)

5. Verify Permissions & Docker Communication

Confirm the jenkins user inherited the Docker group ID and can communicate with the host's Docker engine:
```sh
docker exec jenkins id
```
- docker exec jenkins id: Verifies the container user's groups (expected output includes groups=1000(jenkins),993).
```sh
docker exec jenkins docker version
```
- docker exec jenkins docker version: Confirms both Client (inside Jenkins) and Server (on EC2 host) Docker versions are communicating properly.

6. Initialize Jenkins

(1) Open a browser and navigate to `http://<EC2_PUBLIC_IP>:8080`.
(2) Retrieve the initial unlock password from the running container:
```sh
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
- cat /var/jenkins_home/secrets/initialAdminPassword: Prints the auto-generated administrator password to your terminal.
  (3) Paste the password into the web interface, select Install suggested plugins, and create your first admin user.

## Conclusion

A resilient, production-ready Jenkins CI/CD environment running on AWS EC2 with 2GB of swap protection, automatic container restarts, and full Docker build capabilities via host socket mounting.