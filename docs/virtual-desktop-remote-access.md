# Case study: remote Virtual Desktop

A Meta Quest 3 on mobile data could see a Mac at home but not connect to it. The mobile carrier looked responsible. Packet captures showed that the connection attempts did reach the router, where three configuration faults were found.

[Overview](../README.md) · [Troubleshooting](../TROUBLESHOOTING.md) · [Network](network-and-access.md)

> Solved in August 2026 with OPNsense 26.7 and Virtual Desktop Streamer 1.34.18. The port forwards were an experiment and have since been disabled.

## Setup

| Part | Configuration |
| --- | --- |
| Headset | Meta Quest 3 on a phone hotspot, behind the carrier's NAT |
| Router | OPNsense with a public IPv4 address, default deny between networks |
| Computer | MacBook Pro with Virtual Desktop Streamer, `192.168.10.10` |
| Ports | TCP 38810, 38820, 38830 and 38840, as [documented by Virtual Desktop](https://www.vrdesktop.net/) |

## Finding the fault

The headset listed the Mac, probably through the vendor's cloud, to which the Mac kept an open connection. Only the direct connection failed. The path was checked step by step:

| Question | Command | Result |
| --- | --- | --- |
| Is the application listening? | `lsof -nP -iTCP -sTCP:LISTEN \| grep 388` | Yes |
| Do packets reach the router? | `tcpdump -ni pppoe0 'tcp portrange 38810-38840'` | **Yes** |
| Which address does the alias hold? | `pfctl -t HOST_MAC -T show` | Two instead of one |
| Is there a rule that lets them pass? | `pfctl -sr \| grep 388` | No |

The capture on the WAN interface was the turning point. It moved the search from the carrier to the router's own configuration.

## The three faults

1. **Changed outbound port.** The Mac kept a connection to the vendor's cloud from port `38810`. The router's outbound NAT replaced that port, which probably broke the connection setup. A static-port rule preserves it.
2. **Two addresses in one alias.** The firewall distributed connections between both, and one of them belonged to no device. The alias now holds exactly one address.
3. **Missing pass rules.** The port forwards were set to `Manual`, which creates no matching firewall rule. They looked complete, while the default-deny policy dropped the traffic silently. `Register rule` creates the rule as well. [OPNsense documentation](https://docs.opnsense.org/manual/nat.html#filter-rule-association)

All three were corrected before the successful test, so their individual effect was not measured.

## Testing without the headset

A temporary web server on the Mac separates network faults from application faults:

```sh
cd "$(mktemp -d)" && python3 -m http.server 38810
```

Opening `http://<public address>:38810` from a phone on mobile data shows whether the path works. The test must come from outside, because the same request from the home network takes a different route. The empty directory matters: the server publishes everything in it.
