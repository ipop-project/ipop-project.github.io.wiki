Find IP Address of a Device in the Network without a Monitor, e.g. a Raspberry Pi:

```bash
sudo nmap -sn 10.244.19.0/24
```
In the output, you should find it. For instance:
```
Nmap scan report for 10.244.19.227
Host is up (0.00027s latency).
MAC Address: B8:27:EB:82:48:A0 (Raspberry Pi Foundation)
```
Do NOT repeat it multiple times or for a very large subnet. The system may get blocked in the network because of spamming.