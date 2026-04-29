# Ticket 001 - DNS Failure

## Ticket Information

**Ticket ID:** 001  
**Issue Type:** Network  
**Priority:** Medium  
**Status:** Open  

## User Report

User reports that websites are not loading, but Wi-Fi is connected.

## Symptoms

- Websites fail to load
- Internet appears connected
- Some apps may still work

## Commands to Run

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
nslookup google.com