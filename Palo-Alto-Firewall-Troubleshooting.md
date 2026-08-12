# Common Commands
**Restart Management Server**

# Show nat translation
**show session all filter nat destination**

software restart process management-server

# Onboarding to SCM - VM Series Firewalls

1. Before onboarding, set the 
* Telemetry Region
* DNS and Time Servers
* Panorama settings to Cloud Service
* Commit Changes, and enable advanced routing. This will reboot the device.

1. Figure out the current connectivity status of the firewall with SCM.
**show cloud-management status**

2. Refetched the device certificate using the following CLI command:
**request certificate fetch otp <value>**


