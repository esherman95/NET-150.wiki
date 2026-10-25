# Summary
Using OSPF to automatically configuring netowork.
# Helpful Stuff
## Commands
- `router ospf 1` - enable osfp mode for cli on router, must be done in config mode
- `network [network address] [wildcard mask] area [#]` - tell the router to use OSPF on a LAN
## Troubleshooting
- I used the wrong command in one of the router CLIs, I had to restart the entire configuration because nothing could connect to each other