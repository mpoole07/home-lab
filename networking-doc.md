# Networking Documentation

## 1. Overview

The home lab uses the existing home router as the primary network gateway, DHCP server, and Internet connection.

The HP ProDesk server is connected to the network through Ethernet and hosts several services that are accessible from other devices on the local network and, where required, from the Internet.

The basic network architecture is:

```text
                         INTERNET
                             |
                             v
                       Home Router
                     /      |       
                    /       |        
                   v        v        
                Wi-Fi    Ethernet 
                   |        |     
                   |        |
                   |        v
                   |    HP ProDesk
                   |        |
                   |        +-- Ubuntu
                   |        +-- Docker / CasaOS
                   |        |     +-- Minecraft (Paper)
                   |        |     +-- Jellyfin
                   |        +-- NAS
                   |
                   +-- PCs
                   +-- Roku
                   +-- Phones
```

---

# 2. Server Network Connection

The server uses a wired Ethernet connection.

This was chosen over Wi-Fi because the server provides services that benefit from:

* Stable connectivity
* Lower latency
* Higher throughput
* Fewer wireless interruptions
* Reliable long-term operation

The Ethernet interface is managed by Ubuntu.

Useful commands for checking the network interface include:

```bash
ip a
```

and:

```bash
ip link
```

To view routing information:

```bash
ip route
```

---

# 3. Local IP Address

The HP ProDesk was assigned a static local IP address using a DHCP reservation on the home router.

This is preferable to manually configuring a static address inside Ubuntu because the router remains responsible for assigning and tracking the address.

---

# 4. Why the Static Local IP Is Important

Several services depend on the server having a predictable IP address.

For example:

```text
<SERVER_IP>:8097
```

is used to access Jellyfin.

Other services include:

| Service        | Protocol |  Port | Status                                  |
| -------------- | -------- | ----: | --------------------------------------- |
| SSH            | TCP      |    22 | Active (LAN only)                       |
| Minecraft Java | TCP      | 25565 | Active (container, Internet-facing)     |
| Jellyfin       | TCP      |  8097 | Active (container, LAN only)            |
| Minecraft Bedrock/Geyser | UDP | 19132 | Not in use (Geyser removed)     |
| BlueMap        | TCP      |  8100 | Not in use (BlueMap removed)            |

Because the server's local IP does not change, router port-forwarding rules can continue pointing to the correct machine.

Moving Minecraft into a Docker container did not require any router changes, since the server's IP and the published port stayed the same.

---

# 5. DHCP

The home router provides DHCP services for the local network.

The server's IPv4 configuration is currently manually configured.

Other devices, such as:

* PCs
* laptops
* phones
* Roku
* other clients

can receive addresses dynamically.

---

# 6. Default Gateway

The home router acts as the default gateway for the server.

Traffic intended for devices outside the local subnet is sent to the router.

The routing structure is conceptually:

```text
Server
  |
  | Local traffic
  v
LAN devices

Server
  |
  | Non-local traffic
  v
Default Gateway
  |
  v
Internet
```

The current routing table can be inspected with:

```bash
ip route
```

---

# 7. DNS

DNS is used to translate hostnames into IP addresses.

The server can use the router for normal Internet name resolution.

For example:

```text
example.com
     |
     v
DNS
     |
     v
IP address
```

DNS is also useful for the Minecraft server because a domain name can be used instead of requiring players to remember a public IP address.

---

# 8. Minecraft Local Networking

The Minecraft server runs as a Docker container (`itzg/minecraft-server`) managed through CasaOS. Docker publishes the container's port 25565 on the server's network interface, so it is reachable at the server's local IP.

Minecraft Java clients on the local network connect directly to the server's local IP.

Example:

```text
<SERVER_IP>:25565
```

The standard Minecraft Java port is:

```text
25565/TCP
```

The local connection path is:

```text
Minecraft Client
      |
      v
Home Router / LAN
      |
      v
HP ProDesk (<SERVER_IP>:25565)
      |
      v
Docker (minecraft container)
      |
      v
Paper Minecraft Server
```

No Internet connection is required for players on the same LAN to communicate with the server.

---

# 9. Minecraft Internet Access

The Minecraft server was configured to accept connections from outside the local network.

This required port forwarding on the home router.

The router forwards:

```text
Internet
   |
   v
Public IP
   |
   | TCP 25565
   v
<SERVER_IP>:25565
   |
   v
Docker (minecraft container)
```

The server therefore acts as the destination for incoming Minecraft connections.

The server was successfully tested from an external network, and the forwarding continued to work after the move to a container without any router changes.

---

# 10. Bedrock Networking (Currently Disabled)

Bedrock compatibility was previously provided through Geyser and Floodgate. Those plugins were removed when the server was moved to a container, so Bedrock clients currently cannot connect.

The previous connection architecture was:

```text
Bedrock Client
      |
      | UDP 19132
      v
Home Router
      |
      v
HP ProDesk
      |
      v
Geyser
      |
      v
Paper
      |
      v
Minecraft World
```

