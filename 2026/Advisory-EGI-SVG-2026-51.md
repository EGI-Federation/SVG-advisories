---
title: Advisory-EGI-SVG-2026-51
permalink: /Advisory-EGI-SVG-2026-51
redirect_from:
  - /Advisory-SVG-CVE-2026-98432

---

## Advisory-EGI-SVG-2026-51

# CRITICAL risk Linux kernel IPv4 vulnerability

Update:     2026-12-08
- Made public

Update:     2026-11-02
* Fixes have been released for RHEL 8, 9 and 10 [R 2]
  * kernel-6.12.0-211.72.1.el10_2
  * kernel-5.14.0-687.64.1.el9_8
  * kernel-4.18.0-553.182.1.el8_10 
* AlmaLinux production repositories have been updated with those  
  * Please check the actual version numbers on your hosts!  
* Rocky Linux production repositories are expected to be updated soon [R 11]

Date:       2026-11-01


## DESCRIPTION

A flaw in the Linux kernel's IPv4 stack may let a remote attacker  
let the kernel run commands as root, at least in the circumstances  
described e.g. in [R 1] [R 7] [R 8].

At the time of writing, few distributions have fixed kernels and we   
therefore advise mitigation to be applied urgently, as detailed below.

**NOTE:**

All running resources MUST be either patched or have mitigation  
in place or affected services disabled by 2026-11-09, 00:00 UTC.

Sites failing to act or respond to requests from the EGI CSIRT team  
risk site suspension [R 98].


## IDs AND CVSS SCORE 

EGI SVG ID : EGI-SVG-2026-51

CVE ID     : CVE-2026-98432

CVSSv3 Score: 
- Red Hat: 9.8 - critical


## ACTIONS REQUIRED/RECOMMENDED

Sites are advised to update as soon as possible the Linux kernel on any  
affected host, in particular on hosts facing the Internet.

An extra reason for sites to **update** the kernel to the latest version  
is that **many** other vulnerabilities have been fixed in recent weeks  
and recent days, for some of which exploits may also still be published.  

At the time of writing, fixed kernels are available for few distributions  
and we therefore advise sites to apply the mitigation detailed below.

AlmaLinux has patches available in their security repository [R 7].

Rocky Linux also has patches available in their security repository,  
but did not (yet) create an article about it. It can be used as follows:

dnf --enablerepo=security update

Please check the references listed at the bottom of this advisory for your  
distribution(s), update and reboot affected systems as soon as feasible.


## MITIGATION
 
While the exploit described e.g. in [R 1] makes use of multipath (MP) TCP,  
it is not yet clear how important that feature is for actual exploits,  
as the problem itself applies to any TCP connection.  

That said, by default it is disabled on RHEL and derivatives:

```
$ cat /proc/sys/net/mptcp/enabled
0
```

The same problem applies to the TCP request socket migration feature,  
available as of EL 9, which also is disabled by default:

```
$ cat /proc/sys/net/ipv4/tcp_migrate_req
0
```

In [R 8] an easy mitigation is provided: it causes any IPv4 packets  
to be dropped whose headers contain options.  To our knowledge,  
IPv4 options are rarely needed or desirable in practice [R 7] [R 8] [R 9]  
and this mitigation is therefore likely to work fine:

```
sudo nft add table ip cve_2026_98432
sudo nft add chain ip cve_2026_98432 pre '{ type filter hook prerouting priority -300; }'
sudo nft add rule ip cve_2026_98432 pre meta l4proto tcp ip hdrlength gt 5 counter drop
```

**NOTE:** that mitigation needs to be applied after every reboot.

[R 1] and [R 7] essentially provide the same mitigation.

Example instructions for a persistent mitigation are provided in [R 10].



## STATUS OF THIS ADVISORY

_TLP:CLEAR information - Unlimited distribution_ 

https://advisories.egi.eu/Advisory-EGI-SVG-2026-51

https://advisories.egi.eu/Advisory-SVG-CVE-2026-98432

Minor updates may be made without re-distribution to the sites.


## CONTACT AND OTHER INFORMATION ON SVG

-----------------------------
    This advisory is subject to the Creative Commons licence 
    https://creativecommons.org/licenses/by/4.0/ and
    the EGI (https://www.egi.eu/) Software Vulnerability Group 
    must be credited.
----


Comments or questions should be sent to
	svg-rat at mailman.egi.eu

Vulnerabilities relevant for EGI can be reported at
	report-vulnerability at egi.eu
    
See [R 99] for further details, and other information on SVG.

    
## REFERENCES

- [R 1] <https://thehackernews.com/2026/10/linux-kernel-tcp-flaw-with-98-cvss.html>
- [R 2] <https://access.redhat.com/security/cve/cve-2026-98432>
- [R 3] <https://security-tracker.debian.org/tracker/CVE-2026-98432>
- [R 4] <https://ubuntu.com/security/CVE-2026-98432>
- [R 5] <https://errata.build.resf.org/> (Rocky Linux)
- [R 6] <https://errata.almalinux.org/> (AlmaLinux)
- [R 7] <https://almalinux.org/blog/2026-10-30-cve-2026-98432/>
- [R 8] <https://getrff.com/blog/cve-2026-98432-linux-tcp-ip-options-block/>
- [R 9] <https://en.wikipedia.org/wiki/IPv4#Header>
- [R 10] <https://kb.ciq.com/article/security-advisories/cve-2026-98432-mitigation>
- [R 11] <https://forums.rockylinux.org/t/cve-2026-98432-any-roadmap/20903>

- [R 98] <https://confluence.egi.eu/display/EGIBG/CSIRT+monitoring+for+exposure+to+'CRITICAL'+vulnerabilities>

- [R 99] <https://confluence.egi.eu/display/EGIBG/SVG+Advisories>


## CREDITS

SVG was alerted to this vulnerability by Sven Gabriel (EGI CSIRT)

 
---

