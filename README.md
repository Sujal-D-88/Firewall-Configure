# Firewall Configuration Dashboard

An educational web-based firewall management system designed to teach network security concepts and firewall configuration principles.

## Overview

This project provides an interactive dashboard for managing firewall rules, monitoring network threats, and learning about network security best practices. It demonstrates how to configure and manage firewall rules across different operating systems.

## Features

- **Firewall Rules Management**
  - Add, view, and delete firewall rules
  - Configure protocol (TCP, UDP, ICMP)
  - Set port numbers and traffic direction
  - Define allow/block actions

- **Threat Detection & Monitoring**
  - Real-time threat visualization
  - Severity classification (High, Critical)
  - Threat source tracking
  - Block status monitoring

- **Statistics Dashboard**
  - Total rules count
  - Allow rules tracking
  - Block rules tracking
  - Threats blocked counter

- **Configuration Export**
  - Download firewall configuration
  - Platform-specific commands
  - Supports Windows, Linux, and macOS

## How to Use

1. **Add a Rule**: Click "Add Rule" button to create a new firewall rule
   - Select protocol (TCP/UDP/ICMP)
   - Enter port number
   - Choose direction (Inbound/Outbound)
   - Select action (Allow/Block)
   - Add description

2. **View Rules**: All configured rules are displayed in the table format

3. **Delete Rule**: Click the trash icon to remove a rule

4. **Monitor Threats**: Check the Recent Threats panel for detected security incidents

5. **Download Configuration**: Export your firewall settings for implementation

## Installation & Deployment

### Local Setup
1. Download the HTML file
2. Open `index.html` in your web browser
3. No installation or server required

### Deploy to Vercel
1. Create a GitHub repository
2. Upload the HTML file
3. Connect to Vercel at https://vercel.com
4. Deploy (automatic)

## Technical Stack

- **Frontend**: HTML5, Vanilla JavaScript
- **Styling**: Tailwind CSS
- **Icons**: Font Awesome
- **Deployment**: Vercel (serverless)

## Project Context

This dashboard was created as an educational tool to demonstrate firewall configuration concepts. It covers:

- Network vulnerability protection
- Firewall rule configuration
- Threat detection principles
- Security policy management

## Authors

- **Aryaa Deshmukh**
- **Sharvari Mainde**
- **Sujal Kothale**

## License

Educational Use Only

## Disclaimer

This is an educational dashboard for learning purposes. It demonstrates firewall concepts but does not perform actual network operations or packet filtering. For production firewall configuration, use your operating system's native firewall management tools:

- Windows: Windows Defender Firewall
- Linux: UFW (Uncomplicated Firewall) or iptables
- macOS: pfctl

## Support

For questions or improvements, please reach out to the project authors.
