Here’s a simple guide to port scanning on a Metasploitable virtual machine using popular tools:
################################ PORT SCANNING ##############################################################
---

### **Prerequisites:**
1. Ensure Metasploitable VM and the attacking machine are on the same network.
2. Have a tool like `nmap` or Metasploit Framework installed on your attacking machine (Kali Linux or any Linux distro).

---

### **Steps for Port Scanning:**

#### **1. Find the Target's IP Address**
   - Identify the IP address of the Metasploitable machine using:
     ```bash
     ifconfig
     ```
     or
     ```bash
     ip a
     ```
   - On the attacking machine, verify connectivity to the target:
     ```bash
     ping <target-IP>
     ```

#### **2. Basic Port Scan with Nmap**
   - Run a quick scan:
     ```bash
     nmap <target-IP>
     ```
   - For a detailed scan (open ports and services):
     ```bash
     nmap -sV <target-IP>
     ```
   - To check for OS details:
     ```bash
     nmap -O <target-IP>
     ```
   - To scan all 65535 ports:
     ```bash
     nmap -p- <target-IP>
     ```

#### **3. Use Metasploit for Scanning**
   - Launch Metasploit Framework:
     ```bash
     msfconsole
     ```
   - Use the `auxiliary/scanner/portscan/tcp` module:
     ```bash
     use auxiliary/scanner/portscan/tcp
     ```
   - Set the target IP:
     ```bash
     set RHOSTS <target-IP>
     ```
   - Run the scan:
     ```bash
     run
     ```

#### **4. Advanced Scanning with Nmap**
   - For stealthier scans (evading firewalls):
     ```bash
     nmap -sS <target-IP>
     ```
   - To check for vulnerabilities:
     ```bash
     nmap --script vuln <target-IP>
     ```

