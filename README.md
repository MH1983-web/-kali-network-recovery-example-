# Kali Linux VirtualBox Network Recovery — Windows Host Troubleshooting

A beginner guide for **Kali Linux connected to VirtualBox NAT but unable to reach the internet**. Work out whether the fault is in the Windows host, guest adapter, routing or DNS before changing configuration.

This is a diagnosis guide, not an automatic repair tool. Commands below read network state or make ordinary connectivity requests; they do not flush routes, erase firewall rules or reset Windows networking. Exact adapter names and addresses depend on your installation. A failed ping alone does not identify a fault because ICMP can be filtered.

## Start with the host

1. Confirm that the Windows host can open a known HTTPS website in its browser.
2. Open Command Prompt and run:

```bat
ipconfig /all
```

Read the active adapter's IPv4 address, default gateway, DHCP status and DNS servers. An unexpected 169.254.x.x address can indicate that a DHCP-configured adapter did not receive a usable lease; compare with the expected network configuration rather than assuming all such addresses are a fault.

If the host is offline, address that connection first. VirtualBox NAT uses the host's connectivity. Check the cable or Wi-Fi, router status and any managed VPN requirements. Do not disable an employer VPN or security agent to troubleshoot without the administrator's guidance. Keep adapter output private; it can reveal network details.

## Check the VM settings

For this internet-connectivity exercise, open the powered-off VM's **Settings → Network** and check that its intended adapter is enabled, attached to **NAT**, and has its virtual cable connected. Record the previous configuration before changing it. A default NAT setup commonly uses 10.0.2.x addresses, but this is not a required value for every installation.

NAT allows outbound access; it is not a complete security boundary for intentionally vulnerable targets. Do not bridge vulnerable lab targets onto your ordinary network. See the [VirtualBox playbook](https://github.com/MH1983-web/virtualbox-network-playbook) for separate download and isolated-practice needs.

## Read Kali's state

Run inside Kali:

```bash
ip -br address
ip route
nmcli general status
nmcli device status
nmcli connection show --active
```

- `ip -br address`: find the actual interface and its address. Do not assume it is named eth0.
- `ip route`: identify the default route and adapter. No default route can explain failure to reach off-link destinations.
- `nmcli`: show NetworkManager's state and active profiles. It may be unavailable on systems managed another way; do not install a second manager just for this guide.

Do not publish screenshots containing internal IP layouts, SSIDs or connection names.

## Separate DNS from HTTPS reachability

```bash
getent ahosts www.kali.org
curl -I --connect-timeout 5 --max-time 15 https://www.kali.org
```

The first asks the configured resolver for addresses. The second attempts an HTTPS request with normal certificate validation. These commands contact a public official site for ordinary connectivity testing, not security scanning.

| Observation | What to investigate next |
|---|---|
| Host cannot browse either | Host connection, router, DHCP or managed access requirements |
| Host works, guest lacks an address | Guest adapter/cable, address configuration and NetworkManager profile |
| Guest has an address but no intended default route | The active connection's configured routing |
| Name lookup fails | Configured DNS and resolver access; compare with a known working setup |
| DNS works but HTTPS fails | Proxy requirements, time/certificate errors, routing and filtering |
| HTTPS works but ping fails | ICMP filtering may explain the difference |

These are investigation leads, not a universal diagnosis. Record the exact error instead of applying every repair you find online. Check current official guidance for the relevant host, hypervisor and network manager before making a targeted change. Use a local VM console and a snapshot; avoid remote network changes that could remove your access.

## Verify recovery

Repeat the same observations after one deliberate change:

- The host has its intended connection.
- The VM has the intended adapter mode and an address appropriate for its configuration.
- The intended default route is present.
- DNS resolves the test hostname.
- HTTPS returns a response without bypassing certificate checks.
- The lab's intended isolation and required security controls are still in place.

A response proves connectivity to that endpoint at that time, not that every service or VPN is healthy. Record before/after evidence and remaining failures. This documentation has been reviewed for command scope; it has not been end-to-end tested on every Windows/VirtualBox/Kali combination.

## Official references

- [Microsoft ipconfig documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [NetworkManager nmcli manual](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [Oracle VirtualBox manual — virtual networking](https://www.virtualbox.org/manual/ch06.html)
- [Kali virtualization documentation](https://www.kali.org/docs/virtualization/)


## Explore related public projects

Choose by the task you want to practise. Each project documents its own prerequisites, evidence and limitations.

| Project | What you can do |
|---|---|
| [Learn Kali tools](https://github.com/MH1983-web/kali-linux-hands-on-labs) | 18 tool guides, 8 local labs and repeatable checks |
| [Analyse saved security evidence](https://github.com/MH1983-web/aidid-security-research-toolkit) | Offline Python SOC analysis and synthetic practice |
| [Practise Linux recovery](https://github.com/MH1983-web/aidid-linux-recovery-verifier) | Selected-file recovery, rollback and scoped verification |
| [Learn AI training freelance work](https://github.com/MH1983-web/ai-training-freelance-starter-kit) | Annotation, response evaluation and an offline workbook |
| [Clean CSV files privately](https://github.com/MH1983-web/csv-rescue) | A free browser app that works locally |
| [Study post-quantum cryptography](https://github.com/MH1983-web/pqc-tls-learning-lab) | A roadmap and experiment design; no invented measurements |
| [Plan a VirtualBox lab](https://github.com/MH1983-web/virtualbox-network-playbook) | Networking choices, snapshots and verification |

Found this useful? Star or share the project, and open an issue if a beginner step is unclear. Include the exact step, expected result and actual result using fictional data. Never post credentials, customer material or private repository content.
