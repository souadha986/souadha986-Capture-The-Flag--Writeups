
# Hack The Box — Cap

## 1. Overview
- **Platform:** Hack The Box
- **Operating System:** Linux
- **Difficulty:** Easy
- **Status:** In Progress
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/59d98269-ce87-464b-9267-943bb5b0d005" />

## 2.About

Cap is an easy difficulty Linux machine running an HTTP server that performs administrative functions including performing network captures. Improper controls result in Insecure Direct Object Reference (IDOR) giving access to another user's capture. The capture contains plaintext credentials and can be used to gain foothold. A Linux capability is then leveraged to escalate to root.


## 3. Reconnaissance

                                                               
### Port Scanning 

I scanned the target to identify open ports and running services.

**Command:**

```bash
sudo nmap -p- -sS -sV 10.129.57.89
```

**Results:**

- `21/tcp` — FTP (vsftpd 3.0.3)
- `22/tcp` — SSH (OpenSSH 8.2p1)
- `80/tcp` — HTTP (Gunicorn)

**Explanation:** The scan found three open TCP ports running FTP, SSH, and HTTP services. These services are the starting point for further enumeration.

## 3. Enumeration

FTP — Port 21

The target is running vsftpd 3.0.3. I would investigate whether FTP allows anonymous access and whether any files or useful information are exposed.

SSH — Port 22

The target is running OpenSSH 8.2p1. SSH provides remote command-line access, so I noted the service and version for further investigation.

HTTP — Port 80

The target is running a web application served by Gunicorn. I would open the website in a browser and inspect its pages and functionality to identify interesting features or potential weaknesses.





## 4. Initial Access

### 4.1 Web Application Enumeration

I opened the target's web application in my browser and discovered a security dashboard that included network traffic snapshots associated with the user `nathan`.

I inspected Nathan's snapshot, but initially found no useful information. I noticed that the snapshot was associated with ID `1`, so I tried accessing ID `0`.

**Screenshot — Security Dashboard:**


### 4.2 Exploiting the IDOR Vulnerability

The application allowed me to access a different packet capture by changing its ID. This is an example of an **Insecure Direct Object Reference (IDOR)** vulnerability, which occurs when an application fails to properly verify whether a user is authorized to access a requested resource.

I downloaded the `0.pcap` file and opened it in Wireshark to inspect the captured network traffic.


### 4.3 Credential Discovery

While analyzing the packet capture, I discovered credentials transmitted in the network traffic. The username was `nathan`, and the password could be used to attempt SSH authentication.

This finding demonstrated how exposed network traffic can reveal sensitive information when credentials are transmitted without adequate protection.

### 4.4 SSH Access

I used the discovered credentials to connect to the target through SSH. The authentication succeeded, giving me access to the machine as `nathan`.

**Command:**

```bash
ssh nathan@10.129.57.89
```

After connecting, I checked my account information and located the user flag, confirming successful initial access.


### Summary

The initial access process involved identifying the web application's IDOR vulnerability, retrieving a packet capture, discovering exposed credentials, and using those credentials to authenticate through SSH. This provided an initial foothold on the target as `nathan`.

## 6. Privilege Escalation

After obtaining SSH access as `nathan`, I continued enumerating the system to identify a possible privilege escalation path.

### 6.1 Discovering Linux Capabilities

During enumeration, I discovered that `/usr/bin/python3.8` had the following capabilities:

```bash
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
```

Linux capabilities allow programs to perform specific privileged operations without necessarily having every privilege of the root user.

The important capability here was **`cap_setuid`**, which allows a process to change its user ID. Since Python had this capability, it provided a potential privilege escalation path.

### 6.2 Exploiting the Capability

I used the following command:

```bash
python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

Here's what each part does:

- `python3 -c`: Executes Python code directly from the terminal.
- `import os`: Imports the operating system module.
- `os.setuid(0)`: Changes the process's user ID to `0`, which represents root.
- `os.system("/bin/bash")`: Launches a Bash shell.

Because Python had the `cap_setuid` capability, the process could change its user ID to root and launch a shell with elevated privileges.

### 6.3 Verifying Root Access

After executing the command, I could verify the current user's privileges using:

```bash
whoami
id
```

The expected result for successful escalation is `root`, with a user ID of `0`.




## 7. Lessons Learned

### 7.1 What I Learned About Reconnaissance

I learned that reconnaissance is an essential phase of penetration testing. Using Nmap, I identified open ports and the services running on the target machine. I then explored the web application and discovered an IDOR vulnerability that allowed access to a packet capture that should not have been accessible. By analyzing the capture in Wireshark, I discovered credentials that allowed me to connect to the machine through SSH.

This demonstrated how combining network scanning, web enumeration, and traffic analysis can reveal weaknesses that lead to initial access.

### 7.2 What I Learned About Linux Capabilities

I learned that Linux capabilities divide root-level privileges into smaller permissions that can be assigned to individual processes or executables.

On this machine, `/usr/bin/python3.8` had the `cap_setuid` capability, which allowed it to change its user ID. This misconfiguration provided a privilege escalation path because Python could change its user ID to `0` and launch a root shell.

This showed me that checking Linux capabilities is an important part of local privilege escalation enumeration.

### 7.3 How These Weaknesses Could Be Prevented

**Preventing the IDOR vulnerability**
- Enforce server-side authorization checks for every requested resource.
- Verify that users are authorized to access each packet capture rather than trusting a supplied ID.
- Use access-control testing to ensure that users cannot access other users' data.

**Protecting sensitive credentials**
- Avoid storing credentials in network traffic without encryption.
- Use HTTPS and secure authentication protocols.
- Rotate exposed credentials and avoid reusing passwords across services.

**Preventing Linux capability abuse**
- Remove unnecessary capabilities from executables, especially `cap_setuid`.
- Apply the principle of least privilege by granting only the permissions required.
- Regularly audit executable capabilities and file permissions.
- Monitor privileged processes and investigate unexpected privilege changes.

### Conclusion

This machine helped me understand how multiple weaknesses can be chained together: reconnaissance revealed accessible services, an IDOR vulnerability exposed a packet capture, traffic analysis revealed credentials, and a misconfigured Linux capability enabled privilege escalation. It reinforced the importance of secure access controls, credential protection, and least-privilege system configuration.