The Bedrock port was:

```text
19132/UDP
```

Java and Bedrock use different ports and protocols, so Bedrock needs its own router forwarding rule.

To re-enable Bedrock later:

1. Install the Geyser and Floodgate plugins.
2. Publish `19132:19132/udp` in the container's compose file.
3. Forward UDP 19132 on the router to `<SERVER_IP>`.

Until then, any existing UDP 19132 forwarding rule on the router is unused and can be removed to avoid exposing an unnecessary port.

---

# 11. Geyser and Floodgate (Reference)

These are not currently installed. They are kept here as reference for re-enabling Bedrock crossplay.

### Geyser

Geyser provides protocol translation between Bedrock clients and the Java server.

```text
Bedrock protocol
       |
       v
    Geyser
       |
       v
Java protocol
       |
       v
    Paper
```

### Floodgate

Floodgate provides Bedrock authentication support.

This allows Bedrock users to join the Java server without requiring a Java Edition account.

---

# 12. Minecraft Connection Troubleshooting

When external Minecraft connections initially failed, the server reported:

```text
getsockopt
```

The problem was ultimately caused by router changes not being applied.

This demonstrated an important troubleshooting principle:

> Verify that router configuration changes have actually been applied before troubleshooting the server itself.

For external connectivity problems, check in this order:

1. Server is powered on.
2. Server has the expected LAN IP.
3. The Minecraft container is running (`docker ps`).
4. Minecraft finished starting (`docker logs minecraft` shows `Done`).
5. The port is published and listening on the host.
6. Router port forwarding is configured correctly.
7. Router changes have been applied.
8. Test from outside the LAN.

Useful Linux commands:

```bash
docker ps
```

```bash
docker logs -f minecraft
```

```bash
sudo ss -tulpn | grep 25565
```

These show whether the container is running and whether the server is listening for connections.

### Port already in use

If the container fails to start with a port bind error, an old non-container Minecraft server (started with the old `start.sh`) may still be running and holding port 25565. Stop it first (`ps aux | grep paper` can help find it).

---

# 13. Dynamic Public IP and DDNS

The server's local IP is static, but the public IP provided by the ISP may change.

This creates a problem if friends connect using the numeric public IP:

```text
< PUBLIC_IP >
```

If the ISP changes the public IP, the address shared with friends may stop working.

A Dynamic DNS (DDNS) service solves this, and DDNS has been configured for this network.

Conceptually:

```text
Minecraft Client
       |
       v
mc.example-ddns.com
       |
       v
Current Public IP
       |
       v
Home Router
       |
       v
<SERVER_IP>:25565
```

DuckDNS is used as the DDNS service

Players should connect using the DuckDNS hostname rather than the numeric public IP.

---

# 14. Static Public IP vs. DDNS

A static LAN IP and static public IP solve different problems.

### Static LAN IP

Controls:

```text
Where the server is located inside the home network
```

Example:

```text
<SERVER_IP>
```

This is already configured.

### Static Public IP

Controls:

```text
Which address the Internet uses to reach the home network
```

This generally requires ISP support or a business/static-IP service.

### DDNS

Provides:

```text
A hostname that automatically follows a changing public IP
```

For a home Minecraft server, DDNS is generally more practical than paying for a static public IPv4 address.

---

# 15. Jellyfin Networking

Jellyfin runs inside Docker.

The server exposes Jellyfin's web interface through:

```text
8097/TCP
```

Local clients can connect using:

```text
http://<SERVER_IP>:8097
```

The architecture is:

```text
Client
  |
  v
LAN
  |
  v
<SERVER_IP>:8097
  |
  v
Docker
  |
  v
Jellyfin
```

Jellyfin does not currently need to be exposed to the public Internet for normal local use.

Keeping it LAN-only reduces unnecessary exposure.

---

# 16. BlueMap Networking (Currently Disabled)

BlueMap previously provided a web interface for the Minecraft world on `8100/TCP`. It was removed when the server was moved to a container and is not currently in use.

If BlueMap is re-added, publish port 8100 in the container's compose file. It was LAN-only:

```text
http://<SERVER_IP>:8100
```

---

# 17. NAS Networking

The server also provides network file sharing.

The basic architecture is:

```text
Windows PC
     |
     | SMB
     v
Home LAN
     |
     v
HP ProDesk
     |
     v
/mnt/storage/Shared
```

The NAS is intended for local network use.

Authentication is enabled so users do not have unrestricted guest access to the shared storage.

---

# 18. SSH Networking

SSH provides remote command-line access to Ubuntu.

The standard SSH port is:

```text
22/TCP
```

SSH is currently primarily intended for administration from the local network.

Example:

```bash
ssh <USERNAME>@<SERVER_IP>
```

SSH should not be exposed to the public Internet unnecessarily.

If remote SSH access is needed in the future, a VPN or another secure remote-access solution should be considered before simply forwarding port 22.

---

# 19. Firewall

Ubuntu's firewall can be checked with:

