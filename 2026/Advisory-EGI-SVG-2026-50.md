---
title: Advisory-EGI-SVG-2026-50
permalink: /Advisory-EGI-SVG-2026-50
redirect_from:
  - /Advisory-SVG-CVE-2026-99284

---
## Advisory-EGI-SVG-2026-50

# CRITICAL risk Linux kernel "skb_zerocopy" vulnerability

Updated:    2026-11-26 (not sent)
- Fix for Rocky Linux 8 retrospectively listed in [R 4]

Updated:    2026-11-24 (not sent)
- CVE added [R 7]
- Original fix for RHEL 10 listed in [R 7]
- Fixes for AlmaLinux listed in [R 5]
- Fixes for Rocky Linux 9 and 10 listed in [R 4]

Updated:    2026-11-11 (not sent)
- Fix available for RHEL 10 [R 3]

Updated:    2026-11-09
- Fixes available for RHEL 8 and 9 [R 3]
- Fix available for Rocky Linux 9 [R 6]

Updated:    2026-10-28
- AlmaLinux fixes available from their production repositories [R 2]
  - AL 8:  kernel-4.18.0-553.178.1.el8_10
  - AL 9:  kernel-5.14.0-687.60.1.el9_8
  - AL 10: kernel-6.12.0-211.69.1.el10_2

Updated:    2026-10-26
- Patches are available for AlmaLinux [R 2]

Date:       2026-10-23


## DESCRIPTION

A flaw in the Linux kernel's networking stack may allow a local attacker to  
overwrite any readable file and thereby achieve privilege escalation [R 1].

It has been labeled "ZDI-CAN-33367" by the reporting organization [R 1] [R 2].

At the time of writing, kernel patches are not readily available and we  
therefore advise mitigation to be applied urgently, as detailed below.

**NOTE:**

All running resources MUST be either patched or have mitigation  
in place or affected services disabled by 2026-11-01, 00:00 UTC.

Sites failing to act or respond to requests from the EGI CSIRT team  
risk site suspension [R 98].


## IDs AND CVSS SCORE 

EGI SVG ID : EGI-SVG-2026-50

CVE ID     : CVE-2026-99284

CVSSv3 Score:
- Red Hat: 7.8 - important
- EGI SVG: critical


## ACTIONS REQUIRED/RECOMMENDED

Sites are advised to update as soon as possible the Linux kernel on hosts  
giving access to unprivileged users directly or through guest VMs, e.g.   
grid worker nodes, container hosts, notebook servers and CI runners.  

An extra reason for sites to **update** the kernel to the latest version  
is that **many** other vulnerabilities have been fixed in recent weeks  
and recent days, for some of which exploits may also still be published. 

At the time of writing, fixed kernels are not readily available at all  
and we therefore advise sites to apply the mitigation detailed below.

Please check the references listed at the bottom of this advisory for your  
distribution(s), update and reboot affected systems as soon as feasible.


## MITIGATION

It is sufficient to block unprivileged **network** namespaces:

```
echo "user.max_net_namespaces = 0"  > /etc/sysctl.d/92-max_net_namespaces.conf
sysctl -p /etc/sysctl.d/92-max_net_namespaces.conf
```

Sites are strongly advised to keep that mitigation active even when a  
kernel is being used in which the given vulnerability has been fixed,  
as it will likely help protect against further such vulnerabilities!

As a temporary, incomplete alternative, various kernel modules  
can be blocked to prevent the published exploit from working:

```
modprobe -r esp4 esp6 || echo This mitigation requires a reboot

cat > /etc/modprobe.d/blacklist-esp4-esp6.conf << 'EOF'
install esp4 /bin/false
install esp6 /bin/false
blacklist esp4
blacklist esp6
EOF
```

And/or this one:

```
modprobe -r act_pedit || echo This mitigation requires a reboot

cat > /etc/modprobe.d/blacklist-act-pedit.conf << 'EOF'
install act_pedit /bin/false
blacklist act_pedit
EOF
```

Sites may also want to keep those mitigations active.


## STATUS OF THIS ADVISORY

_TLP:AMBER information - Limited distribution_ 

This advisory will be made public on or after 2026-11-23 at

https://advisories.egi.eu/Advisory-EGI-SVG-2026-50

https://advisories.egi.eu/Advisory-SVG-CVE-2026-99284

Minor updates may be made without re-distribution to the sites.


## CONTACT AND OTHER INFORMATION ON SVG

-----------------------------
    This advisory is subject to the Creative Commons licence 
    https://creativecommons.org/licenses/by/4.0/ and
    the EGI (https://www.egi.eu/) Software Vulnerability Group 
    must be credited.
-----------------------------

Comments or questions should be sent to
	svg-rat at mailman.egi.eu

Vulnerabilities relevant for EGI can be reported at
	report-vulnerability at egi.eu
    
See [R 99] for further details, and other information on SVG.

    
## REFERENCES

- [R 1] <https://www.phoronix.com/news/LKML-New-Trend-Vulnerabilities>
- [R 2] <https://almalinux.org/blog/2026-10-23-zdi-can-33367/>
- [R 3] <https://bugzilla.redhat.com/show_bug.cgi?id=2559835>
- [R 4] <https://errata.build.resf.org/> (Rocky Linux)
- [R 5] <https://errata.almalinux.org/> (AlmaLinux)
- [R 6] <https://errata.build.resf.org/RLSA-2026:93412>
- [R 7] <https://access.redhat.com/security/cve/cve-2026-99284>

- [R 98] <https://confluence.egi.eu/display/EGIBG/CSIRT+monitoring+for+exposure+to+'CRITICAL'+vulnerabilities>

- [R 99] <https://confluence.egi.eu/display/EGIBG/SVG+Advisories>


## CREDITS

SVG was alerted to this vulnerability by Daniel Kouril (EGI CSIRT)

