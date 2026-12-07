# VPS Security Hardening Guide

**Environment:** Ubuntu/Debian VPS\
**Deployment platform:** Any\
**Purpose:** Secure SSH access, configure the firewall, enable Fail2Ban,
and safely reboot the VPS.

> **Important:** Run these commands carefully. Keep your current
> root/web-console session open until you have verified that SSH key
> login works in a second terminal. A firewall or SSH mistake can lock
> you out of the server.

------------------------------------------------------------------------

## 1. Before you begin

Replace the placeholders in this guide with your own values:

-   `dan` --- the non-root administrator username created below.
-   `YOUR_VPS_IP` --- your VPS public IP address.
-   `22` --- the default SSH port. If your server uses a different SSH
    port, adjust the firewall rule accordingly.

The commands below assume an Ubuntu/Debian-based Hostinger VPS.

## 2. Update the server

Log in through the Hostinger Web Console as `root`.

``` bash
apt update && apt upgrade -y
```

This refreshes package information and installs available updates. If
the package manager indicates that a reboot is required, complete the
remaining steps first and reboot at the end.

## 3. Create a non-root administrator

Create a dedicated user:

``` bash
adduser dan
```

Enter a strong password twice. You can press **Enter** to skip the
optional profile details, then confirm with `Y`.

Add the user to the `sudo` group:

``` bash
usermod -aG sudo dan
```

Verify group membership:

``` bash
id dan
```

The output should include `sudo`.

Switch to the new account:

``` bash
su - dan
```

From this point onward, use the `dan` account for SSH administration and
prefix administrative commands with `sudo`.

## 4. Generate an SSH key on your computer

Run these commands on your **own computer**, not on the VPS.

Generate an Ed25519 key pair:

``` bash
ssh-keygen -t ed25519 -C "my laptop"
```

Press **Enter** to use the default file location. Set a passphrase if
possible; it adds protection if your private key is copied or stolen.

Display the public key:

``` bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete line beginning with `ssh-ed25519`.

> **Security warning:** Copy only the public key (`id_ed25519.pub`) to
> the VPS. Never share or upload your private key (`id_ed25519`).

## 5. Add the public key to the VPS

In the Hostinger Web Console, make sure you are logged in as `dan`.

Create the SSH directory:

``` bash
mkdir -p ~/.ssh
```

Open the authorized keys file:

``` bash
nano ~/.ssh/authorized_keys
```

Paste the public key as one complete line. Save with **Ctrl+O**, press
**Enter**, and exit with **Ctrl+X**.

Set the required permissions:

``` bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## 6. Test SSH key login

On your own computer, open a terminal and connect:

``` bash
ssh dan@YOUR_VPS_IP
```

For example:

``` bash
ssh dan@179.66.155.35
```

On the first connection, verify the host fingerprint and type `yes` if
it is correct.

Once connected, verify that the account has administrative access:

``` bash
sudo whoami
```

Expected output:

``` text
root
```

**Do not continue until key-based login and `sudo` both work.**

## 7. Harden SSH configuration

Keep your current working SSH session open. Create a dedicated SSH
configuration drop-in:

``` bash
sudo nano /etc/ssh/sshd_config.d/00-lockdown.conf
```

Add these settings:

``` text
PubkeyAuthentication yes
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Save with **Ctrl+O**, press **Enter**, and exit with **Ctrl+X**.

### Validate the SSH configuration

Check for syntax errors:

``` bash
sudo sshd -t
```

No output means the syntax check passed. If an error appears, fix it
before reloading SSH.

Check the effective settings:

``` bash
sudo sshd -T | grep -Ei 'pubkeyauthentication|permitrootlogin|passwordauthentication|kbdinteractiveauthentication'
```

Expected values:

``` text
pubkeyauthentication yes
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
```

If the effective values do not match, do not reload SSH yet. Check for
conflicting settings in `/etc/ssh/sshd_config` and the files under
`/etc/ssh/sshd_config.d/`.

### Apply the SSH changes

On Ubuntu/Debian:

``` bash
sudo systemctl reload ssh
```

If reload is unsupported on your system, use:

``` bash
sudo systemctl restart ssh
```

Open a **second terminal window on your computer** and test again:

``` bash
ssh dan@YOUR_VPS_IP
```

Then run:

``` bash
sudo whoami
```

It should return `root`.

Keep the original session open until this second login succeeds. Only
then should you close the original session.

## 8. Configure UFW firewall

Check the current firewall status:

``` bash
sudo ufw status verbose
```

Allow SSH **before enabling UFW**. For the default SSH port:

``` bash
sudo ufw allow 22/tcp
```

You can also use the OpenSSH application profile if it is present:

``` bash
sudo ufw allow OpenSSH
```

Allow web traffic for Dockploy's public HTTP/HTTPS routing:

``` bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable the firewall:

