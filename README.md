# TLS Automation with Nginx and Let's Encrypt

This repository provides a reliable, repeatable method for obtaining and managing TLS certificates for a self-managed VM using Docker, Nginx, and Let's Encrypt (Certbot).

## Features

- **Automated Certificate Issuance**: A simple script handles the initial "chicken and egg" problem of requiring a certificate before Nginx can start.
- **Auto-Renewal**: The Certbot container runs as a sidecar, automatically renewing certificates before they expire.
- **Separation of Concerns**: Infrastructure (certificates) is managed separately from the application content (Nginx) using Docker volumes.
- **Hardened Security**: Pre-configured for an **"A" grade** on SSL Labs, using modern TLS protocols and secure ciphers.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.
- A VM with a public IP and a domain (e.g., `labXXX.kasetsart.university`) pointing to it.
- Ports 80 and 443 open on your VM's firewall.

## Usage

1. **Clone this repository**:
   ```bash
   git clone https://github.com/your-username/tls-automation.git
   cd tls-automation
   ```

2. **Configure your domain**:
   - Open `init-letsencrypt.sh` and change `domains=(example.com)` to your domain.
   - Open `nginx/conf.d/default.conf` and replace all instances of `example.com` with your domain.
   - (Optional) Add your email to `init-letsencrypt.sh` for Let's Encrypt expiration notifications.

3. **Run the initialization script**:
   ```bash
   ./init-letsencrypt.sh
   ```
   This script will:
   - Create a temporary "dummy" certificate.
   - Start Nginx.
   - Request the real certificate from Let's Encrypt.
   - Replace the dummy certificate with the real one.
   - Reload Nginx.

4. **Verify**:
   Visit `https://your-domain` in your browser.

## Separation of Infrastructure and Content

By using Docker volumes, Nginx is not coupled to the specific certificate provider. The certificates are stored in a common volume (`./data/certbot/conf`), and Nginx simply reads them from a standard path. This makes it easy to swap providers or move the setup to another VM without changing the Nginx container itself.

## SSL Labs Test

To verify the configuration:
1. Go to [SSL Labs Server Test](https://www.ssllabs.com/ssltest/).
2. Enter your domain.
3. You should receive an **"A" grade**.
<img width="1088" height="531" alt="Screenshot from 2026-04-10 08-53-31" src="https://github.com/user-attachments/assets/d2a82c23-2626-4006-9f7f-814ccf2c3a77" />
