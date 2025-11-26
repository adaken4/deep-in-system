## **1. Initial System Verification**

Before making any network configuration changes, I verified the existing network state using:

```
ip a
ip route show
hostname -I
```

**Findings:**

* The system was using **DHCP** (`dhcp4: true`)
* Current dynamic IP was `10.0.2.15/24`
* Default gateway was `10.0.2.2`
* Nameservers managed by cloud-init
* Active interface: `enp0s3`

### **Screenshot 1 — Initial Network Configuration**

![Initial Configuration](../screenshots/networking/net-initial-config.png)

This screenshot documents the **original baseline** before touching any network files.

---

## **2. Backup and Implementation**

### **2.1. Backing Up Existing Network Configuration**

Although I did not modify the cloud-init file (`/etc/netplan/50-cloud-init.yaml`), I followed best practices by creating backups of any file I touched:

```
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
```

### **2.2. Creating the Static IP Configuration File**

I created a new file:

```
sudo nano /etc/netplan/01-static-ip.yaml
```

![Static IP Configuration](../screenshots/networking/net-static-ip-config.png)

![Static IP Configuration](../screenshots/networking/net-static-ip-config-issues.png)

![Static IP Configuration](../screenshots/networking/net-static-ip-fixes.png)

### **2.3. Final Static IP Configuration**

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 10.0.2.50/24
      routes:
        - to: default
          via: 10.0.2.2
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

### **2.4. Applying the Configuration**

```
sudo netplan apply
```

---

## **3. Verification After Static IP Setup**

After applying the configuration, I verified:

### **3.1. IP Address**

```
ip a
```

Should show: `10.0.2.50/24`


### **3.2. Routing Table**

```
ip route
```

Should show: `default via 10.0.2.2`

### **3.3. Verify No Dynamic IPv4 Assignment**

To ensure DHCP is completely disabled and no dynamic IP addresses remain:

```bash
ip a | grep "inet " | grep dynamic
```

**Note:** IPv6 link-local addresses (`inet6 fd17:...`) may show as "dynamic" but these are automatically generated link-local addresses that do not provide internet connectivity or violate the static IP requirement. The assignment requirement refers to IPv4 addresses.


### **3.4. Internet Connectivity**

```
ping -c 5 google.com
```

### **Screenshot 1 — Successful Internet Connection**

![Static IP Configuration](../screenshots/networking/net-static-ip-final.png)


## **4. Conclusion**

The system was initially using a dynamically assigned IP address (`10.0.2.15`).
I successfully migrated it to a statically configured private IP (`10.0.2.50/24`) while maintaining full Internet connectivity.

All requirements were met:

* Static private IP configured manually with netmask `255.255.255.0`
* Appropriate netmask and gateway applied
* DNS resolved correctly using 8.8.8.8 and 8.8.4.4
* DHCP fully disabled
* All touched files backed up for recovery
* System able to access the Internet (`ping google.com` successful)

The network configuration is now persistent and survives reboots.
