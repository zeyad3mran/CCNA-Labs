# Lab 9: DHCP Snooping

**Week 3 - Lab 9** | Topic: Layer 2 Redundancy & Security

## Objective
Show how a rogue DHCP server can hand out a fake gateway, then enable DHCP Snooping on the switch so that only the trusted port can answer DHCP requests, and check the result with the snooping binding table.

## Theory

| Concept | Description |
|---------|-------------|
| DHCP Snooping | A switch feature that filters DHCP messages by port |
| Trusted port | A port that may send server messages (Offer and Ack). It is used for the real DHCP server and for uplinks |
| Untrusted port | A client port. DHCP server messages that arrive on it are dropped |
| Binding table | Records the MAC address, IP address, VLAN, port and lease time of each client |
| Rate limit | Limits the number of DHCP packets per second on an untrusted port, to stop a flood of requests |
| Option 82 | Extra information that the switch can add to DHCP requests. Some servers ignore requests that contain it |

DHCP trusts the first answer it receives. A rogue DHCP server connected to the network can answer first and give clients a wrong gateway or DNS server, so the traffic of the clients passes through the attacker (a man-in-the-middle attack). DHCP Snooping stops this, because the rogue server is on an untrusted port. The binding table is also used later by Dynamic ARP Inspection and IP Source Guard.

## Topology
![Topology](topology.png)

One Switch 2960 (`SW1`), two DHCP clients, the real DHCP server and a rogue DHCP server. All cables are Straight-Through.

| Device | Switch port | Role | IP address |
|--------|-------------|------|------------|
| PC1 | Fa0/1 | DHCP client | Automatic |
| PC2 | Fa0/2 | DHCP client | Automatic |
| ROGUE (Server) | Fa0/3 | Rogue DHCP server | 192.168.1.66/24 (static) |
| DHCP-SRV (Server) | Fa0/24 | Real DHCP server | 192.168.1.10/24 (static) |

## Addressing Table
All devices are in VLAN 1 and in one subnet. The switch has no IP address.

| Pool | Run on | Gateway | DNS | Start address | Mask |
|------|--------|---------|-----|---------------|------|
| LEGIT | DHCP-SRV | 192.168.1.1 | 192.168.1.10 | 192.168.1.100 | 255.255.255.0 |
| FAKE | ROGUE | 192.168.1.250 | 192.168.1.66 | 192.168.1.200 | 255.255.255.0 |

## Steps

### 1. Configure the servers
On DHCP-SRV, open Services, then DHCP, turn the service on, and set the pool `LEGIT` with the values of the table above. Save the pool.

On ROGUE, configure the pool `FAKE` in the same way, with the fake gateway and DNS server. The pool must be saved, and the service must be on, or the server does not answer.

Name the switch:
```
enable
configure terminal
hostname SW1
end
```

### 2. Show the problem without DHCP Snooping
On PC1, select DHCP in IP Configuration, then in the command prompt:
```
ipconfig /release
ipconfig /renew
ipconfig /all
```
Repeat several times, and test PC2 as well. Sometimes a client receives an address from `192.168.1.2xx` with the gateway `192.168.1.250`. That is the rogue server, because the client accepts the first answer it receives.

![Lease from the rogue server](rogue-lease.png)

### 3. Enable DHCP Snooping on SW1
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option
interface fa0/24
 ip dhcp snooping trust
interface range fa0/1 - 3
 ip dhcp snooping limit rate 10
 end
