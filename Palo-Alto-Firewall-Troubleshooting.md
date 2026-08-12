# Common Commands
**Restart Management Server**

software restart process management-server

**Show nat translation**

show session all filter nat destination

test nat-policy-match from untrust to untrust source 1.1.1.1 destination 10.142.82.4 protocol 6 destination-port 9995

Destination-NAT: Rule matched: DNAT-ANY-to-TRS_9995
10.142.82.4:9995 => 10.142.66.20:9995

test security-policy-match from untrust to trust source 1.1.1.1 destination 10.142.66.20 protocol 6 destination-port 9995
"Allow-Internet-to-TRS-LB; index: 1" {
        from untrust;
        source any;
        source-region none;
        to trust;
        destination 10.142.66.20;
        destination-region none;
        user any;
        source-device any;
        destination-device any;
        source-advanced-device any;
        destination-advanced-device any;
        category any;
        application/service 0:any/any/any/any;
        action allow;
        icmp-unreachable: no
        terminal yes;
}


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


