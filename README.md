SSH Attack Simulation and Incident Response
What the Project Does

A virtual home lab that simulates an SSH login to an Ubuntu Server using a weak password from Kali Linux, then detects it in the logs, ends the session and changes the password.

Why the Project Is Useful
Shows the real risk of weak SSH passwords.
Practices log analysis and basic incident response.
Helps beginners learn VirtualBox Host-Only networking.
Getting Started

⚠️ Run this only on machines you own, in an isolated lab.

Requirements: VirtualBox, an Ubuntu Server VM with SSH enabled, and a Kali Linux VM.

Role	Operating system	IP address
Server (target)	Ubuntu Server	192.168.93.3
Attacker	Kali Linux	192.168.93.4

Your IP addresses may differ.

Connect both VMs using a Host-Only Adapter, and check the addresses with ip a.
On the server, create a test account with a weak password.
From Kali, log in: ssh hackme@192.168.93.3
On the server, review the logins: sudo grep -E "Failed password|Accepted password" /var/log/auth.log
Find the session: ps -ef | grep 'sshd: hackme'
End it: sudo kill <PID>
Change the password: sudo passwd hackme

SSH login from Kali Login attempts in the logs

Full report
All screenshots
Getting Help

Open an issue in the Issues tab of this repository.

Maintainers and Contributors

Maintained by Zaid Riyadh Fadel. Suggestions and pull requests are welcome.