```

| Command | Purpose |
|---------|---------|
| `ip dhcp snooping` | Enables the feature on the switch |
| `ip dhcp snooping vlan 1` | Selects the VLAN that is inspected |
| `no ip dhcp snooping information option` | Stops the switch from adding Option 82. In Packet Tracer this avoids requests that the server ignores |
| `ip dhcp snooping trust` | Makes the port of the real server trusted, so its messages are allowed |
| `ip dhcp snooping limit rate 10` | Allows at most 10 DHCP packets per second on the client ports |

Fa0/3, the port of the rogue server, is not trusted. By default every port is untrusted, so DHCP server messages from the rogue server are dropped.

### 4. Verify the configuration
```
show ip dhcp snooping
```
The output shows that DHCP snooping is enabled on VLAN 1, and that Fa0/24 is the only trusted port.

![DHCP Snooping configuration](snooping-config.png)

### 5. Test the result
On PC1 and PC2:
```
ipconfig /release
ipconfig /renew
ipconfig /all
```
Repeat several times. Every lease comes from the real server: an address from `192.168.1.1xx` and the gateway `192.168.1.1`. No client receives an address from the rogue pool.

![Lease from the real server](legit-lease.png)

### 6. Check the binding table
On SW1:
```
show ip dhcp snooping binding
```
There is one entry for each client with its MAC address, IP address, lease time, VLAN and port (Fa0/1 and Fa0/2). If the table is empty, release and renew the addresses of the clients again.

![DHCP Snooping binding table](binding.png)

### 7. Save
```
copy running-config startup-config
```

## Questions and Answers

**1. What is DHCP Snooping and why do we need it?**
It is a switch feature that allows DHCP server messages only from trusted ports. It protects the clients from a rogue DHCP server that gives wrong addresses, gateways or DNS servers.

**2. What is a rogue DHCP server attack and what is the risk?**
An attacker connects a DHCP server that answers the clients first. It can give them its own address as the gateway, so it can read or change their traffic, or give them an address that does not work and cut them off.

**3. What is the difference between a trusted and an untrusted port?**
A trusted port may send DHCP server messages (Offer and Ack). An untrusted port is a client port, and the switch drops DHCP server messages that arrive on it.

**4. Which ports should be trusted?**
The port that connects to the real DHCP server, and the uplinks toward it. Client ports stay untrusted.

**5. What is the DHCP Snooping binding table and why is it important?**
It records the MAC address, IP address, VLAN, port and lease time of every client that received an address through the switch. Other security features use it to check that a device really owns the address it uses.

**6. What does `limit rate` do?**
It limits the number of DHCP packets per second on an untrusted port. A port that exceeds the limit is shut down, so a flood of requests cannot exhaust the server.

## Verification
| Command / test | Run on | Expected result |
|----------------|--------|-----------------|
| `ipconfig /renew` before the feature | PC1, PC2 | Sometimes an address from the rogue pool with the gateway 192.168.1.250 |
| `show ip dhcp snooping` | SW1 | Enabled on VLAN 1, Fa0/24 trusted |
| `ipconfig /renew` after the feature | PC1, PC2 | Always an address from `192.168.1.1xx` with the gateway 192.168.1.1 |
| `show ip dhcp snooping binding` | SW1 | An entry for PC1 on Fa0/1 and for PC2 on Fa0/2 |

## Common Issues & Fixes
| Problem | Likely cause | Fix |
|---------|--------------|-----|
| The client keeps its old address, and the gateway is `0.0.0.0` | The PC is still set to static, or no server answered | Select DHCP on the PC, and check that the service is on and the pool is saved |
| `DHCP request failed` after enabling the feature | The port of the real server is not trusted, or Option 82 is added | Run `ip dhcp snooping trust` on that port and `no ip dhcp snooping information option` |
| A client still gets an address from the rogue server | The rogue port is trusted, or the VLAN is not inspected | Check `show ip dhcp snooping` |
| The rogue server never wins before the feature | The real server answers faster | Repeat `release` and `renew` several times |
| The binding table is empty | No address was received after the feature was enabled | Release and renew the addresses |

## Files
- [Download Packet Tracer Lab](./lab%209.pkt)

## Lessons Learned
- DHCP clients accept the first answer, so a rogue DHCP server can redirect their traffic.
- DHCP Snooping allows server messages only on trusted ports, and every other port is untrusted by default.
- Only the port of the real server (and the uplinks toward it) should be trusted.
- The binding table records which client received which address on which port.