``` bash
sudo ufw enable
```

Confirm with `y` when prompted.

Verify the rules:

``` bash
sudo ufw status numbered
```

At minimum, confirm that your actual SSH port, TCP port `80`, and TCP
port `443` are allowed.

> **Dockploy note:** Dockploy commonly uses a reverse proxy to route
> public web traffic to deployed applications. Keep ports `80` and `443`
> reachable. Do not expose application or database ports publicly unless
> you have a specific requirement and have secured access to them. If
> Dockploy or another service uses additional public ports, review those
> requirements before enabling UFW. Also check whether Hostinger's
> external firewall has separate rules; UFW and the provider firewall
> are independent layers.

## 9. Install and enable Fail2Ban

Install Fail2Ban:

``` bash
sudo apt update
sudo apt install fail2ban -y
```

Create a local SSH jail configuration:

``` bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

Add:

``` ini
[sshd]
enabled = true
```

On Debian 12, if authentication logs are collected through systemd
journal rather than `/var/log/auth.log`, use:

``` ini
[sshd]
enabled = true
backend = systemd
```

Save and exit.

Enable and start Fail2Ban:

``` bash
sudo systemctl enable --now fail2ban
```

Check the service:

``` bash
sudo systemctl status fail2ban --no-pager
```

Check the SSH jail:

``` bash
sudo fail2ban-client status sshd
```

The jail should be listed and show its status, including failed attempts
and banned IPs.

> Keep your working SSH session open while testing. If your own IP is
> accidentally banned, use the Hostinger Web Console to investigate and
> recover access.

## 10. Reboot the VPS

Once SSH, firewall, and Fail2Ban checks have passed:

``` bash
sudo reboot
```

The current connection will close. Wait for the VPS to restart, then
reconnect from your computer:

``` bash
ssh dan@YOUR_VPS_IP
```

Verify administrative access:

``` bash
sudo whoami
```

Expected output:

``` text
root
```

## 11. Final security verification checklist

Run these checks after reconnecting:

``` bash
# Confirm the current user
whoami

# Confirm sudo access
sudo whoami

# Confirm SSH effective settings
sudo sshd -T | grep -Ei 'pubkeyauthentication|permitrootlogin|passwordauthentication|kbdinteractiveauthentication'

# Confirm firewall rules
sudo ufw status verbose

# Confirm Fail2Ban service
sudo systemctl status fail2ban --no-pager

# Confirm SSH jail
sudo fail2ban-client status sshd

# Check for a pending reboot indicator (if the file exists)
test -f /var/run/reboot-required && echo "Reboot required" || echo "No reboot flag"
```

Expected security posture:

-   A dedicated non-root administrator account exists.
-   The administrator account can use `sudo`.
-   SSH key authentication is enabled and tested.
-   Direct root SSH login is disabled.
-   SSH password and keyboard-interactive authentication are disabled.
-   UFW allows the actual SSH port and required web ports.
-   Fail2Ban is running and its SSH jail is enabled.
-   You can reconnect after a reboot.

## 12. Recovery if SSH access stops working

If SSH login fails:

1.  Do not repeatedly change settings without checking the cause.

2.  Open the Hostinger VPS **Web Console**.

3.  Check the SSH service and configuration:

    ``` bash
    sudo sshd -t
    sudo systemctl status ssh --no-pager
    ```

4.  Check firewall rules:

    ``` bash
    sudo ufw status numbered
    ```

5.  If needed, use Hostinger's **Reset SSH Configuration** or **Reset
    Firewall Configuration** recovery option from the VPS settings.

Do not disable the firewall or restore password-based root access as a
routine fix. Use the provider console to repair the specific
configuration issue.

------------------------------------------------------------------------

## Important operational notes for Dockploy

-   Keep public HTTP/HTTPS access available on ports `80` and `443` when
    using Dockploy's reverse proxy.
-   Do not assume every container port needs to be opened on the VPS
    firewall. Prefer private Docker networking and reverse-proxy
    routing.
-   Avoid exposing PostgreSQL, Redis, Docker daemon, or internal
    application ports directly to the public internet.
-   Back up important application data, persistent volumes, and database
    data before making major server or firewall changes.
-   SSH hardening, UFW, and Fail2Ban improve server security, but they
    do not prove that a previously compromised VPS is clean. If the VPS
    was suspended for suspected malware or compromise, follow
    Hostinger's incident guidance, inspect the system, rotate
    credentials and secrets, and consider rebuilding from a trusted
    image if compromise cannot be ruled out.

**Document note:** This guide records the hardening steps and
verification commands. It is not a guarantee that the VPS is fully
secure; review the firewall and Dockploy deployment requirements for
your actual environment.
