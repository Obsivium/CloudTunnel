# CloudTunnel

A Linux command-line utility that runs a Playit.gg agent and updates an existing Cloudflare DNS SRV record when it detects tunnel output. Intended for local services such as Minecraft servers that need a domain pointing to a Playit tunnel.

**Status: alpha (0.0.3).** Tunnel output parsing and DNS updates may require adjustment for your environment. This project is independent of Cloudflare and Playit.gg.

![CloudTunnel terminal demo](demo.gif)

## Requirements

- Linux with Python 3.9 or later, `pip`, `venv`, and `wget`.
- A Playit.gg account and a tunnel configured for your local service.
- A Cloudflare-managed zone with an existing SRV record.
- A Cloudflare API token with zone DNS read/edit access for that zone.

The architecture menu supports amd64, i686, armv7, and aarch64 binaries. The script downloads Playit agent **v0.15.26**; it does not automatically track newer releases.

## Setup

```sh
git clone https://github.com/Obsivium/CloudTunnel.git
cd CloudTunnel
python3 -m venv .venv
. .venv/bin/activate
python -m pip install requests
python main.py
```

On the first run:

1. Enter the Cloudflare zone ID and API token.
2. Select an existing SRV record from the returned records. The script does not create one.
3. Select the system architecture.
4. Complete the Playit account login when prompted. Configure the tunnel in Playit to match the service you intend to expose.

Subsequent runs reuse `credentials.txt` and the downloaded agent in the current directory. Run from the repository root.

## Behavior and limitations

The script watches the agent's standard output for lines containing `=>`, extracts a target and port, and patches the selected SRV record. It depends on that output format and does not verify end-to-end connectivity. It does not configure your local game server or create arbitrary DNS records.

If setup cannot find an SRV record, create one in Cloudflare and check the token's zone permissions. If DNS updates fail, inspect the HTTP response printed in the terminal. Verify the resulting SRV target and port in Cloudflare before relying on them.

`credentials.txt` contains the API token in plain text. Keep it private and out of version control. Restrict its permissions after creation, for example with `chmod 600 credentials.txt`.

## License

[GNU GPL v3](LICENSE).
