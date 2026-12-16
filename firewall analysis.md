The output showed that all three firewall profiles were enabled
- Domain: True
- Private: True
- Public: True
- 
## 3. Existing Firewall Rules
I opened Windows Defender Firewall with Advanced Security using wf.msc and viewed the existing inbound firewall rules

This helped me understand how Windows manages network traffic through different rules

## 4. Creating the Firewall Rule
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


## 5. Connection Testing
To test the firewall rule, I used another laptop connected to the same Wi-Fi network

I ran the following PowerShell command from the second laptop:
Test-NetConnection <target-ip> -Port 23
Test Results
The command returned the following results:
- PingSucceeded: False
- TcpTestSucceeded: False
- Connection Status: Failed
The TCP connection to port 23 was unsuccessful while the inbound blocking rule was enabled
This demonstrated the expected blocking behaviour during the test

## 6. Removing the Firewall Rule
After completing the test, I removed the temporary inbound rule through Windows Defender Firewall with Advanced Security

I verified its removal using PowerShell:
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" -ErrorAction SilentlyContinue
No output was returned, confirming that the rule had been removed
I checked the firewall profiles again and confirmed that Domain, Private and Public profiles remained enabled


## 7. Conclusion
In this task, I learned how to configure and manage inbound firewall rules using Windows Defender Firewall

I created a rule to block TCP port 23, tested the connection from another laptop and removed the temporary rule after testing

This practical helped me understand how firewalls control network traffic and protect systems from unwanted connections

**Note:** Replace `<target-ip>` with the placeholder as shown when publishing your repository. Keep your actual local IP private.

