
- **Method:**  
The vulnerable FTP service was exploited using the Metasploit module designed specifically for VSFTPD 2.3.4, resulting in successful remote shell access.

---

## Result
- Successfully obtained a shell on the target system
- Confirmed the presence of a critical vulnerability in the FTP service

---

## Impact
An attacker can:
- Gain unauthorized access to the system
- Execute arbitrary commands
- Compromise sensitive data
- Use the system for further lateral movement

---

## Mitigation
- Disable the FTP service if it is not required
- Upgrade the FTP service to the latest secure version
- Regularly patch and update all network services
- Use secure alternatives such as SFTP or FTPS

---

## Disclaimer
This project was conducted strictly for educational and ethical penetration testing purposes in a controlled lab environment. Unauthorized testing on live systems is illegal.

---
