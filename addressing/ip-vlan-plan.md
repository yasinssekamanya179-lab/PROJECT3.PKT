# IP & VLAN Plan
## VLANS
- Site A VLAN 20: 10.0.1.0/26
- Site A VLAN 30: 10.0.1.64/27
- Site A VLAN 40: 10.0.1.96/29
- Site B VLAN 50: 10.0.2.0/26
- Site B VLAN 60: 10.0.2.64/26

## WAN & TUNNEL
- Core A - DSW1: 10.0.1.104/30
- Core A - ISP:100.0.2.0/30
- ISP - Core B: 100.0.2.4/30
- GRE Tunnel: 10.0.2.132/30(.133 / .134)
