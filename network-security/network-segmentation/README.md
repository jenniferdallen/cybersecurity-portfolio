# Network Segmentation and Access Control Using Cisco Packet Tracer

### Jennifer D. Allen | Cybersecurity Portfolio

![Network Security](https://img.shields.io/badge/NETWORK%20SECURITY-003399?style=for-the-badge)
![Cisco Packet Tracer](https://img.shields.io/badge/CISCO%20PACKET%20TRACER-4169E1?style=for-the-badge)
![Access Control](https://img.shields.io/badge/ACCESS%20CONTROL-002366?style=for-the-badge)

## Project Overview

This project demonstrates my hands-on experience implementing network segmentation, firewall configurations, least-privilege permissions, and access control lists (ACLs) within a simulated enterprise network.

The objective was to protect sensitive organizational resources, restrict unauthorized network communications, and maintain appropriate access for authorized users.

## Project Environment

- Cisco Packet Tracer
- Cisco IOS command-line interface (CLI)
- Edge router
- FTP server
- Web server
- Administrative network
- End-user network
- Kiosk workstation
- Authorized academic lab environment

## Project Objectives

- Implement network segmentation to protect sensitive resources.
- Configure host-based firewall rules.
- Apply the principle of least privilege.
- Configure extended access control lists.
- Restrict unauthorized network communications.
- Validate security controls through connectivity and permission testing.
- Document technical configurations and security outcomes.

## Security Configurations Implemented

| Security Control | Implementation | Security Purpose |
|---|---|---|
| Network Segmentation | Restricted FTP server access to the administrative subnet | Reduce unauthorized access to sensitive resources |
| Host-Based Firewall | Configured explicit allow and deny rules | Enforce network access restrictions |
| Least Privilege | Assigned permissions according to user responsibilities | Prevent unauthorized file modifications |
| Account Management | Removed an unnecessary default account | Reduce unnecessary account exposure |
| Extended ACL | Restricted kiosk HTTP traffic to an approved web server | Limit unauthorized web communications |
| Security Validation | Performed connectivity, permission, and ACL verification tests | Confirm security control effectiveness |

## Implementation Process

### 1. Network Segmentation and Host-Based Firewall

Configured a host-based firewall on the FTP server to permit incoming IP traffic from the authorized administrative subnet and deny other incoming IP traffic.

Performed connectivity tests from administrative and end-user devices to evaluate the effectiveness of the firewall configuration.

### 2. Least-Privilege Access Control

Configured FTP user permissions according to assigned responsibilities.

Standard users received read and list permissions, while the administrative account received additional file management permissions.

Removed the unnecessary default account to reduce account-related security risks.

Validated the configuration by performing directory listing, file download, and unauthorized upload tests.

### 3. Network-Based Access Control

Configured an extended access control list (ACL 101) on the edge router and applied it to the appropriate inbound interface.

The ACL permitted kiosk HTTP traffic to the designated web server, denied kiosk HTTP traffic to other destinations, and permitted remaining IP traffic.

Verified the configuration through browser connectivity tests, interface verification, and ACL match counters.

## Security Testing and Validation

| Test Performed | Observed Result |
|---|---|
| Administrative network ping to FTP server | Successful connectivity with three of four replies |
| End-user network ping to FTP server | Denied - 100% packet loss |
| Standard user FTP directory listing | Successful |
| Standard user FTP file download | Successful |
| Standard user FTP file upload | Permission denied |
| Kiosk HTTP access to approved web server | Successful |
| Kiosk HTTP access to tested unauthorized destination | Request timeout |
| ACL interface verification | Confirmed |
| ACL match counter verification | Confirmed |

## Security Principles Demonstrated

- Defense in depth
- Network segmentation
- Least privilege
- Access control
- Attack surface reduction
- Account management
- Confidentiality and integrity
- Security control validation
- Configuration management
- Technical documentation

## Project Outcome

Successfully implemented and tested multiple security controls within a simulated enterprise network.

The combination of host-based firewall rules, user-specific permissions, and network-based access controls demonstrated how layered security can protect sensitive resources while maintaining authorized business operations.

## Lessons Learned

Through this project, I strengthened my understanding of how network segmentation, firewall rules, access permissions, and extended ACLs work together to support organizational security.

I also learned the importance of validating both permitted and denied activities rather than assuming that a configuration is effective simply because it has been implemented.

Security controls must be evaluated according to their intended scope, operational requirements, and potential limitations.

## Skills Demonstrated

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 addressing and subnetting
- Wildcard masks
- Network segmentation
- Host-based firewall configuration
- Extended access control lists
- User account and permission management
- Network connectivity testing
- Technical troubleshooting
- Security control verification
- Technical documentation

## Future Enhancements

- Replace unencrypted FTP with a secure file transfer protocol such as SFTP.
- Evaluate HTTPS as an alternative to unencrypted HTTP.
- Implement additional network isolation controls.
- Evaluate more restrictive default-deny ACL configurations.
- Explore centralized logging and security monitoring.
- Develop a repeatable network security validation checklist.
- Explore AI-assisted security log analysis using sanitized lab data.

## Supporting Evidence and Documentation

Configuration screenshots and security testing results were captured during the authorized academic lab.

The supporting evidence includes 12 screenshots documenting firewall configurations, network connectivity testing, FTP permissions, extended ACL implementation, interface verification, and security control validation.

[View Supporting Evidence and Screenshots](./screenshots/README.md)

## Academic and Ethical Notice

This project is based on hands-on learning completed during my Bachelor of Science in Cybersecurity program at Southern New Hampshire University.

All activities were conducted within an authorized educational lab environment. This documentation is an original professional summary and does not reproduce restricted course instructions, credentials, or proprietary lab materials.

---

**Author:** Jennifer D. Allen

**Category:** Network Security

**Project Status:** Completed

**Portfolio Established:** December 2026

[Return to Cybersecurity Portfolio](../../README.md)

*Building knowledge. Developing skills. Securing the future.*
