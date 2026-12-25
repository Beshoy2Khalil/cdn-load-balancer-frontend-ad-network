# CDN & Load Balancer Front-End

**One gateway fails. The website stays up.**

A front-end network design for web services, built and configured in
Cisco Packet Tracer. The idea is simple: a website should not go down
because one router or one server failed, and clients should never be
able to reach the database or the management network directly.

![Network topology](images/topology.png)

Repository: https://github.com/Beshoy2Khalil/cdn-load-balancer-frontend-ad-network

## What I built

- **19 devices, 19 links, 3 tiers** — access, Layer-3 core, and edge
- **Gateway redundancy with HSRP** — R1 (active) and R2 (standby) share
  one virtual gateway per VLAN, so clients keep working if a router dies
- **DNS-based traffic distribution** — `www.company.local` resolves to a
  CDN edge server, `app.company.local` to a web server; two DNS servers
  carry the same 7 records
- **2 CDN edge servers + 3 web servers**, each serving its own page
- **5 isolated VLANs** separating clients, servers, management, the
  database, and native/infrastructure traffic
- **DHCP** for clients, with the HSRP virtual address as their gateway

## How a request travels

1. A client connects and gets its IP address, gateway, and DNS server
   from DHCP.
2. DNS directs the traffic: `www` goes to the CDN edge, `app` goes to
   a web server.
3. The edge or web server replies — five servers share the load.
4. If the active gateway router fails, HSRP moves the virtual gateway
   to the standby router. Clients notice nothing.

## VLAN plan

| VLAN | Name       | Network        | Purpose                              |
|------|------------|----------------|--------------------------------------|
| 10   | CLIENT     | 192.168.10.0/24 | Client PCs (DHCP)                   |
| 20   | SERVER     | 192.168.20.0/24 | Web servers + CDN edge              |
| 30   | MANAGEMENT | 192.168.30.0/24 | DNS, monitoring, admin PC           |
| 40   | DATA       | 192.168.40.0/24 | Database server only                |
| 99   | NATIVE     | —               | Native VLAN on trunks               |

## Security

- **ACLs** on the client VLAN: clients can reach web and DNS services,
  but management and database networks are blocked.
- **SSH administration** is only allowed from the management VLAN.
- **Port security** on client ports, and unused switch ports are shut down.
- **Syslog + NTP** run on the monitoring server in VLAN 30.
- The database sits in its own VLAN that is not carried on the trunks —
  only the Layer-3 core can route to it.

## Design decisions

Packet Tracer has no application load balancer appliance, so I built the
distribution at the DNS level: `www` answers with the CDN edge, `app`
answers with a web server, and moving traffic is a record change. The
edge servers model the CDN tier in front of the web farm. HSRP handles
gateway redundancy, which is a different job from backend distribution,
so the design keeps the two mechanisms separate and each one simple to
verify. If a web server goes down, the `app` record moves to the next
server and clients keep resolving the same name.

## How I verified it

Open the .pkt in Packet Tracer 9.0.1 and walk through the same checks:

1. **Addressing** — every client gets a DHCP lease in VLAN 10 with
   gateway 192.168.10.1 and DNS 192.168.30.10.
2. **Name resolution** — `www.company.local` resolves to the CDN edge
   (192.168.20.20), `app.company.local` to WEB-SERVER-01 (192.168.20.11).
3. **Gateway failover** — shut down R1's trunk interface and watch R2
   take over the virtual gateway; the client gateway address never
   changes.
4. **Server failover** — point the `app` record at WEB-SERVER-02
   (192.168.20.12) and browse again; the same name now lands on the
   second server.
5. **Security policy** — from a client, web and DNS work, while the
   management VLAN and the database stay unreachable; SSH answers only
   from the admin PC in VLAN 30.

## Repository contents

| Path | What it is |
|------|------------|
| `Project_8_CDN_Load_Balancer.pkt` | The Packet Tracer topology (open with Packet Tracer 9.0.1) |
| `configs/Device_Configurations.txt` | Running-configurations of R1, R2, MLS-CORE, SW1, SW2 + summary tables |
| `presentation/index.html` | Interactive slide presentation of the project (open in any browser) |
| `images/topology.png` | Topology screenshot from Packet Tracer |

## Author

Beshoy Khalil Hanna — networking & cybersecurity student at
ElSewedy University of Technology (SUTech).
