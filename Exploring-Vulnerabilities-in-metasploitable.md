### **1. Information Gathering**
- **Network Scanning**: Use `nmap` to identify open ports and running services:
  ```bash
  nmap -sS -sV -A <target-IP>
  ```
- **Service Enumeration**: Focus on services like SSH, FTP, Telnet, HTTP, and others. Use specific enumeration tools for deeper analysis (e.g., `ftp-anon` script in Nmap).

---

### **2. Exploiting Vulnerabilities**
Here are common vulnerabilities and their exploitation methods:

#### **A. FTP (Port 21)**
- **Anonymous Login**: Test for anonymous access.
  ```bash
  ftp <target-IP>
  ```
  If successful, explore files for sensitive information.

#### **B. SSH (Port 22)**
- Weak credentials: Use tools like Hydra or Medusa to perform brute force attacks.

#### **C. HTTP (Port 80)**
- **Web Server Vulnerabilities**:
  - Use tools like Nikto to scan for misconfigurations or vulnerabilities.
    ```bash
    nikto -h <target-IP>
    ```
  - Explore `/mutillidae/` and `/phpmyadmin/` directories for vulnerabilities like SQL injection, XSS, and insecure configurations.

#### **D. Samba (Port 139, 445)**
- **SMB Enumeration**: Use tools like Enum4Linux to gather information.
  ```bash
  enum4linux <target-IP>
  ```
- Exploit with Metasploit modules like `exploit/multi/samba/usermap_script`.

#### **E. Vulnerable Services**
- **Telnet (Port 23)**: Check for default or weak credentials.
- **Vulnerable Applications**: Use Metasploit to exploit specific applications running on Metasploitable, such as:
  - `exploit/unix/ftp/vsftpd_234_backdoor`
  - `exploit/unix/webapp/phpmyadmin_pma_database`

---

### **3. Privilege Escalation**
- Search for SUID files or misconfigured permissions.
  ```bash
  find / -perm -4000 2>/dev/null
  ```
- Exploit known vulnerabilities in the kernel or services for root access.

---

### **4. Post-Exploitation**
- **Data Gathering**: Extract sensitive data (usernames, passwords, configuration files).
- **Persistence**: Learn techniques to maintain access.
- **Cleaning Up**: Avoid leaving traces if testing in real-world environments.

---

### **5. Documentation**
- Record each vulnerability, its exploitation process, and the impact.
- Write a detailed report including tools used, methods, and mitigations.

