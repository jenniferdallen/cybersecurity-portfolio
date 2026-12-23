# Windows System Hardening Using Group Policy

### Jennifer D. Allen | Cybersecurity Portfolio

![Windows Security](https://img.shields.io/badge/Windows_Security-003399?style=for-the-badge)
![Group Policy](https://img.shields.io/badge/Group_Policy-4169E1?style=for-the-badge)
![System Hardening](https://img.shields.io/badge/System_Hardening-002366?style=for-the-badge)

## Project Overview

This project demonstrates my hands-on experience with Windows system hardening through Group Policy configuration in a controlled virtual lab environment.

The objective was to strengthen workstation security by implementing administrative restrictions, reducing unauthorized configuration changes, and limiting unnecessary system functionality.

## Project Environment

- Windows workstation
- GNS3 virtual lab environment
- Windows Group Policy
- Authorized academic lab

## Project Objectives

- Implement Windows security configurations.
- Restrict access to selected administrative functions.
- Apply endpoint hardening techniques.
- Understand the relationship between security policies and organizational risk.
- Document technical configurations and their security implications.

## Security Configurations Implemented

| Group Policy Configuration | Security or Administrative Purpose |
|---|---|
| Hide specified Control Panel items | Restricts access to selected system configuration settings. |
| Remove Task Manager | Limits access to process management functionality. |
| Remove Recycle Bin icon from desktop | Restricts direct desktop access to the Recycle Bin. |
| Disable delete notifications on all volumes | Modifies storage-level delete notification (TRIM) behavior. |
| Turn off printing over HTTP | Disables an unnecessary network printing capability. |

## Implementation Process

1. Accessed the Windows workstation within the virtual lab environment.
2. Navigated to the appropriate Group Policy settings.
3. Identified the required administrative configurations.
4. Configured the five designated policies.
5. Captured screenshots documenting the configurations.
6. Completed technical documentation of the implemented changes.

## Security Principles Demonstrated

- System hardening
- Least privilege
- Administrative controls
- Endpoint security
- Configuration management
- Attack surface reduction
- Security documentation

## Project Outcome

Successfully configured five Windows Group Policy settings within an authorized virtual lab environment.

This project strengthened my understanding of how centralized security policies can support workstation management, organizational security requirements, and consistent system configurations.

## Lessons Learned

Through this project, I gained practical experience navigating Windows Group Policy and understanding how administrative configurations influence workstation behavior.

I also learned that security configurations must be evaluated against organizational requirements, operational needs, and potential risks. Not every administrative restriction directly improves security, and some controls may introduce usability trade-offs.

## Skills Demonstrated

- Windows system administration
- Group Policy configuration
- Endpoint hardening
- Technical troubleshooting
- Security control implementation
- Technical documentation

## Future Enhancements

- Verify effective policies using gpresult.
- Compare configurations against Microsoft security baselines.
- Explore additional endpoint security controls.
- Document security and usability trade-offs.
- Develop a repeatable Windows hardening checklist.

## Supporting Evidence and Documentation

Additional documentation describing the Group Policy configurations implemented during this project is available below.

[View Group Policy Configuration Evidence](./screenshots/README.md)

Supporting screenshots are pending review for public sharing.


## Academic and Ethical Notice

This project is based on hands-on learning completed during my Bachelor of Science in Cybersecurity program at Southern New Hampshire University.

All activities were conducted within an authorized educational lab environment. This documentation is an original professional summary and does not reproduce restricted course instructions, credentials, or proprietary lab materials.

---

**Author:** Jennifer D. Allen

**Category:** Windows System Hardening

**Project Status:** Completed

**Portfolio Established:** December 2026