```bash
sudo ufw status
```

If UFW is enabled, only required services should be allowed.

Example:

```text
22/TCP      SSH
25565/TCP   Minecraft Java
8097/TCP    Jellyfin
```

Ports for Bedrock (`19132/UDP`) and BlueMap (`8100/TCP`) are only needed if those plugins are re-added.

Note: Docker publishes container ports by modifying iptables directly, so published ports can be reachable even if UFW does not list them. Control exposure by choosing which ports are published in the compose files and which are forwarded on the router.

However, not all of these ports necessarily need to be exposed to the Internet.

A useful distinction is:

```text
LAN-only services
-----------------
SSH
NAS
Jellyfin
CasaOS

Internet-facing services
------------------------
Minecraft Java
```

CasaOS in particular should generally remain inaccessible from the public Internet unless a secure remote-access method is deliberately configured.

The Minecraft container's RCON port (25575) is not published. Console commands are run from inside the container with `docker exec minecraft rcon-cli`.

---

# 20. Port Forwarding

Port forwarding allows unsolicited traffic from the Internet to reach a device on the LAN.

The general process is:

```text
Internet
   |
   v
Public IP
   |
   v
Router
   |
   | Port forwarding rule
   v
<SERVER_IP>
   |
   v
Service
```

Port forwarding should only be configured for services that actually need external access.

Current Minecraft forwarding:

```text
TCP 25565 -> <SERVER_IP>:25565
```

The UDP 19132 rule for Bedrock is not needed while Geyser is removed.

---

# 21. Testing Network Connectivity

### Check local IP

```bash
ip a
```

### Check default gateway

```bash
ip route
```

### Test the gateway

```bash
ping <GATEWAY_IP>
```

### Test Internet connectivity

```bash
ping 1.1.1.1
```

### Test DNS

```bash
ping google.com
```

### Check listening ports

```bash
sudo ss -tulpn
```

### Check running containers

```bash
docker ps
```

### Check firewall

```bash
sudo ufw status
```

### Check network interface status

```bash
ip link
```

---

# 22. Network Troubleshooting Methodology

When a service cannot be reached, troubleshoot from the inside out.

### Step 1 — Verify the service

Is the application running?

```bash
systemctl status <service>
```

or, for containers:

```bash
docker ps
docker logs <container>
```

### Step 2 — Verify the port

Is the service listening?

```bash
sudo ss -tulpn
```

### Step 3 — Test locally

Try connecting from the server itself.

### Step 4 — Test from another LAN device

This determines whether the problem is local to the service or related to the network.

### Step 5 — Check firewall

```bash
sudo ufw status
```

### Step 6 — Check router

Verify:

* Port forwarding
* DHCP reservation
* Applied configuration
* WAN connectivity

### Step 7 — Test externally

Use a device on a different network, such as cellular data.

This methodology helps isolate the problem rather than changing multiple things simultaneously.

---

# 23. Network Security Considerations

The server is an Internet-connected system and should be treated as an exposed network device.

Important principles:

* Do not expose unnecessary ports.
* Remove router forwarding rules for services that are no longer in use (for example, UDP 19132 while Geyser is removed).
* Keep Ubuntu updated.
* Keep Paper and plugins updated (the Minecraft container updates both on its nightly restart).
* Use strong authentication.
* Do not use unrestricted guest access for sensitive storage.
* Keep backups of important data.
* Do not expose CasaOS unnecessarily.
* Do not expose SSH unnecessarily.
* Do not publish the Minecraft container's RCON port.
* Use a whitelist for the Minecraft server when appropriate.
* Never commit network credentials or secrets to Git.

---

# 24. Future Networking Improvements

Potential future improvements include:

* [x] Configure Dynamic DNS
* [ ] Create a custom domain/subdomain for Minecraft
* [ ] Add monitoring for network connectivity
* [ ] Add network-wide DNS/ad blocking
* [ ] Add a managed switch for additional networking practice
* [ ] Document the complete IP addressing scheme
* [ ] Monitor bandwidth and network utilization
* [ ] Remove unused router forwarding (UDP 19132) or re-enable Bedrock

---

# 25. Current Network Summary

```text
                    INTERNET
                        |
                        |
                 Public IP Address
                  (DDNS hostname)
                        |
                        v
                +---------------+
                | Home Router   |
                | DHCP / NAT    |
                +---------------+
                   |          |
              Wi-Fi          Ethernet
                |               |
                v               v
          Client Devices    HP ProDesk
                              |
                              v
                      Ubuntu + Docker/CasaOS
                              |
          +-------------------+-------------------+
          |                   |                   |
          v                   v                   v
  Minecraft container     Jellyfin               NAS
  (Paper + WorldEdit)    (container)            (SMB)
     TCP 25565            TCP 8097              LAN only
   (Internet-facing)      (LAN only)
```

The current design uses the home router as the central networking device, a DHCP reservation to provide the server with a predictable LAN address, and selective port forwarding for the one Internet-facing service (Minecraft Java on TCP 25565).
