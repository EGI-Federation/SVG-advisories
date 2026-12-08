---
title: Advisory-EGI-SVG-2026-52
permalink: /Advisory-EGI-SVG-2026-52
redirect_from:
  - /Advisory-SVG-CVE-2026-98276
---
## Advisory-EGI-SVG-2026-52

# HIGH risk Linux kernel UDP socket vulnerability

Update:     2026-12-08 
 - made public

Update:     2026-11-20 (added retrospectively)
- Rocky Linux fixes available from their security repositories [R 8]

Update:     2026-11-11 (not sent)
- AlmaLinux fixes available from their stable repositories [R 2]

Date:       2026-11-09


## DESCRIPTION

A flaw in the Linux kernel UDP socket code may allow a local attacker  
to achieve privilege escalation [R 1] [R 2]. At the time of writing,  
no exploit code has been published yet, as far as we are aware. 


## IDs AND CVSS SCORE 

EGI SVG ID : EGI-SVG-2026-52

CVE ID     : CVE-2026-98276

CVSSv3 Score: 
- Red Hat: 7 - moderate [R 3]
- EGI SVG: high risk


## ACTIONS REQUIRED/RECOMMENDED

Sites are advised to update as soon as possible the Linux kernel on hosts  
giving access to unprivileged users, e.g. grid worker nodes, container hosts,  
notebook servers and CI runners.

An extra reason for sites to **update** the kernel to the latest version  
is that **many** other vulnerabilities have been fixed in recent weeks  
and recent days, for some of which exploits may also still be published. 

At the time of writing, fixes are available for some of the distributions.  
AlmaLinux has patched kernels available in their security repositories [R 2].

Please check the references listed at the bottom of this advisory for your  
distribution(s), update and reboot affected systems as soon as feasible.


## MITIGATION

At the time of writing, no easy mitigation appears to be available,  
besides denying access to unprivileged users altogether.


## STATUS OF THIS ADVISORY

_TLP:CLEAR information - Unlimited distribution_ 

https://advisories.egi.eu/Advisory-EGI-SVG-2026-52 

https://advisories.egi.eu/Advisory-SVG-CVE-2026-98276

Minor updates may be made without re-distribution to the sites.


## CONTACT AND OTHER INFORMATION ON SVG

-----------------------------
    This advisory is subject to the Creative Commons licence 
    https://creativecommons.org/licenses/by/4.0/ and
    the EGI (https://www.egi.eu/) Software Vulnerability Group 
    must be credited.
-----

Comments or questions should be sent to
	svg-rat at mailman.egi.eu

Vulnerabilities relevant for EGI can be reported at
	report-vulnerability at egi.eu
    
See [R 99] for further details, and other information on SVG.

    
## REFERENCES

- [R 1] <https://blog.cloudlinux.com/cve-2026-98276-linux-kernel-udp-socket-flaw-cloudlinux>
- [R 2] <https://almalinux.org/blog/2026-11-06-cve-2026-98276/>
- [R 3] <https://access.redhat.com/security/cve/cve-2026-98276>
- [R 4] <https://security-tracker.debian.org/tracker/CVE-2026-98276>
- [R 5] <https://ubuntu.com/security/CVE-2026-98276>
- [R 6] <https://errata.build.resf.org/>  (Rocky Linux)
- [R 7] <https://errata.almalinux.org/>  (AlmaLinux)
- [R 8] <https://rockylinux.org/news/2026-11-20-cve-updates>

- [R 99] <https://confluence.egi.eu/display/EGIBG/SVG+Advisories>


## CREDITS

SVG was alerted to this vulnerability by Barbara Krasovec (EGI CSIRT)
