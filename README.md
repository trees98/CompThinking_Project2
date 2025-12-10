# IDS Project for Computational Thinking

## Overview
A simple Python client-server program demonstrating an **Intrusion Detection System (IDS)**.  
Blocked IPs are detected and connections are automatically closed.

## Features
- Server checks connecting IPs against a blacklist.  
- Alerts and closes connection for blocked IPs.  
- Handles valid client messages (even/odd number check).  

## How to Run
1. Update server IP in server and client code with the IP of the server where the server code will run on
2. Update IPs in BLACKLIST to the IPs you want to be alerted for
3. Run tcp_server.final.py
4. Run tcp_client_final.py
  
