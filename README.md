# WordPress Secure VPS Deployment (DevOps Lab)

## Overview
Infrastructure-focused deployment of WordPress on Ubuntu Server using Nginx, PHP-FPM, and MariaDB.

This project demonstrates real-world DevOps practices including security hardening, migration workflows, and server optimization.

## Stack
- Ubuntu Server
- Nginx Web Server
- PHP 8.3 FPM
- MariaDB
- Fail2ban
- UFW Firewall

## Key Features
- Manual WordPress deployment
- Secure Nginx configuration
- XMLRPC protection
- Login brute-force mitigation with Fail2ban
- WordPress migration simulation (Port 8080 instance)
- Secure file permissions

## Security Measures
- wp-config.php hardened
- Secure HTTP headers
- Firewall rules applied
- Access log monitoring

## Migration Scenario
A second WordPress instance was deployed to simulate a production migration workflow:
- Database backup & restore
- Virtual host creation
- URL rewriting adjustments

