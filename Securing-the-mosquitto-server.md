# Securing the Mosquitto server

A good step by step tutorial on this topic is [this article](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-the-mosquitto-mqtt-messaging-broker-on-ubuntu-18-04-quickstart). It works good if you run the mosquitto server under the root user. If not you have to change permissions for the letsencrypt folders.

```
# Port to use for the default listener.
listener 1883
allow_anonymous false
password_file /etc/mosquitto/password

listener 8883
allow_anonymous false
password_file /etc/mosquitto/password
cafile /etc/ssl/certs/DST_Root_CA_X3.pem
certfile /etc/letsencrypt/live/demo.vscp.org/fullchain.pem
keyfile /etc/letsencrypt/live/demo.vscp.org/privkey.pem

listener 9001
protocol websockets
allow_anonymous false
password_file /etc/mosquitto/password
websockets_log_level all

listener 9901
protocol websockets
allow_anonymous false
password_file /etc/mosquitto/password
websockets_log_level all
cafile /etc/ssl/certs/DST_Root_CA_X3.pem
certfile /etc/letsencrypt/live/demo.vscp.org/fullchain.pem
keyfile /etc/letsencrypt/live/demo.vscp.org/privkey.pem
```

If you have previously setup a webserver like nginx it is perfectly fine to use the certificates form this setup.  Just remember to set the hook described in  the link above so that the mosquitto server gets restarted when the certificates is updated.


# Fixing Mosquitto Permission Errors for Logs and Let's Encrypt Certificates

Even when started as `root`, Mosquitto immediately drops its root privileges to the unprivileged **`mosquitto` user**, which is denied permission to access both custom log files and Let's Encrypt SSL certificates.

Specifically, two permission errors block startup:
1. **`Unable to open log file /var/log/mosquitto/mqtt.log for writing`** (The configuration specifies `mqtt.log` rather than `mosquitto.log`).
2. **`Unable to load CA certificates. Check cafile "/etc/letsencrypt/live/vscp4.vscp.org/chain.pem": Permission denied`** (Let's Encrypt restricts `/etc/letsencrypt/live/` and `/archive/` to `root` by default).

## 1. Fix the Log File Permissions

Give the `mosquitto` user ownership of the log directory and custom log file:

```bash
chown -R mosquitto:mosquitto /var/log/mosquitto/
```

## 2. Fix Let's Encrypt Certificate Permissions (Recommended Approach)

Do **not** run `chmod` on `/etc/letsencrypt/` directly, as Certbot resets permissions during renewals and opening those folders weakens system security. Instead, copy the certificates to Mosquitto's directory using a Certbot deploy hook so they update automatically on renewal.

### Step 1: Create a certs folder for Mosquitto and copy the files

```bash
mkdir -p /etc/mosquitto/certs
cp /etc/letsencrypt/live/vscp4.vscp.org/fullchain.pem /etc/mosquitto/certs/
cp /etc/letsencrypt/live/vscp4.vscp.org/privkey.pem /etc/mosquitto/certs/
cp /etc/letsencrypt/live/vscp4.vscp.org/chain.pem /etc/mosquitto/certs/
chown -R mosquitto:mosquitto /etc/mosquitto/certs
chmod 600 /etc/mosquitto/certs/*.pem
```

### Step 2: Update your `mosquitto.conf` paths

Point your TLS paths to `/etc/mosquitto/certs/` instead of `/etc/letsencrypt/live/vscp4.vscp.org/`:

```text
cafile /etc/mosquitto/certs/chain.pem
certfile /etc/mosquitto/certs/fullchain.pem
keyfile /etc/mosquitto/certs/privkey.pem
```

### Step 3: Automate future renewals

Create a Certbot deploy hook so Mosquitto always receives updated certificates after renewal:

```bash
cat << 'EOF' > /etc/letsencrypt/renewal-hooks/deploy/mosquitto.sh
#!/bin/bash
cp /etc/letsencrypt/live/vscp4.vscp.org/fullchain.pem /etc/mosquitto/certs/
cp /etc/letsencrypt/live/vscp4.vscp.org/privkey.pem /etc/mosquitto/certs/
cp /etc/letsencrypt/live/vscp4.vscp.org/chain.pem /etc/mosquitto/certs/
chown -R mosquitto:mosquitto /etc/mosquitto/certs
chmod 600 /etc/mosquitto/certs/*.pem
systemctl restart mosquitto
EOF
chmod +x /etc/letsencrypt/renewal-hooks/deploy/mosquitto.sh
```

## 3. Restart and Verify

Reset the systemd failure counter and start the service:

```bash
systemctl reset-failed mosquitto
systemctl start mosquitto
systemctl status mosquitto
```
