# Cloud DFIR Lab – AWS EC2, Auditd, and File System Forensics

## Overview
This project demonstrates a cloud-based Digital Forensics and Incident Response (DFIR) workflow 
using AWS EC2 and Linux audit logging. The lab simulates malicious file modifications, monitors 
file system activity, and correlates forensic artifacts with audit logs.

The goal is to show practical DFIR skills relevant to SOC, cloud security, and incident response roles.

---

## Environment
- Cloud Platform: AWS EC2
- OS: Amazon Linux
- Access: SSH key-based authentication
- Logging: auditd
- Cryptography: OpenSSL (AES-256-CBC)
- Metadata Service: IMDSv2

---

## Lab Objectives
- Secure EC2 access using SSH hardening and IMDSv2
- Perform basic cloud instance and volume lifecycle actions
- Simulate malicious file modification activity
- Monitor file access and changes using auditd
- Correlate audit logs with file system events
- Demonstrate DFIR-style evidence handling

---

## Investigation Workflow

1. Verified EC2 identity and IAM role using instance metadata
2. Hardened SSH access and validated key-based authentication
3. Managed EC2 instance and EBS volume lifecycle events
4. Created a controlled DFIR working directory
5. Analyzed encrypted files and recovered contents
6. Installed and configured auditd
7. Applied audit rules to monitor file write and access events
8. Simulated malicious file modifications
9. Retrieved and analyzed audit logs to confirm activity
10. Cleaned up audit rules after investigation

---

## Screenshots
All investigation steps are documented with numbered screenshots in the `screenshots/` directory.

---

## Security & Data Handling
All EC2 instances, volumes, and related cloud resources used in this lab were terminated 
after completion of the investigation.

Any IP addresses or identifiers shown in screenshots belong to decommissioned resources 
and are no longer reachable.

---

## Skills Demonstrated
- Cloud DFIR fundamentals
- AWS EC2 security awareness
- Linux file system forensics
- Audit log analysis (auditd / ausearch)
- Incident-style investigation workflow
- Secure cloud resource lifecycle handling