# nordvpn.service – Auto Connect NordVPN on Headless Debian Server

This `systemd` unit automatically logs into and connects NordVPN on boot using a persistent token. It is built for headless Debian-based systems.

## Requirements

- Debian or Debian-based distro (e.g., Debian, Ubuntu)
- [NordVPN CLI installed](https://nordvpn.com/download/linux/)
- A user added to the `nordvpn` group
- A valid [NordVPN token](https://support.nordvpn.com/hc/en-us/articles/20286980309265-How-to-log-in-to-NordVPN-without-a-GUI-using-a-token)

## Usage

1. Copy `nordvpn.service` to `/etc/systemd/system/`

2. Edit and set:
   - `VPN_TOKEN`
   - `VPN_GROUP` (e.g., `p2p`, `standard`)
   - `VPN_COUNTRY` (e.g., `us`, `de`)

3. Restrict access to your NordVPN token:

```bash
sudo chmod 600 /etc/systemd/system/nordvpn.service
sudo chown root:root /etc/systemd/system/nordvpn.service
```

4. Run:

```bash
sudo systemctl daemon-reload
sudo systemctl enable nordvpn.service
sudo systemctl start nordvpn.service
```
## Status & Logs

Check VPN connection:

```bash
nordvpn status
journalctl -xeu nordvpn.service
```

## License

This project is licensed under the MIT License.  
See the [LICENSE](LICENSE) file for details.

## Author

Created by [Stef @ Stef & Terminal](https://stefandterminal.me).  
Questions or improvements? Feel free to open an issue or PR.