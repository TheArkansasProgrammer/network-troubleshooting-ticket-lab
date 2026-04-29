## Step 1: Test Internet Connectivity

Command:

```bash
ping -c 4 8.8.8.8

Result: Successful replies received with 0% packet loss

Conclusion: Internet connectivity is working correctly

## Step 2: Test Domain Resolution

Command:

```bash
ping -c 4 google.com

Result: Successful replies received and domain resolved correctly

Conclusion: DNS resolution is working properly

## Step 3: Check DNS Server Response

Command:

```bash
nslookup google.com

Result: DNS server returned IP address for google.com successfully

Conclusion: DNS server is functioning correctly and resolving domain names

## Screenshots

![Ping IP](../screenshots/ping-ip.png)
![Ping Domain](../screenshots/ping-domain.png)
![NSLookup](../screenshots/nslookup.png)