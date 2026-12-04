# Installing Windows Server 2022 in VMware Workstation Pro
Category: Lab setup
Summary: Creating the Windows Server 2022 virtual machine in VMware Workstation Pro and installing the DNS, DHCP and AD DS roles.

## What is a virtual machine?
A virtual machine (VM) is a software-based computer. It runs an operating system and applications on top of a physical computer. This tutorial walks through the main steps without explaining every option.

## Goal
Create a Windows Server 2022 VM, then install the roles the lab needs: DNS, DHCP and Active Directory Domain Services (AD DS).

## VM settings
- Name: SRV-22
- Operating system: Windows Server 2022
- Processors: 2 processors with 2 cores each
- Memory: 7640 MB (about 8 GB)
- Disk: 60 GB NVMe, stored as a single file
- Network: NAT
- Firmware: UEFI, with Secure Boot off

## Step 1: create the virtual machine
1. Open VMware Workstation Pro and click **Create a new virtual machine**.
2. Choose the hardware compatibility, Workstation 25H2 or later.
3. Select **Microsoft Windows** as the guest operating system, then choose **Windows Server 2022** from the version list.
4. Name the VM `SRV-22`.
5. Choose **UEFI** as the firmware type and leave Secure Boot unticked.
6. Set 2 processors and 2 cores per processor.
7. Set the memory to 7640 MB.
8. Keep the recommended controller, **LSI Logic SAS**, and the recommended disk type, **NVMe**.
9. Choose **Create a new virtual disk**, set it to 60 GB, and store it as a single file named `SRV-22.vmdk`.
10. On the summary page, check the settings and click **Customize Hardware**.

## Step 2: attach the Windows Server ISO
1. In the hardware settings, select **CD/DVD (SATA)**.
2. Choose **Use ISO image file** and browse to `Windows_SERVER_2022.iso`.
3. Click **Finish**, then power on the VM.

## Step 3: install Windows Server
1. In the setup wizard, select the 60 GB unallocated drive and click **Next**.
2. Wait for the installation and the automatic restart.
3. On the customization screen, set a strong password for the built-in Administrator account and click **Finish**.

## Step 4: install VMware Tools
1. Run the VMware Tools setup and click **Next**.
2. Choose the **Typical** setup type.
3. Click **Install**, then restart if asked.

VMware Tools improves the screen, the mouse and the network drivers of the VM.

## Step 5: install the server roles
1. In Server Manager, click **Add roles and features**.
2. Choose **Role-based or feature-based installation** and select the server.
3. Tick **DHCP Server**, **DNS Server** and **Active Directory Domain Services**, and accept the extra tools.
4. Keep the default features, then read the information pages for AD DS, DHCP and DNS.
5. On the confirmation page, click **Install**.

When the installation finishes, Server Manager lists AD DS, DHCP and DNS in the left menu.

> Before installing these roles, the server needs a static IP address and a strong administrator password. The wizard reminds you of this on its first page.

## Still to do
- Rename the server
- Promote the server to a domain controller
- Configure the DHCP scope

## Full notes with screenshots
[Open the PDF](vmware-installation.pdf)
[vmware-installation.pdf](https://github.com/user-attachments/files/35894459/vmware-installation.pdf)
