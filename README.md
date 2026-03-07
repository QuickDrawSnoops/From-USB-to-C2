# From USB to C2

This repository contains scripts and configurations from my DEFCON 33 workshop at the Red Team Village.  
It demonstrates an attack chain that begins with a BadUSB for initial access, then uses a custom PowerShell stager to gather host information. That information is used to identify and exploit unquoted service file path vulnerabilities in Windows. Once exploited, the final payload delivered was a Mythic C2 agent.

## Infrastructure

### Mythic C2
Mythic was used as the C2 framework. Below are the agent and associated C2 profile:
- **Agent:** [Apollo](https://github.com/MythicAgents/Apollo)  
- **C2 Profile:** [HTTP](https://github.com/MythicC2Profiles/http)  

### Webserver
NGINX was used as the webserver to host payloads and handle initial contacts with affected hosts. A Flask backend was included to process incoming requests from the PowerShell stager script.

## Contents
- `UpdateServices.ps1` – PowerShell stager
- `Payload_Distributor.py` – Flask backend
- `Stage.conf` – NGINX configuration
- `ducky.txt` – BadUSB payload script

## Setup / Usage

To adapt these scripts and configs for your own controlled environment, update the following values:

- **Domain / Hostname**
  - Replace all instances of `Test.domain.com` with your own domain.
  - This appears in:
    - `Stage.conf`
    - `Payload_Distributor.py` 
    - `UpdateServices.ps1` 
    - `ducky.txt`

- **File Paths**
  - Ensure payload and log directories exist on your system.
  - Update any hardcoded file paths in:
    - `Stage.conf`
    - `UpdateServices.ps1`
    - `Payload_Distributor.py`

- **Custom Headers / Redirects**
  - Modify headers in `Stage.conf` to match your desired redirect behavior.
  - Ensure `UpdateServices.ps1` and `ducky.txt` match the `X-Bypass` value that is configured.

- **Obfuscation**
  - Once these files are updated, they should be obfuscated to bypass defensive tools such as Windows Defender.  
  - [Invoke-Obfuscation's](https://github.com/danielbohannon/Invoke-Obfuscation) Token module can be used to obfuscate `UpdateServices.ps1` and the payload string in `ducky.txt`.

### Deployment Steps
1. Deploy `Stage.conf` to your NGINX server.
2. Run `Payload_Distributor.py` as the Flask backend.
3. Obfuscate the updated PowerShell stager and BadUSB payload files.
4. Execute `ducky.txt` in your test environment.

## Disclaimer
This code is provided for **educational and research purposes only**.  
Do not use it outside of controlled environments without explicit permission.  
The author is not responsible for any misuse of this code.
