# Network Labs Documentation

This document summarizes the Packet Tracer files in the workspace and provides lab objectives, step-by-step configuration commands (Cisco IOS style), verification commands, troubleshooting tips, exercises, and a grading checklist for instructors.

Files in this workspace
 - `Config_Rip_2263.pkt` — RIP routing lab configuration (assumed: routers running RIP, multiple networks).
 - `DHCP_2263.pkt` / `DHCP_2263..pkt` — DHCP server/client lab (assumed: DHCP pools, default-router, DNS, excluded addresses).
 - `Static_Routing_2263.pkt` — Static routing lab (assumed: manually configured static routes between routers).
 - `Static_TEST_2263.pkt` — Static routing verification and tests.
 - `Google Service.txt` — Notes or configuration snippets related to accessing Google services or DNS configuration (assumed text notes).

Per-file summaries (assumed content based on filenames)

- `Config_Rip_2263.pkt`
	- Topology: 3–4 routers connecting multiple LANs. Each router advertises connected networks via RIP v2. May include route summarization exercises and `no auto-summary` instruction.
	- Learning goals: Configure RIP, read `show ip route` for `R` entries, handle passive interfaces, and observe routing table updates when links fail.

- `DHCP_2263.pkt` and `DHCP_2263..pkt`
	- Topology: Router or server configured as DHCP server, one or more client hosts set to obtain IP automatically.
	- Learning goals: Configure DHCP pools, excluded addresses, `ip helper-address` on relay router interfaces if server is not on the same subnet, and verify `show ip dhcp binding` and `show ip dhcp conflicts`.

- `Static_Routing_2263.pkt`
	- Topology: Several routers connected with point-to-point links requiring static route configuration to provide end-to-end connectivity.
	- Learning goals: Correctly configure `ip route` statements, test reachability, and understand when static routes are feasible vs. dynamic protocols.

- `Static_TEST_2263.pkt`
	- Purpose: Instructor-provided test file to verify student configurations; contains pre-set scenarios where static routes may be missing or incorrect for students to fix.
	- Learning goals: Troubleshoot broken routes, find incorrect masks or next-hops, and demonstrate repair steps.

- `Google Service.txt`
	- Likely contains DNS or HTTP test targets, notes for accessing Google services, or sample configuration for DNS forwarding to public resolvers (e.g., `8.8.8.8`).
	- Learning goals: Understand DNS resolution dependencies and test internet access from inside the lab.

Assumptions
- Packet Tracer files are instructor-provided labs. Exact device names and IPs are inside the `.pkt` files; this doc uses common patterns and example commands. If you want precise device-level documentation, I can extract live configurations from each `.pkt` and update this doc.

Lab objectives
- RIP lab: Understand distance-vector routing, configure RIP v2, control network advertisements, and use passive-interface where appropriate.
- DHCP lab: Configure a DHCP server on a router or dedicated server, create pools, exclude addresses, and verify clients correctly receive addresses.
- Static routing lab: Manually configure routes on routers, understand next-hop vs. exit-interface, and test connectivity using ICMP.

Common Cisco IOS configuration snippets

Basic interface and IP configuration
```
enable
configure terminal
interface GigabitEthernet0/0
 description Link-to-Network-A
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
```

RIP v2 configuration (example)
```
router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 10.0.0.0
 passive-interface GigabitEthernet0/1  ! if you don't want to send updates on that interface
exit
```

DHCP server on a router (example)
```
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp pool LAB-POOL
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
 lease 7
```

Static route example
```
ip route 10.10.10.0 255.255.255.0 192.168.1.2
```

Verification commands
- `show ip interface brief` — quick view of interfaces and addresses
- `show ip route` — view routing table (RIP learned routes marked with `R`)
- `show ip protocols` — see routing protocols running and networks redistributed
- `show running-config` — review live configuration
- `show ip dhcp binding` — see DHCP bindings
- `ping <ip>` and `traceroute <ip>` — test connectivity and path

Expected outputs (examples)
- After RIP configuration, `show ip route` should list networks with `R` and the next-hop and administrative distance (120 for RIP).
- After DHCP config, a client interface should show an address in the configured pool and `show ip dhcp binding` should list the client MAC and assigned IP.

Troubleshooting checklist
- No IP address on interface: ensure `no shutdown` and correct `ip address` command.
- RIP routes not appearing: check `network` statements, `no auto-summary`, and interface statuses. Use `debug ip rip` carefully in labs.
- DHCP not working: ensure excluded addresses are not overlapping, correct pool and default-router, and that the interface connecting clients has `ip helper-address` if DHCP server is remote.
- Static routes failing: verify next-hop reachability (ping the next-hop), and ensure no overlapping networks or incorrect masks.

Lab exercises (suggested tasks)
1) RIP lab
 - Configure three routers in a triangle topology using RIP v2.
 - Prevent one interface from advertising RIP updates.
 - Verify route convergence after shutting down one link and bring it back.
 - Measure convergence time (optional).

2) DHCP lab
 - Configure a DHCP pool with excluded addresses.
 - Configure a remote DHCP server and use `ip helper-address` on the router interface to forward DHCP requests.
 - Test a client obtaining an IP and renewing a lease.

3) Static routing lab
 - Configure static routes so hosts on each LAN can reach each other.
 - Add a default route on edge routers pointing to the internet router.
 - Replace one static route with a dynamic RIP route and compare behavior.

Grading checklist for instructors
- Configuration correctness (interfaces, IPs, routing protocols): 40%
- Verification evidence (show commands, pings): 25%
- Troubleshooting demonstration / notes: 15%
- Lab write-up and explanation: 20%

Additional references
- Cisco IOS commands: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/reference/fundamentals_cr_book.html
- RFC 2453 — RIP version 2
- DHCP operation overview: https://tools.ietf.org/html/rfc2131

Next steps
- If you'd like, I can open each `.pkt` and extract the exact device names, interface IPs, and running configurations and update this document with real values and step-by-step screenshots.

---
End of document.
