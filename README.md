## 🧱 Task 4 – Setup and Use a Firewall

### 🧩 Objective
Configure Windows Firewall rules to block and allow specific network traffic, then verify the results.


### ⚙️ Steps Performed

1. **Opened Firewall Settings**
   * Pressed `Win + R`, typed `wf.msc`, and opened *Windows Defender Firewall → Advanced Settings.*

2. **Listed Current Rules**
   * Viewed existing **Inbound Rules** and **Outbound Rules** to understand current traffic control.

3. **Blocked Port 23 (Telnet)**
   * In **Inbound Rules → New Rule**, selected **Port → TCP → Specific port 23 → Block the connection.**
   * Named the rule **“Block Telnet”** and enabled it.
   * Verified via:
       netsh advfirewall firewall show rule name="Block Telnet"
     
4. **Tested Block Rule**
   * Tried connecting locally using
       telnet localhost 23
     
     → Connection failed ✅ (rule worked).

5. **Allowed Port 22 (SSH)**
   * Added new inbound rule: **Port → TCP → 22 → Allow the connection.**
   * Named it **“Allow SSH”**.
   * Verified using:
       netsh advfirewall firewall show rule name="Allow SSH"
     
6. **Removed Test Rule**
   * Deleted the “Block Telnet” rule to restore default settings.
       netsh advfirewall firewall delete rule name="Block Telnet"
     
### 📋 Screenshots Taken
* Firewall advanced settings showing rules.
* Command prompt showing rule verification output.

### 🧠 Summary

The Windows Firewall successfully filtered traffic based on configured rules. Blocking **port 23** prevented Telnet connections, demonstrating effective restriction of insecure protocols. Allowing **port 22** enabled secure SSH traffic. This exercise shows how firewalls enforce network security by controlling data flow between the system and external networks.
