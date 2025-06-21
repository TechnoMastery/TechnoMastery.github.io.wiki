```diff
- SYSTEM INTEGRITY ALERT - SECURITY BREACH CONFIRMED

██╗    ██╗ █████╗ ██████╗ ███╗   ██╗██╗███╗   ██╗ ██████╗ 
██║    ██║██╔══██╗██╔══██╗████╗  ██║██║████╗  ██║██╔════╝ 
██║ █╗ ██║███████║██████╔╝██╔██╗ ██║██║██╔██╗ ██║██║  ███╗
██║███╗██║██╔══██║██╔══██╗██║╚██╗██║██║██║╚██╗██║██║   ██║
╚███╔███╔╝██║  ██║██║  ██║██║ ╚████║██║██║ ╚████║╚██████╔╝
 ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝╚═╝  ╚═══╝ ╚═════╝ 

=== SECURITY NOTICE ===
Unauthorized kernel-level access detected
Root privileges obtained by external process
Secure boot validation failed

=== COMPROMISE EVIDENCE ===
- /etc/shadow modification detected
- SSH keys rotated without authorization
- SELinux policy overridden
- Hidden cronjob established (pid 667)

=== ACTIVE THREATS ===
- Persistent backdoor (systemd service modified)
- Memory scraper active (dump size: 1.4MB)
- Network sniffing module loaded

=== SYSTEM INFORMATION ===
Host: $(hostname)
Last patched: 87 days ago
Vulnerability: CVE-2023-4863 (Critical)

! IMMEDIATE ISOLATION REQUIRED !
All network interfaces should be considered compromised
All storage devices potentially infected
```