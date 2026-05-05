<img width="3662" height="2094" alt="image" src="https://github.com/user-attachments/assets/ccef348b-5f52-434a-a239-5ff42d6a5791" /># 🚀 Set Up a Web App Using AWS and VS Code
A cloud‑hosted Java web application built by launching an AWS EC2 instance, connecting through VS Code Remote SSH, and generating a Maven webapp directly inside the remote server as the first step in a full CI/CD pipeline.

> **Part 1 of a DevOps CI/CD Pipeline Series** — Building cloud infrastructure from the ground up.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Key Tools & Concepts](#key-tools--concepts)
- [Steps Taken](#steps-taken)
  - [1. Launching an EC2 Instance](#1-launching-an-ec2-instance)
  - [2. Setting Up VS Code](#2-setting-up-vs-code)
  - [3. SSH Connection to EC2](#3-ssh-connection-to-ec2)
  - [4. Installing Maven & Java](#4-installing-maven--java)
  - [5. Creating the Web Application](#5-creating-the-web-application)
  - [6. Using Remote SSH in VS Code](#6-using-remote-ssh-in-vs-code)
  - [7. Editing with nano (Terminal IDE Comparison)](#7-editing-with-nano-terminal-ide-comparison)
- [Project Reflection](#project-reflection)
- [What's Next](#whats-next)

---

## 📌 Project Overview

In this project, I set up the foundations of a CI/CD pipeline by creating a Java web app from
scratch inside a cloud environment. I launched an **Amazon EC2 instance**, connected to it
remotely through **VS Code** using SSH, then generated and edited the web application directly
inside the remote server.

This is **Part 1** of a multi-project DevOps series where I'm building a full CI/CD pipeline step
by step. Each project expands on the last, progressively adding automation, deployment, and
monitoring capabilities.

**Goal:** Gain hands-on experience with cloud infrastructure and practice developing code
directly inside a remote EC2 environment.

---
## 🛠️ Key Tools & Concepts

| Tool / Service | Purpose |
|---|---|
| **Amazon EC2** | Virtual cloud server used as the remote development environment |
| **VS Code** | IDE used to write, edit, and manage the web app code |
| **Remote SSH Extension** | VS Code extension that enables direct connection to the EC2 instance |
| **Apache Maven** | Build tool and package manager used to scaffold the Java web app |
| **Java Corretto 8** | Programming language runtime required to build and run the web app |
| **SSH & Key Pairs** | Secure authentication protocol for connecting to the EC2 instance |
| **Elastic IP** | Static public IP address assigned to the EC2 instance for persistent access |
| **nano** | Terminal-based text editor used to contrast IDE vs. terminal development |

**Key Concepts Learned:**
- How cloud servers (EC2) work and how to launch them in AWS
- Secure remote access via SSH and key pair authentication
- Developing and editing code directly inside a remote environment
- Project structure of a Maven-generated Java web application
- The productivity value of IDEs versus terminal-only development

---

## 🪜 Steps Taken

### 1. Launching an EC2 Instance

Launched an EC2 instance in AWS to serve as the remote development environment for the
entire project. Launching the instance automatically configured its network settings so it could
be located and connected to securely.

**Key actions:**
- Selected an Amazon Linux AMI and instance type
- Created a **key pair** (`NextworkProject-Keypair.pem`) for SSH authentication — AWS stores
  the public key on the instance; the private key was downloaded and stored locally in a `devops` folder
- Configured the **security group** to allow SSH traffic only from my IP address

> 💡 A key pair works like a lock-and-key system: the private key on your machine must match
> the public key stored on the EC2 instance for access to be granted.


---

### 2. Setting Up VS Code

Installed and configured VS Code as the primary IDE, along with the **Remote SSH extension**
that enables direct connection to the EC2 instance.

**Key actions:**
- Installed VS Code and opened the integrated terminal
- Navigated to the `devops` folder: `Desktop\Devops`
- Updated private key permissions using `icacls` commands:
  ```bash
  icacls "NextworkProject-Keypair.pem" /reset
  icacls "NextworkProject-Keypair.pem" /grant:r "dee:R"
  icacls "NextworkProject-Keypair.pem" /inheritance:r
Installed the Remote - SSH extension in VS Code

💡 VS Code's Remote SSH extension lets you work inside a remote server as if it were a
local project — syntax highlighting, file explorer, and terminal all in one place.

3. SSH Connection to EC2
Established a secure SSH connection from the local machine to the EC2 instance.

Key actions:

Ran the SSH command to connect:
ssh -i "NextworkProject-Keypair.pem" ec2-user@<IPv4-Public-DNS>

Assigned an Elastic IP to the instance so the public address stays consistent across
instance restarts — no need to update the SSH config every reboot

💡 Without an Elastic IP, AWS assigns a new public IP each time the instance restarts.
The Elastic IP keeps the address stable and your SSH config consistent.


4. Installing Maven & Java
Installed Apache Maven and Java Corretto 8 directly on the EC2 instance — both are
required to scaffold and build a Java web application.

Why Maven?
Maven is a build tool and package manager that provides archetypes (project templates).
The webapp archetype was used to generate the entire web app structure automatically.

Why Java?
Java is the language the web app is written in. Maven also requires Java to run, making both
installations mandatory prerequisites.

<!-- Screenshot placeholder: Maven and Java installation in the terminal -->

5. Creating the Web Application
Used Maven to generate a fully structured Java web application inside the EC2 instance.

mvn archetype:generate
Maven scaffolded the following project structure:

nextwork-web-project/
├── src/
│   └── main/
│       ├── resources/       # Config files (DB connections, etc.)
│       └── webapp/
│           └── index.jsp    # Main web page (HTML + embedded Java)
└── pom.xml                  # Maven project configuration

6. Using Remote SSH in VS Code
Connected VS Code directly to the EC2 instance via the Remote SSH extension and edited
the web application files through a full IDE interface.
SSH config used:
Host ec2-instance
    HostName <EC2-Public-IPv4-DNS>
    IdentityFile ~/devops/NextworkProject-Keypair.pem
    User ec2-user
Updated index.jsp — the main entry point of the web app — with a personalized greeting:

<html>
  <body>
    <h2>Hello Danford!</h2>
    <p>This is my web application working!</p>
  </body>
</html>

 index.jsp is a Java Server Pages file — it renders static HTML while supporting
embedded Java for dynamic, server-generated content.


7. Editing with nano (Terminal IDE Comparison)
Edited index.jsp directly from the terminal using nano to experience development
without an IDE.

# Navigate to the webapp directory
cd ~/nextwork-web-project/src/main/webapp

# Open the file in nano
nano index.jsp

# Navigate to the webapp directory
cd ~/nextwork-web-project/src/main/webapp

# Open the file in nano
nano index.jsp
Takeaway: Without VS Code, there's no syntax highlighting, auto-completion, or error
checking. Every edit requires manual directory navigation and raw text editing — much slower
and more error-prone. This step made clear exactly why developers rely on IDEs.

Changes made in nano appeared in VS Code immediately, since both shared the same live
SSH connection to the instance.

Project Reflection
This project took approximately a few hours to complete end to end.

Most challenging	Keeping the SSH connection stable while working inside the EC2 instance
Most rewarding	Troubleshooting connection issues and watching everything click into place
Biggest surprise	How natural remote development feels once the initial setup is done — editing files on EC2 through VS Code felt almost identical to working locally
Key takeaway	EC2 + VS Code Remote SSH creates a seamless cloud development workflow that closely mirrors a local environment
<img width="3662" height="2094" alt="image" src="https://github.com/user-attachments/assets/f4c70eed-4473-4d44-8980-8c0993b93a9a" />

🔭 What's Next
This is Part 1 of a full CI/CD pipeline series. Upcoming projects will build on this foundation:

[ ] Automated builds and testing

[ ] Continuous integration with AWS CodePipeline or Jenkins

[ ] Deployment automation to cloud targets

[ ] Monitoring and logging

👤 Author
Danford Amos


