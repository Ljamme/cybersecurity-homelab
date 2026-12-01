# Installing and configuring WSUS
Category: Windows Server
Summary: Setting up Windows Server Update Services to manage Windows updates from one server.

## Why WSUS
One server downloads updates from Microsoft once, and the other computers get them from it. I can approve updates and test them on one or two computers first.

## Server requirements
- 2 CPUs
- 8 GB of RAM
- Two 50 GB disks: one for the system, one only for WSUS data
- One network adapter with a static IP address and internet access

> If the WSUS console shows an error when it opens, the usual cause is not enough RAM.

## Step 1: install the WSUS role
1. In Server Manager, click **Add roles and features**.
2. Tick **Windows Server Update Services** and accept the extra features.
3. Keep **WID Connectivity** and **WSUS Services**.
4. Store updates locally on the second disk, for example `E:\WSUS`.
5. Click **Install**.

## Step 2: run the configuration wizard
1. Choose **Synchronize from Microsoft Update**.
2. Leave the proxy unticked if there is none.
3. Click **Start Connecting** and wait for the list of updates.
4. Languages: English and French only.
5. Products: only what is in the network.
6. Classifications: Critical, Security and Definition updates.
7. Sync schedule: manual in the lab, daily automatic in production.

## Step 3: first synchronization
Click **Synchronize Now**. The result shows as Succeeded when it is done.

## Still to do
- Create a computer group for test computers
- Point the clients to the server with a Group Policy
- Approve updates for the test group first

## Full notes with screenshots
[Open the PDF](WSUS.pdf)
