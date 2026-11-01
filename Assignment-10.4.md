# Summary
This lab was about configuring a network with DHCP and using packet sniffers to look through traffic.
# Useful Stuff
## Commands
- `ip dhcp excluded-address [ip address]`
- `ip dhcp excluded-address [ip address start] [ip address end]`
- `ip dhcp pool [pool name]` to create and enter configuration for dhcp pool
- `network [network address] [subnet mask]` to define the network
- `default-router [ip address]`
- `dns-server [ip address]` if a dns server is needed
- `show ip dhcp pool` to show full dhcp configuration
## Sniffer
### Configuration
- Connect a sniffer between a router and device
- Configure port to sniff (not needed if using 2-way sniffer)
- Set protocols to sniff for
- If 2-way sniffing is needed, but not using 2-way sniffer, configure second connected to first with cross-over cable and sniffing different direction.
### Legitimate Reasons to use
- Looking for attacks coming into network
- Troubleshooting network problems
# Troubleshooting
- None