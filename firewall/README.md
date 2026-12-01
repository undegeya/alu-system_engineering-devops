# Firewall

## Task 0: Block All Incoming Traffic But

This task configures UFW (Uncomplicated Firewall) on web-01.

### Requirements

Block all incoming traffic except the following TCP ports:

- 22 (SSH)
- 443 (HTTPS)
- 80 (HTTP)

### Firewall Configuration

- Install UFW.
- Set the default incoming policy to deny.
- Set the default outgoing policy to allow.
- Allow SSH, HTTPS, and HTTP traffic.
- Enable the firewall.

### Verification

Run the following command to check the firewall status:

```bash
sudo ufw status verbose
```

### Answer File

`0-block_all_incoming_traffic_but`

