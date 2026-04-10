# Best Practices for TLS Certificate Management

Managing TLS certificates for self-managed VMs requires a balance between security, automation, and reliability. This document outlines the best practices implemented in this project.

## 1. Where to Store Public and Private Keys?

- **Never Commit Private Keys**: The `data/certbot/` directory should be included in `.gitignore`. Private keys should never be stored in version control.
- **Use Volumes for Persistence**: Store keys in a persistent volume (e.g., a named Docker volume or a specific directory on the host like `/srv/ssl`) rather than inside the container's ephemeral storage.
- **Filesystem Permissions**: Ensure that the private key file (`privkey.pem`) is only readable by the root user or the specific user running the web server service.
- **Separate from Application Code**: Keep certificate management separate from your application code. This allows you to update your application without affecting the TLS setup and vice versa.

## 2. Managing Renewal

- **Automate Renewal**: Use a sidecar container or a cron job to run `certbot renew` regularly (twice a day is common).
- **Reload Web Server**: Simply renewing the certificate is not enough; the web server (Nginx) must be signaled to reload the new certificate from disk.
- **Monitoring**: Set up an email for Let's Encrypt notifications to receive alerts if a certificate is nearing expiration and has failed to renew automatically.
- **Staging for Testing**: Use the Let's Encrypt staging environment (`--staging`) when testing your automation scripts to avoid hitting rate limits on the production API.

## 3. Separation of Concerns

- **Infrastructure vs. Content**: The web server configuration should refer to a generic path for certificates (e.g., `/etc/letsencrypt/live/domain/fullchain.pem`). This decouples the web server from the method used to obtain the certificates (Certbot, manual purchase, internal CA, etc.).
- **Consistent Paths**: Use standard folder structures (like those provided by Certbot) to make it easier for other tools or administrators to find and manage the certificates.

## 4. Hardening and Performance

- **Modern Protocols**: Only enable TLS 1.2 and 1.3. Disable older protocols (SSLv3, TLS 1.0, 1.1) which are vulnerable.
- **HSTS (HTTP Strict Transport Security)**: Inform browsers to only interact with your site via HTTPS.
- **OCSP Stapling**: Improve performance and privacy by having the web server provide the certificate status to the browser.
- **Strong Diffie-Hellman Parameters**: Use a custom `dhparam.pem` (2048 or 4096 bits) to ensure perfect forward secrecy for older clients that don't support modern EC-based exchange.
