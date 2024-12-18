### System Requirements for Metasploitable

Before you start, make sure your computer meets these requirements:

- **Virtualization Software**: VirtualBox or VMware
- **RAM**: At least 1GB (2GB recommended)
- **Disk Space**: At least 10GB (20GB recommended)
- **Processor**: x86 (32-bit or 64-bit)
- **Host Operating System**: Windows, Linux, or macOS

### Easy Steps to Download and Install Metasploitable

1. **Visit the Metasploitable Website**  
   Go to the [[official Metasploitable download page](https://www.metasploit.com/)](https://www.metasploit.com/).

2. **Download the VM Image**  
   Download the `.ova` file (the Metasploitable virtual machine image).

3. **Open VirtualBox or VMware**  
   Launch the virtualization software you use (e.g., VirtualBox or VMware).

4. **Import the VM Image**  
   In VirtualBox or VMware, choose "Import" and select the `.ova` file you downloaded.

5. **Set Network Settings**  
   When importing, set the network to **Host-Only** or **NAT** mode. Host-Only means your computer and Metasploitable can communicate, but no internet connection, while NAT lets Metasploitable access the internet.

6. **Start the Virtual Machine**  
   After importing, click **Start** to boot Metasploitable.

### Initial Configuration Steps

Once Metasploitable is running, follow these steps:

1. **Log In**  
   - **Username**: `msfadmin`  
   - **Password**: `msfadmin`  
   Log in using these default credentials.

2. **Update the System**  
   Open the terminal and run this command to update the system:
   ```bash
   sudo apt-get update && sudo apt-get upgrade
   ```

3. **Change the Root Password**  
   Set a new root password by typing this:
   ```bash
   sudo passwd root
   ```

4. **Adjust Network Settings (Optional)**  
   If you need to, change the network settings to fit your needs. You can do this through the terminal or the VirtualBox/VMware settings.

5. **Install Additional Tools (Optional)**  
   If you want to install more tools, use this command:
   ```bash
   sudo apt-get install [tool-name]
   ```

