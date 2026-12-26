# Red Team Roadmap: Full Reference List (Books, Chapters, Blogs)

Every week's topic with the specific book chapters and blog/tool URLs to read. Book chapter numbers shift slightly between editions, so treat them as "which part of the book" rather than an exact page reference, check the table of contents of whatever edition you have.

---

## Phase 1: Advanced AD + Infrastructure

### Week 1: Kerberoasting, ticket attacks, DCSync, delegation abuse

- **Books:** none dedicated, this area is best learned from living documentation (below) rather than a book, since AD attack tooling changes faster than books get updated
- **Blogs/URLs:**
  - adsecurity.org (Sean Metcalf's full archive, read everything tagged Kerberos and Delegation): [https://adsecurity.org/](https://adsecurity.org/)
  - Impacket wiki/examples (ticketer.py, secretsdump.py source as reading material): [https://github.com/fortra/impacket](https://github.com/fortra/impacket)

### Week 2: ADCS ESC1-ESC8, Certipy, cross-forest/trust abuse, SID history

- **Books:** none dedicated
- **Blogs/URLs:**
  - "Certified Pre-Owned" whitepaper by Will Schroeder and Lee Christensen (the original ADCS research, read this in full): [https://posts.specterops.io/](https://posts.specterops.io/)
  - Certipy documentation and README (ly4k): [https://github.com/ly4k/Certipy](https://github.com/ly4k/Certipy)
  - adsecurity.org posts on trust/SID history abuse: [https://adsecurity.org/](https://adsecurity.org/)

### Week 3: Stand up a C2 framework, redirectors, pivoting

- **Books:**
  - *Red Team Development and Operations* by Joe Vest and James Tubberville, chapters on infrastructure design and operational security
- **Blogs/URLs:**
  - The C2 Matrix (comparison of every major open-source C2 framework): [https://www.thec2matrix.com/](https://www.thec2matrix.com/)
  - Sliver documentation: [https://sliver.sh/docs](https://sliver.sh/docs)
  - ligolo-ng README (pivoting): [https://github.com/nicocha30/ligolo-ng](https://github.com/nicocha30/ligolo-ng)

### Week 4: Entra ID / Azure AD attacks, AD Connect abuse, AWS IAM privesc

- **Books:** none dedicated, cloud attack tradecraft moves too fast for books to stay current here
- **Blogs/URLs:**
  - Dirk-jan Mollema's full blog archive: [https://dirkjanm.io/](https://dirkjanm.io/)
  - SpecterOps blog posts tagged Azure/Entra: [https://posts.specterops.io/](https://posts.specterops.io/)
  - HackTricks AWS/cloud sections (as a living reference): [https://book.hacktricks.xyz/](https://book.hacktricks.xyz/)

---

## Phase 2: Malware Development

### Week 5: PE file format deep dive

- **Books:**
  - *Practical Malware Analysis* by Michael Sikorski and Andrew Honig, Chapter 1 (Basic Static Techniques) and the PE-specific sections of Chapter 7 (Analyzing Malicious Windows Programs)
  - *Windows Internals* Part 1 (7th ed.), the chapter on Processes and Jobs, PE loading is covered in context there
- **Blogs/URLs:**
  - corkami's PE 101 poster and diagrams: [https://github.com/corkami/pics](https://github.com/corkami/pics)
  - ired.team's PE and Windows internals section: [https://www.ired.team/](https://www.ired.team/)

### Week 6: Win32 vs Native API, shellcode generation

- **Books:**
  - *Windows Internals* Part 1, chapters on System Architecture and Processes/Threads (for the Native API layer)
- **Blogs/URLs:**
  - ired.team, "Introduction to Windows API" and shellcode pages: [https://www.ired.team/](https://www.ired.team/)

### Week 7: Classic injection (CreateRemoteThread, QueueUserAPC)

- **Books:**
  - *Practical Malware Analysis*, Chapter 12 (Covert Malware Launching)
- **Blogs/URLs:**
  - ired.team injection technique pages: [https://www.ired.team/](https://www.ired.team/)
  - hasherezade's blog, early process injection posts: [https://hshrzd.wordpress.com/](https://hshrzd.wordpress.com/)

### Week 8: Process Hollowing, Doppelganging, Herpaderping

- **Books:**
  - *Practical Malware Analysis*, Chapter 12 (Covert Malware Launching) covers hollowing conceptually
- **Blogs/URLs:**
  - hasherezade's blog (she is the primary public source on hollowing/doppelganging internals): [https://hshrzd.wordpress.com/](https://hshrzd.wordpress.com/)
  - ired.team's hollowing and herpaderping writeups: [https://www.ired.team/](https://www.ired.team/)

### Week 9: Reflective DLL injection, manual PE mapping

- **Books:** none dedicated
- **Blogs/URLs:**
  - Stephen Fewer's original Reflective DLL Injection whitepaper (search "Reflective DLL Injection Stephen Fewer" for the paper/repo): [https://github.com/stephenfewer/ReflectiveDLLInjection](https://github.com/stephenfewer/ReflectiveDLLInjection)
  - ired.team manual mapping pages: [https://www.ired.team/](https://www.ired.team/)

### Week 10: Hand-written syscall stubs

- **Books:** none dedicated
- **Blogs/URLs:**
  - ired.team's direct syscall pages: [https://www.ired.team/](https://www.ired.team/)
  - j00ru's (Mateusz Jurczyk) blog on syscall tables, referenced throughout syscall research: [https://j00ru.vexillium.org/](https://j00ru.vexillium.org/)

### Week 11: Persistence (WMI subscriptions, COM hijacking, AppInit_DLLs)

- **Books:** none dedicated
- **Blogs/URLs:**
  - MITRE ATT&CK Persistence tactic (TA0003), read every technique page linked here: [https://attack.mitre.org/tactics/TA0003/](https://attack.mitre.org/tactics/TA0003/)
  - LOLBAS project for living-off-the-land persistence mechanisms: [https://lolbas-project.github.io/](https://lolbas-project.github.io/)

### Week 12: Modular implant architecture + BOF equivalent

- **Books:**
  - *Red Team Development and Operations*, chapters on tooling and capability design
- **Blogs/URLs:**
  - Raphael Mudge's blog post introducing Beacon Object Files: [https://blog.cobaltstrike.com/](https://blog.cobaltstrike.com/)
  - TrustedSec blog, BOF development series: [https://www.trustedsec.com/blog/](https://www.trustedsec.com/blog/)

### Week 13: Static evasion (obfuscation, packers, crypters)

- **Books:**
  - *Antivirus Bypass Techniques* by Nir Yehoshua and Uriel Kosayev, the packer/crypter chapters
- **Blogs/URLs:**
  - MDSec blog, static evasion posts: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)

### Week 14: Dynamic evasion (anti-sandbox, anti-debug)

- **Books:**
  - *Practical Malware Analysis*, Chapter 16 (Anti-Debugging) and Chapter 17 (Anti-Virtual Machine Techniques)
  - *Antivirus Bypass Techniques*, the anti-analysis chapters
- **Blogs/URLs:**
  - MDSec blog, anti-sandbox posts: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)

### Week 15: AMSI bypass

- **Books:**
  - *Antivirus Bypass Techniques*, AMSI-specific chapter
- **Blogs/URLs:**
  - MDSec blog, AMSI bypass series: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)
  - Sektor7 Institute course pages (Malware Development Essentials/Intermediate): [https://institute.sektor7.net/](https://institute.sektor7.net/)

### Week 16: ETW patching/bypass

- **Books:**
  - *Antivirus Bypass Techniques*, ETW-specific chapter
- **Blogs/URLs:**
  - MDSec blog, ETW bypass posts: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)

### Week 17: Encrypted beacon protocol design

- **Books:**
  - *Black Hat Go* by Tom Steele, Chris Patten, Dan Kottmann, the networking and crypto chapters (TCP/TLS sockets, custom protocol design)
- **Blogs/URLs:**
  - The C2 Matrix, to survey existing protocol designs before building your own: [https://www.thec2matrix.com/](https://www.thec2matrix.com/)

### Week 18: Malleable-style traffic shaping

- **Books:** none dedicated
- **Blogs/URLs:**
  - Cobalt Strike's own Malleable C2 documentation (profile syntax, even without a license): [https://www.cobaltstrike.com/help-malleable-c2](https://www.cobaltstrike.com/help-malleable-c2)
  - Cobalt Strike blog archive: [https://blog.cobaltstrike.com/](https://blog.cobaltstrike.com/)

### Week 19: Jitter/sleep intervals, check-in logic, task queue design

- **Books:**
  - *Black Hat Go*, chapters on building client-server tooling
- **Blogs/URLs:**
  - The C2 Matrix: [https://www.thec2matrix.com/](https://www.thec2matrix.com/)

### Week 20: Build a working minimal implant (OSEP checkpoint)

- **Books:**
  - *Red Team Development and Operations*, full read if not done yet
- **Blogs/URLs:**
  - OffSec's PEN-300 / OSEP course page: [https://www.offsec.com/courses/pen-300/](https://www.offsec.com/courses/pen-300/)

---

## Phase 3: EDR / AV Evasion

### Week 21: Userland hooking mechanics, kernel callbacks, ETW-TI

- **Books:**
  - *Evading EDR* by Matt Hand, the early chapters on EDR architecture and how hooking/telemetry collection works
- **Blogs/URLs:**
  - SpecterOps blog archive on EDR internals: [https://posts.specterops.io/](https://posts.specterops.io/)

### Week 22: Unhooking techniques

- **Books:**
  - *Evading EDR*, the unhooking chapter
- **Blogs/URLs:**
  - ired.team unhooking pages: [https://www.ired.team/](https://www.ired.team/)

### Week 23: Direct syscalls (Hell's Gate, Halo's Gate, Tartarus' Gate)

- **Books:**
  - *Evading EDR*, the syscall evasion chapter
- **Blogs/URLs:**
  - Hell's Gate original repo and writeup (am0nsec, smelly\_\_vx): [https://github.com/am0nsec/HellsGate](https://github.com/am0nsec/HellsGate)
  - ired.team's coverage of Halo's Gate and Tartarus' Gate: [https://www.ired.team/](https://www.ired.team/)

### Week 24: Indirect syscalls, build your own stub generator

- **Books:**
  - *Evading EDR*, syscall evasion chapter (continued)
- **Blogs/URLs:**
  - ired.team: [https://www.ired.team/](https://www.ired.team/)

### Week 25: BYOVD concepts, CVE study

- **Books:**
  - *Rootkits and Bootkits* by Alex Matrosov, Eugene Rodionov, Sergey Bratus, the driver-exploitation and defense-evasion chapters
- **Blogs/URLs:**
  - LOLDrivers.io, the cataloged vulnerable/malicious driver database: [https://www.loldrivers.io/](https://www.loldrivers.io/)

### Week 26: Driver signature enforcement

- **Books:**
  - *Rootkits and Bootkits*, chapters on Windows boot/driver security mechanisms
- **Blogs/URLs:**
  - Microsoft's official driver signing documentation: [https://learn.microsoft.com/windows-hardware/drivers/install/driver-signing](https://learn.microsoft.com/windows-hardware/drivers/install/driver-signing)

### Week 27: Module stomping, DLL hollowing

- **Books:**
  - *Evading EDR*, memory evasion chapter
- **Blogs/URLs:**
  - MDSec blog, module stomping posts: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)

### Week 28: Sleep obfuscation (Ekko/Foliage), stack spoofing

- **Books:**
  - *Evading EDR*, the chapter covering sleep/memory encryption techniques
- **Blogs/URLs:**
  - Ekko technique repo by 5pider (Austin Hudson): [https://github.com/Cracked5pider/Ekko](https://github.com/Cracked5pider/Ekko)
  - MDSec blog, call stack spoofing posts: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)

### Week 29: Combine unhooked ntdll + indirect syscalls in one implant

- **Books:**
  - *Evading EDR*, re-read the integration guidance across chapters
- **Blogs/URLs:**
  - ired.team: [https://www.ired.team/](https://www.ired.team/)

### Week 30: Add sleep obfuscation + custom C2 into one implant

- **Books:**
  - *Evading EDR*
- **Blogs/URLs:**
  - MDSec blog: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)

### Week 31: Test against a real detection stack

- **Books:** none dedicated, this is hands-on lab work
- **Blogs/URLs:**
  - Elastic Security Labs (detection engineering and EDR-internals writeups): [https://www.elastic.co/security-labs](https://www.elastic.co/security-labs)
  - Sysmon documentation (Microsoft Sysinternals): [https://learn.microsoft.com/sysinternals/downloads/sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)

### Week 32: Purple team report

- **Books:** none dedicated
- **Blogs/URLs:**
  - MITRE ATT&CK full framework, for writing detections mapped to techniques: [https://attack.mitre.org/](https://attack.mitre.org/)
  - Elastic Security Labs: [https://www.elastic.co/security-labs](https://www.elastic.co/security-labs)

---

## Phase 4: Custom C2 Framework

### Week 33: Team server design

- **Books:**
  - *Black Hat Go*, server architecture chapters
  - *Red Team Development and Operations*, infrastructure chapters
- **Blogs/URLs:**
  - The C2 Matrix: [https://www.thec2matrix.com/](https://www.thec2matrix.com/)

### Week 34: Agent core, HTTP/S and DNS listeners

- **Books:**
  - *Black Hat Go*, the DNS and HTTP client/server chapters
- **Blogs/URLs:**
  - Sliver documentation (as an architecture reference): [https://sliver.sh/docs](https://sliver.sh/docs)

### Week 35: BOF-style module support, build 8-10 operational modules

- **Books:** none dedicated
- **Blogs/URLs:**
  - TrustedSec blog, BOF development series: [https://www.trustedsec.com/blog/](https://www.trustedsec.com/blog/)
  - Cobalt Strike blog, Aggressor Script and BOF documentation: [https://blog.cobaltstrike.com/](https://blog.cobaltstrike.com/)

### Week 36: Traffic shaping, operator logging/session management

- **Books:**
  - *Gray Hat C#* by Brandon Perry, if you're building tooling in C#
- **Blogs/URLs:**
  - Mythic C2 documentation (strong reference for multi-operator design): [https://docs.mythic-c2.net/](https://docs.mythic-c2.net/)

---

## Phase 5: Enterprise Operations + Capstone

### Week 37: Multi-forest, tiered admin model attacks

- **Books:** none dedicated
- **Blogs/URLs:**
  - adsecurity.org posts on tiered administration and ESAE: [https://adsecurity.org/](https://adsecurity.org/)
  - Microsoft's archived ESAE documentation (still the reference model): [https://learn.microsoft.com/security/privileged-access-workstations/privileged-access-access-model](https://learn.microsoft.com/security/privileged-access-workstations/privileged-access-access-model)

### Week 38: Tier 0 targeting (PKI, ADFS, Entra Connect)

- **Books:** none dedicated
- **Blogs/URLs:**
  - SpecterOps blog on ADCS/PKI as a Tier 0 target: [https://posts.specterops.io/](https://posts.specterops.io/)
  - dirkjanm.io on Entra Connect/ADFS attacks: [https://dirkjanm.io/](https://dirkjanm.io/)

### Week 39: Phishing infra setup (domains, SPF/DKIM/DMARC)

- **Books:**
  - *The Art of Deception* by Kevin Mitnick, for pretext design (not technical, but foundational on the social side)
- **Blogs/URLs:**
  - TrustedSec blog, phishing infrastructure posts: [https://www.trustedsec.com/blog/](https://www.trustedsec.com/blog/)
  - Black Hills InfoSec blog: [https://www.blackhillsinfosec.com/blog/](https://www.blackhillsinfosec.com/blog/)

### Week 40: HTML smuggling, ISO/LNK delivery

- **Books:** none dedicated
- **Blogs/URLs:**
  - Black Hills InfoSec blog, delivery technique posts: [https://www.blackhillsinfosec.com/blog/](https://www.blackhillsinfosec.com/blog/)
  - TrustedSec blog: [https://www.trustedsec.com/blog/](https://www.trustedsec.com/blog/)

### Week 41: Study a public APT TTP chain

- **Books:** none dedicated
- **Blogs/URLs:**
  - Mandiant's blog and M-Trends reports: [https://www.mandiant.com/resources/blog](https://www.mandiant.com/resources/blog)
  - MITRE ATT&CK groups pages (real APT profiles): [https://attack.mitre.org/groups/](https://attack.mitre.org/groups/)

### Week 42: Replicate that APT chain, map to ATT&CK

- **Books:** none dedicated
- **Blogs/URLs:**
  - MITRE ATT&CK's published APT3 and APT29 adversary emulation plans: [https://attack.mitre.org/resources/adversary-emulation-plans/](https://attack.mitre.org/resources/adversary-emulation-plans/)

### Week 43: Study and replicate a second APT campaign

- **Books:** none dedicated
- **Blogs/URLs:**
  - CrowdStrike blog and Global Threat Report: [https://www.crowdstrike.com/blog/](https://www.crowdstrike.com/blog/)

### Week 44: Build a full adversary emulation plan

- **Books:** none dedicated
- **Blogs/URLs:**
  - MITRE CALDERA documentation: [https://caldera.mitre.org/](https://caldera.mitre.org/)

### Week 45-46: Solo engagement (recon through Tier 0, simulated exfil)

- **Books:**
  - *Red Team Field Manual (RTFM)* by Ben Clark, as a pocket command reference throughout the engagement
- **Blogs/URLs:** no new reading, this is execution of everything above

### Week 47: Write the full deliverable

- **Books:** none dedicated
- **Blogs/URLs:**
  - MITRE ATT&CK Navigator, for building the visual technique mapping in your report: [https://attack.mitre.org/](https://attack.mitre.org/)

### Week 48: Publish your portfolio + one research piece

- **Books:**
  - *Tribe of Hackers: Red Team* edited by Marcus Carey and Jennifer Jin, for career and research-publishing perspective
- **Blogs/URLs:**
  - SpecterOps blog (model for technical research writing): [https://posts.specterops.io/](https://posts.specterops.io/)
  - MDSec blog: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)
  - TrustedSec blog: [https://www.trustedsec.com/blog/](https://www.trustedsec.com/blog/)

---

## Full Book List (Summary)

1. *Windows Internals* Part 1 and 2, Pavel Yosifovich, Alex Ionescu, Mark Russinovich, David Solomon
2. *Practical Malware Analysis*, Michael Sikorski and Andrew Honig
3. *Antivirus Bypass Techniques*, Nir Yehoshua and Uriel Kosayev
4. *Rootkits and Bootkits*, Alex Matrosov, Eugene Rodionov, Sergey Bratus
5. *Evading EDR*, Matt Hand (the single most important book for Phase 3)
6. *Black Hat Go*, Tom Steele, Chris Patten, Dan Kottmann
7. *Gray Hat C#*, Brandon Perry
8. *Red Team Development and Operations*, Joe Vest and James Tubberville
9. *The Art of Deception*, Kevin Mitnick
10. *Tribe of Hackers: Red Team*, edited by Marcus Carey and Jennifer Jin
11. *Red Team Field Manual (RTFM)*, Ben Clark

## Full Blog/Resource List (Summary)

- ired.team: [https://www.ired.team/](https://www.ired.team/)
- MDSec blog: [https://www.mdsec.co.uk/blog/](https://www.mdsec.co.uk/blog/)
- SpecterOps blog: [https://posts.specterops.io/](https://posts.specterops.io/)
- TrustedSec blog: [https://www.trustedsec.com/blog/](https://www.trustedsec.com/blog/)
- Black Hills InfoSec blog: [https://www.blackhillsinfosec.com/blog/](https://www.blackhillsinfosec.com/blog/)
- adsecurity.org: [https://adsecurity.org/](https://adsecurity.org/)
- dirkjanm.io: [https://dirkjanm.io/](https://dirkjanm.io/)
- hasherezade's blog: [https://hshrzd.wordpress.com/](https://hshrzd.wordpress.com/)
- Elastic Security Labs: [https://www.elastic.co/security-labs](https://www.elastic.co/security-labs)
- LOLDrivers.io: [https://www.loldrivers.io/](https://www.loldrivers.io/)
- LOLBAS project: [https://lolbas-project.github.io/](https://lolbas-project.github.io/)
- The C2 Matrix: [https://www.thec2matrix.com/](https://www.thec2matrix.com/)
- Cobalt Strike blog: [https://blog.cobaltstrike.com/](https://blog.cobaltstrike.com/)
- Mythic C2 documentation: [https://docs.mythic-c2.net/](https://docs.mythic-c2.net/)
- Sliver documentation: [https://sliver.sh/docs](https://sliver.sh/docs)
- Sektor7 Institute: [https://institute.sektor7.net/](https://institute.sektor7.net/)
- MITRE ATT&CK: [https://attack.mitre.org/](https://attack.mitre.org/)
- MITRE CALDERA: [https://caldera.mitre.org/](https://caldera.mitre.org/)
- Mandiant blog: [https://www.mandiant.com/resources/blog](https://www.mandiant.com/resources/blog)
- CrowdStrike blog: [https://www.crowdstrike.com/blog/](https://www.crowdstrike.com/blog/)
- HackTricks: [https://book.hacktricks.xyz/](https://book.hacktricks.xyz/)