# Firewall-Configuration

## Objective
To configure and test basic firewall rules in Windows Firewall to understand how inbound network traffic can be allowed or blocked

## Tools Used
- Windows 11
- Windows Defender Firewall with Advanced Security
- Windows PowerShell

## Practical Work
- Checked the Windows Firewall status for Domain, Private and Public profiles
- Viewed the existing inbound firewall rules
- Created a new inbound rule named `Block Telnet Port 23`
- Selected TCP protocol and port 23
- Configured the action to block the connection
- Enabled the rule for all profiles
- Tested connectivity to port 23 from another laptop using PowerShell
- The connection attempt failed with `TcpTestSucceeded: False`
- Removed the temporary firewall rule after testing

## Result
Successfully created and tested an inbound firewall rule to block TCP port 23

The connection attempt from another laptop failed during testing. The temporary rule was removed after completing the practical, and Windows Firewall remained enabled on all three profiles
