# Firewall Configuration and Analysis


## 1. Firewall Status

Before creating the rule, I checked the Windows Firewall status using PowerShell

Command used: 
Get-NetFirewallProfile | Format-Table Name, Enabled

The output showed that all three firewall profiles were enabled
- Domain: True
- Private: True
- Public: True


## 2. Creating the Firewall Rule
I created a new inbound rule to block TCP port 23, which is commonly used by Telnet
Rule Configuration
- Rule Name: Block Telnet Port 23
- Direction: Inbound
- Protocol: TCP
- Port: 23
- Action: Block the connection
- Profile: Domain, Private and Public
- Status: Enabled
The rule was successfully created and its settings were verified using PowerShell


## 3. Connection Testing
To test the firewall rule, I used another laptop connected to the same Wi-Fi network

I ran the following PowerShell command from the second laptop:

Test-NetConnection <target-ip> -Port 23

Test Results:
The command returned the following results:
- PingSucceeded: False
- TcpTestSucceeded: False
- Connection Status: Failed
The TCP connection to port 23 was unsuccessful while the inbound blocking rule was enabled
This demonstrated the expected blocking behaviour during the test

## 4. Removing the Firewall Rule
After completing the test, I removed the temporary inbound rule through Windows Defender Firewall with Advanced Security

I verified its removal using PowerShell:

Get-NetFirewallRule -DisplayName "Block Telnet Port 23" -ErrorAction SilentlyContinue

No output was returned, confirming that the rule had been removed
I checked the firewall profiles again and confirmed that Domain, Private and Public profiles remained enabled



