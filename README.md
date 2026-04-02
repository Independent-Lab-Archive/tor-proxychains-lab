# tor-proxychains-lab
Routing traffic through Tor using proxychains in an isolated Parrot OS lab environment

# Tor + Proxychains Lab

## Overview
This lab demonstrates routing traffic through Tor using proxychains in a controlled Parrot OS environment.

## Tools Used
- Tor
- Proxychains4
- curl
- Parrot OS

## Setup

Start Tor service:
sudo systemctl start tor

Verify status:
sudo systemctl status tor

Edit proxychains config:
sudo vi /etc/proxychains.conf

Ensure SOCKS5 is set:
socks5 127.0.0.1 9050

## Test

Run:
proxychains4 curl ifconfig.me

Expected:
- IP address is different from local machine
- Traffic routed through Tor network

## Notes
- Avoid using proxychains with GUI browsers like Firefox
- Use proxychains mainly for CLI tools

## Learning Outcome
- Understood how Tor routes traffic
- Learned how proxychains enforces proxy usage
- Practiced safe lab testing in isolated environment
