## 1. The Virtual Machine Part: Setup and Partitioning

This section details the creation of the Virtual Machine using VirtualBox, ensuring all disk and user requirements were met during the Ubuntu Server 24.04 LTS installation.

### 1.1 VM Creation and Disk Allocation

The VM was created with the following hardware specifications to accommodate the project requirements:

* **RAM:** 2048 MB (2 GB)
* **Processors:** 2 CPUs
* **VM Disk Size:** **30 GB** (Allocated using VDI, Dynamically Allocated)

These specifications were selected to balance performance and host resource usage while fulfilling project constraints.

**Screenshot Verification:**

### Screenshot 1: New VM Creation Dialog
![New VM Creation](../screenshots/installation/vm-create-step1.png)

### Screenshot 2: Setting Memory, CPUs and Disk Size
![Memory and CPUs Configuration](../screenshots/installation/vm-create-step2.png)

### Screenshot 3: VM Summary
![Disk Creation](../screenshots/installation/vm-create-step3.png)

### Screenshot 4: Final VM Overview in VirtualBox Manager
![VM Overview](../screenshots/installation/vm-overview.png)

## Challenge: VT-x is being used by another hypervisor (VERR_VMX_IN_VMX_ROOT_MODE)

**Screenshot:**  
![VT-x Conflict Error](../screenshots/installation/VT-x-conflict-error.png)  
When starting the VirtualBox VM (`kada-host`), received the error:  
> VT-x is being used by another hypervisor (VERR_VMX_IN_VMX_ROOT_MODE).  
> VirtualBox can't operate in VMX root mode.  

**Cause:**  
This is due to the KVM modules running on the Linux host, which take control of hardware virtualization (VT-x), causing VirtualBox to fail.

**Solution (Temporary):**  
Unload KVM modules until next reboot:

```bash
sudo modprobe -r kvm_intel
sudo modprobe -r kvm
```
*(For AMD CPUs, replace `kvm_intel` with `kvm_amd`.)*

After running these commands, VirtualBox can access VT-x and the VM starts successfully.

[Reference](https://randomblog.hu/how-to-fix-virtual-machines-not-starting-in-ubuntu-25-04-virtualbox-error-verr_vmx_in_vmx_root_mode/)

### 1.2 Disk Partitioning Scheme

The disk allocation was configured using the **"Custom storage layout"** option in the Ubuntu installer to meet the mandatory partition scheme. The resulting layout utilizes the entire $29.999 \text{G}$ disk space:

| Mount Point | Size | Filesystem | Project Requirement |
| :--- | :--- | :--- | :--- |
| `/` (Root) | $15.000 \text{G}$ | ext4 | **15G** |
| `/home` | $5.000 \text{G}$ | ext4 | **5G** |
| `/backup` | $5.996 \text{G}$ | ext4 | **6G** (Used remaining space) |
| `SWAP` | $4.000 \text{G}$ | swap | **4G** |
| *(Partition 1)* | $1.000 \text{M}$ | BIOS GRUB Spacer | *(Required for GPT/BIOS boot)* |

**Screenshot Verification:**

### Screenshot 1: Selecting Custom Storage Option

![Disk Partitioning](../screenshots/installation/vm-custom-storage-layout.png)

### Screenshot 2: Confirming Correct Partitioning

![Disk Partitioning](../screenshots/installation/vm-custom-storage-layout-done.png)

### 1.3 Hostname and User Configuration

The initial user profile was configured to adhere to the naming conventions required by the project.

| Field | Value Used | Requirement Met |
| :--- | :--- | :--- |
| **Your server's name** | `kada-host` | Hostname format: **`{username}-host`** |
| **Pick a username** | `kada` | Must be the user's login name. |

**Screenshot Verification:**

### Screenshot 1: Confirming Profile Configuration

![Profile Setup](../screenshots/installation/vm-profile-configuration.png) 


## Conclusion

After completing the setup and partitioning, the VM successfully boots into Ubuntu Server 24.04 LTS, allowing login using the configured kada user. The system is now ready for the security, networking, and service administration tasks of the project.

### System Validation

Quick commands ran to verify the setup:

```bash
hostnamectl
lsblk -f
df -h
free -h
```

**Screenshot Verification:**

### Screenshots: Verification Commands

![System Validation](../screenshots/installation/vm-system-validation1.png) 

![System Validation](../screenshots/installation/vm-system-validation2.png) 

![System Validation](../screenshots/installation/vm-system-validation3.png) 