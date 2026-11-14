# Break-Fix — Wazuh Agents Disconnected After Network Interface Change

## Scenario

Both Wazuh agents appeared as disconnected in the dashboard even though the Wazuh Docker stack itself was healthy.

The issue occurred after the Ubuntu Server hosting the Wazuh manager was moved from Ethernet to Wi-Fi. The server remained online, but its LAN address changed.

## Symptoms

- Both Wazuh agents showed as disconnected at the same time.
- Wazuh manager, indexer, and dashboard containers remained running.
- `docker compose ps` showed the stack as healthy and up.
- The server was no longer using the previous Ethernet connection.
- The active Wi-Fi interface had a different LAN address.
- The agents were still configured to contact the old manager address.

Because both agents disconnected simultaneously, the investigation focused first on the common dependency: the Wazuh manager network endpoint.

## Investigation

### 1. Confirm the Wazuh stack was running

From the Wazuh Docker deployment directory:

```bash
docker compose ps
```

The manager, indexer, and dashboard were all running, which indicated that this was not a container outage.

### 2. Identify the server's active LAN address

The server had been switched from Ethernet to Wi-Fi.

The active address was checked with:

```bash
hostname -I
```

The output included Docker bridge addresses in the `172.x.x.x` range as well as the actual LAN address on the Wi-Fi network.

The Docker bridge addresses were not valid manager endpoints for the remote agents.

### 3. Check the Ubuntu agent manager configuration

The Wazuh agent configuration was searched for the previous manager IP:

```bash
sudo grep -R "192.168.2.62" /var/ossec/etc 2>/dev/null
```

The value was found in:

```text
/var/ossec/etc/ossec.conf
```

The configured manager address still pointed to the old Ethernet-side address.

### 4. Check the Windows agent configuration

On Windows, the Wazuh agent configuration was checked with PowerShell:

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "<address>"
```

The Windows agent was also still configured with the old manager address.

## Root Cause

The Wazuh manager host changed network interfaces from Ethernet to Wi-Fi.

The manager remained healthy, but its reachable LAN address changed:

```text
Old Ethernet manager address -> 192.168.2.62
Current Wi-Fi manager address -> 192.168.2.86
```

Both agents continued trying to connect to the old address.

This created a common connectivity failure:

```text
Ubuntu Agent ----X----> old manager IP
Windows Agent ---X----> old manager IP

Wazuh Manager --------> healthy on new Wi-Fi IP
```

## Remediation

### Ubuntu agent

The manager address in:

```text
/var/ossec/etc/ossec.conf
```

was updated from the old address to the active Wi-Fi address.

The agent was then restarted:

```bash
sudo systemctl restart wazuh-agent
```

Status was verified with:

```bash
sudo systemctl status wazuh-agent
```

### Windows agent

The Wazuh agent configuration file was opened from an elevated PowerShell session:

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

The manager address was changed to the active Wi-Fi address.

The service was restarted:

```powershell
Restart-Service WazuhSvc
```

Service status was verified with:

```powershell
Get-Service WazuhSvc
```

## Verification

After both agent configurations were updated and the services restarted:

- the Ubuntu agent reconnected,
- the Windows agent reconnected,
- the Wazuh dashboard returned both endpoints to active status,
- no Docker stack changes were required.

## Key Lesson

A healthy Wazuh manager process does not guarantee that agents can reach it.

When multiple agents disconnect at the same time, investigate shared dependencies first:

```text
Manager service health
        ↓
Manager network address
        ↓
Firewall / port reachability
        ↓
Agent manager configuration
```

In this case, the simultaneous disconnect was caused by a manager IP change rather than an agent installation problem.

## Prevention

The preferred long-term fix is to give the Wazuh server a stable LAN identity.

Options include:

- DHCP reservation on the router for the server's Wi-Fi MAC address,
- static IP configuration on the server,
- using a stable internal DNS hostname instead of a changing IP where appropriate.

The goal is to prevent endpoint agents from depending on a manager address that changes when the server moves between network interfaces.

## Security / Operations Relevance

This incident demonstrates several SOC and infrastructure troubleshooting skills:

- separating service health from network reachability,
- recognizing when multiple failures indicate a shared root cause,
- distinguishing Docker bridge addresses from LAN addresses,
- validating agent-side configuration,
- recovering endpoint telemetry without reinstalling agents,
- documenting root cause and preventive action.

## Interview Talking Point

> I investigated a Wazuh issue where both Linux and Windows agents disconnected at the same time. The SIEM stack itself was healthy, so I traced the issue to a network-interface change on the Wazuh server. The host had moved from Ethernet to Wi-Fi and received a different LAN address, while both agents still pointed to the previous manager IP. I updated the manager address in both agent configurations, restarted the services, verified they reconnected, and identified DHCP reservation or a stable hostname as the long-term prevention.

## Security Note

No passwords, API keys, client secrets, Wi-Fi credentials, or other sensitive authentication material are included in this case study.
