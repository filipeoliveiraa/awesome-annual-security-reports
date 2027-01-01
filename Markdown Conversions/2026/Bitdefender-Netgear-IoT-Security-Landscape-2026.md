THE 2026 IOT
SECURITY
LANDSCAPE
REPORT
WWW.BITDEFENDER.COM/IOT

ABOUT THIS REPORT
This report is built on Bitdefender and NETGEAR security events sampled between January and September 2026 — 9 months of
automated observation across roughly 10.4 million routers protected by Bitdefender smart-home security technologies.
Across that window, the sensors logged 5.4 billion security events and 6.2 billion vulnerability observations against devices sitting
behind those routers. We also placed these insights next to the year's better- documented public IoT incidents - in Slovakia, Iran
and inside smart- TV app stores - to ask a broader question.
That question is no longer only can this device be hacked? It is: what can this device see, what network position does it occupy, and
what can an adversary do with the trust, bandwidth or sensors attached to it.
What counts as an event: An event is a detection record: a port scan stopped at the router, a brute-force login attempt, an exploit
pattern matched and blocked. It is not proof of compromise. Most of what we count is automated machinery probing everything that
answers.
What counts as a vulnerability observation: Devices behind protected routers are identified and matched against known-vulnerability
data. One observation is one device–vulnerability pairing; a single device can generate many such pairs.
2
OOCCTTOOBBEERR 2222,, 22002266

10.4 million households
Sharing information on more
than 5 billion attack attempts on
routers and connected devices
THE CONNECTED
WORLD NEVER SLEEPS 24 devices per household
The average household has 24
connected devices
The 2025 edition of this report described an internet that never 90% is port scanning
stops knocking. In 2026 the knocking got louder — and the house
4.85 billion of the 5.4 billion
behind the door got more interesting. Four numbers open this
attack-category events were
year's account.
automated port scans.
5.4 billion vulnerabilities
This report is based on analysis
of about 5.4 billion
vulnerabilities exploitation
attempts against live IoT targets
3
OOCCTTOOBBEERR 2222,, 22002266

NOTABLE IOT INCIDENTS IN 2026
RondoDox botnet exploits HPE Netherlands discovers Russian
OneView vulnerability (CVE- state actors compromising IP
2025-37164) cameras in Ukraine, NATO
countries
DOJ Dismantles Four IoT Botnets LG smart TVs caught mapping
(Aisuru, Kimwolf, JackSkid, networks, logging audio with
Mossad) screen off
Slovakia discovers Russian
backdoors in 279 new traffic
cameras
16 Jan 16 Feb 16 Mar 16 Apr 16 May 16 Jun 16 Jul 16 Aug 16 Sep 16 Oct 16 Nov 16 Dec
Bright Data SDK discovered to
route AI Scraping through
residential TVs
Researchers find "factory-
Iranian groups target IP cameras
shipped backdoor" implanted in
across the Middle East
20 Chinese routers from Zbtlink
4
OCTOBER 22, 2026

YOUR TELEVISION MAY HAVE A SECOND JOB
In July 2026, security firm Spur described a quiet industry A television relaying third-party traffic shares its IP reputation
running inside consumer smart-TV apps. SDKs bundled with with everything it relays - scraping runs, ad-fraud probes,
free apps on several app stores open a local proxy listener on account checks - and the household owns the address the
the television. The household’s broadband connection then outside world sees.
carries third-party traffic — the marketed workloads are AI
web-scraping, ad verification and market research, not classic
criminal botnets.
RESIDENTIAL PROXY
None of this is malware as documented. Users accept A relay service that routes customer traffic through ordinary
consent language when the app is installed; providers present household IP addresses instead of data centers, making automated
the product as consented infrastructure, and - per the original traffic look like everyday users. The “exit node” is the device whose
reporting - traffic flows only after that consent. The question address the outside world sees. Televisions are prized as exits:
the reporting raises is whether a one-time EULA click on a free always on, rarely watched for traffic, and trusted by reputation
app is informed consent for turning a television into a third systems .
party’s exit node.
5
OOCCTTOOBBEERR 2222,, 22002266

“WE OWN THE GLASS”
The Gamers Nexus team reports that LG TVs may gather far This is a consent story, not a hack. The unresolved
more than viewing data: voice recordings, details of other question is whether changes buried in TV terms and
devices on the local network, geographical location and privacy policies constitute informed agreement to whole-
nearby wireless networks — with their reporting indicating home sensing - and Gamers Nexus warns the pattern “isn’t
that collection may continues when the TV appears to be off, just an LG problem,” expecting other manufacturers to
or is disconnected from the local network. According to their behave much the same. Either way the living-room display
reporting, underneath sits Automatic Content Recognition has become a sensor-plus-advertising endpoint: the same
(ACR), which identifies what is on screen irrespective of app device class that, in our own telemetry, accounts for 22.7%
or service and feeds personalized marketing. of all vulnerability observations - the largest single share -
and where LG-branded labels alone carry 197.4 million CVE
According to the same reporting, LG’s advertising materials observations, 16.6% of the rollup. These counts reflect the
pitch campaigns that extend from the TV to other devices in prevalence of these devices in our dataset and are no a
the household — and footage cited by Gamers Nexus shows ranking of any manufacturer’s security practices.
three separate LG executives saying “we own the glass” or
AUTOMATIC CONTENT RECOGNITION
“we own the TV” on camera. Gamers Nexus estimates that Software that continuously samples the pixels (and sometimes audio) to
roughly 216,000,000 devices may exhibit this behavior. identify content being viewed, played, or displayed. It typically works by
Bitdefender has not independently verified this estimate. creating a digital “fingerprint” of the content and matching it against a
reference database.
6
OOCCTTOOBBEERR 2222,, 22002266

WHEN THE SENSOR IS PART OF THE STREET
In August 2026, Slovakia’s National Security Authority (NBÚ) Scale:
issued an advisory on NERO R-ONE road-enforcement
devices - Chinese-origin hardware imported by an European • 861 units planned nationwide under the modernization
reseller and allegedly procured with EU funds. program;
• 279 delivered and analyzed at the time of assessment; the
Analysis of delivered units uncovered an undocumented advisory itself references
remote-access path through the devices’ cellular module: an • ~13,000 similar mobile cameras in use across EU member
SMS-triggered remote shell, hardcoded credentials for an states. NBÚ - with the Interior Ministry, SK-CERT and the
unauthenticated root account on the FTP/web interface, a intelligence services - coordinated the review and
default module password permitting FTP and HTTP access, recommended the devices not be connected to operational
and Secure Boot disabled in the configuration supplied to networks until remediated. Government services warned the
Slovakia. devices “could be exploited to surveil critical infrastructure,
record traffic, or be activated en masse.”
7
OOCCTTOOBBEERR 2222,, 22002266

WHAT A CAMERA NETWORK REVEALS WHEN
CONTROL CHANGES HANDS
In February 2026, a joint US–Israeli strike killed Iran’s Supreme On the morning of the strike, roughly a dozen mobile-phone
Leader, Ayatollah Ali Khamenei, near his Pasteur Street towers around Pasteur Street were jammed so bodyguard
compound in Tehran. Three days later, the Financial Times calls would go unanswered.
published how the timing had been set: every traffic camera in
“We knew Tehran like we know Jerusalem, ” one official told
Tehran had reportedly been hacked for years, and their feeds
the paper.
had quietly built what intelligence sources called a “pattern of
life” around the leadership.
The cameras were one stream among hundreds, per the
reporting - signals intelligence, human sources and social
The mechanics read like a targeting handbook written against
network analysis all fed the same picture, and much of the
municipal infrastructure. Planners reportedly used one camera
detail remains classified. What is documented is the cameras’
near where bodyguards parked their cars to reconstruct
role: not the decision-maker, but the persistent, well-placed
schedules, routes and guard assignments, then ran the
sensor that made everyone else’s information timely.
accumulating footage through algorithms that assembled
files on individual officials.
8
OOCCTTOOBBEERR 2222,, 22002266

IOT IS NO LONGER JUST A TARGET
ROLE 01 ROLE 02
TARGET PROXY
The conventional model. Devices are scanned, brute- The device’s identity and bandwidth have value.
forced, exploited or knocked offline - 90.1% of what our Residential IPs relay third-party traffic - via criminal
sensors saw this year was exactly this, repeating every botnets like BADBOX, malware-free SDKs inside TV
day against 10.4 million home networks. apps, or both - because a household address inherits
trust a data center never gets.
ROLE 03 ROLE 04
SENSOR FOOTHOLD / INFRASTRUCTURE
The device sees or hears the physical world: TVs The device occupies a persistent trusted position - the
sample screens and rooms, cameras read streets. The router everything flows through, the NAS holding the
value is the observation - sold onward as ad data, or family archive, the enforcement camera wired into
collected, in Tehran’s telling, as targeting intelligence. municipal systems. Whoever holds that position holds
everything behind it.
9
OOCCTTOOBBEERR 2222,, 22002266

SMART HOME TRENDS
IN 2026
What 6.2 billion vulnerability observations
and 5.4 billion attack events say about the
connected household - measured, this
time, at router scale.
10
OOCCTTOOBBEERR 2222,, 22002266

MOBILE PHONES
20%
The connected home’s control hub,
bringing communication, entertainment
and access to smart devices together on
one screen.
TV
11%
Large screens with their own apps and
THE SMART HOME
internet connections, adding another layer
of connected software to the living room.
COMPUTER
Fingerprinting plus vulnerability matching turns every observed
household into a ranked list of device-CVE records. Read in
10%
These devices connect home networks to
aggregate, 6.2 billion CVE observations sketch the shape of the
sensitive files, personal accounts and
modern connected home: dominated not by exotic “IoT gadgets”
corporate resources.
but by the mainstream furniture of the network - the television, the
plug on the wall, the storage box in the corner.
STREAMING DEVICE
6% Dedicated gateways to online
entertainment, bringing streaming
services to home screens
EVERYTHING ELSE
53% From network equipment to smart
appliances, the remaining devices reveal
11 how far household connectivity extends
beyond familiar screens.
OOCCTTOOBBEERR 2222,, 22002266

Phone
20.37%
THE SMART HOME
Other
BUILDING BLOCKS 28.81%
Phones remain the most common
identified devices in the connected
home, accounting for 20.4% of the mix.
TVs follow at 10.6%, ahead of
computers at 10.0% and streaming
devices at 5.4%. Together with
speakers and consoles, TVs and
streaming devices represent 22.4% of
connected equipment, highlighting
entertainment’s substantial footprint TV
on the household network. 10.56%
Network equipment accounts for 6.2%,
while tablets contribute 4.8%. IP
cameras and home automation
devices add another 7.5%, extending Console
connectivity into monitoring and 3.10%
household control. “Other” remains the
largest category at 28.8%, with a very
Speakers
diverse mix of devices. The result is a Network equipment
3.28%
household network spanning personal 6.15%
computing, entertainment and physical
infrastructure, with protection needed Home automation
3.41%
across the full mix.
IP camera
4.07% Computer
12 9.99%
Tablet
OCTOBER 22, 2026 4.84% Streaming device
5.43%

THE INTERNET KEEPS KNOCKING
PORTSCANNING
A home router keeps a full calendar of unsolicited attention.
Across our protected households, the first 9 months of 2026 An automated probe asking an internet address which service
produced 4.85 billion port scan attempts - 19.2 million a day.
“doors” answer — remote desktop on 3389, SSH on 22, camera and
The average router recorded roughly two port scan attempts
NAS interfaces beyond. A scan is reconnaissance, not a break-in: it
every day, for the entire duration of the monitored period.
builds the candidate list for whatever the operator runs next.
Industrial scanners do this to every address, every day, forever.
Scanning is not an attack in itself; it is a recon step that may
precede one. And it is nearly the whole conversation: 90.1%
of the attack stream this year was reconnaissance. The next-
largest behavior - password bruteforcing - accounts for 8.7%.
13
OOCCTTOOBBEERR 2222,, 22002266

DoS / DDoS floods, 1.2
SSH brute force, 0.086
TOP ATTACKS
HTTP brute force, 0.039
FTP brute force, 0.034
Port scanning dominate so completely
that the rest of the attack stream has RDP brute force, 8.5
Weak-password attempts,
to be magnified to be seen at all.
0.027
SMB brute force, 0.019
4.85 billion scans, 90.1% of attack-
Telnet brute force, 0.01
category events - and 83.0% of
absolutely everything our sensors
Exploit patterns
logged this window. (LoginTooLong / command
injection), 0.002
Credential attacks come second. 466.6 Kerberos guesses, 0.0005
million brute-force events, 8.7% of the
HTTP probes,
stream. 455.0 million aimed at RDP,
0.00003
the Windows remote-desktop service:
97.8% of all protocol-level password
guessing. SSH, FTP, HTTP, SMB, Telnet
and Kerberos divide the scraps in the
single-digit millions.
Port scanning, 90.1
The behavior practitioners call an
exploit - matched LoginTooLong and
command-injection patterns - appears
91,846 times. 0.002% of the stream.
14
OCTOBER 22, 2026

Others, 9%
DVR, 1.90%
TV, 22.70%
Phone, 2%
TOP VULNERABLE
Set-top box, 2.20%
DEVICE FAMILIES
Home monitoring, 2.80%
Smart plugs account for 266.7 million
CVE observations in our window - the
second largest device class in the
Router, 3.50%
dataset. Concentration inside the class
is extreme, with a small number of
devices dominating the model-level
view.
Speakers, 4.70%
Smart plugs are the emblematic
lifecycle problem: cheap, invisible,
configured once, and left in the wall
long after their update window closes.
Four LG-branded labels in the top ten
are one television family in naming
IP camera, 6.90%
variants; combined, LG labels account
for 197.4 million observations - 16.6%
of the CVE rollup (the privacy side of
that screen: page 6).
Smart plug, 22.40%
Storage is the third pillar: MyCloud
(153.8M), Synology (48.5M) and QNAP
(23.3M) sum to 225.6 million — 18.7%
of observations.
15
NAS, 22%
OCTOBER 22, 2026

FROM BADBOX TO THE SECOND JOB
The BADBOX story covered in detail in the previous edition of this report was about cheap Android-based TV boxes and
streaming sticks that reached consumers already infected, or that pulled in a backdoor through their first software update.
Once resident, the malware turned the device into a residential proxy, an ad-fraud clickbot and a beachhead for subsequent
operations.
The economics outgrew the takedowns. In its June 2025 public warning, the FBI put BADBOX 2.0 at more than a million
compromised devices; Google moved against the advertising and distribution infrastructure around it. The playbook was
criminal end-to-end: hidden code, no consent, monetized bandwidth and trust.
The smart-TV proxy SDK described by Spur reaches a recognizably similar outcome - the household’s address moves
somebody else’s traffic - through what is presented as consent: an app, an EULA, a checkbox.
The mechanisms differ: BADBOX stole the connection; the SDK model buys it, cheaply, from users who may not
understand what a residential proxy is. To the network, the two exits look identical.
16
OOCCTTOOBBEERR 2222,, 22002266

SMART TV SETS
THE BIGGEST SINGLE SURFACE IN THE HOUSE
Televisions generate 270.3 million vulnerability observations in our window,
the largest count of any device class. One model label, the 2020 LG OLED C-
series, is six years old and still appears 29.1 million times.
A TV spends most of its decade in the same place: online, idle, powerful
enough to relay traffic, and - per this year’s Gamers Nexus findings - already in
the business of mapping its household. Old firmware keeps it exposed; a free
app can rent its address.
The television is where this report’s four roles converge in a single chassis: a
target of record, a sensor with a microphone and an ACR engine, and - for
whoever installs the right app - a proxy bolted to the wall.
Worth checking right now: check when the set left support, switch ACR and
voice features to the minimum you actually use, and delete apps you no
longer use.
17
OCTOBER 22, 2026

SMART PLUGS
CONFIGURED ONCE, UPDATED NEVER
Smart plugs account for 266.7 million observations across our dataset. The
economics explain the security. A plug is the cheapest networked computer a
household will ever buy; margins leave no budget for a patch pipeline, so end-
of-sale usually means end- of-support.
The device then stays in the wall for years - streaming no video, running no
apps, just holding an IP address and waiting. That profile - idle compute
behind a trusted residential address - is exactly what botnets and proxy
networks buy. A wall of these, unsupervised, is still infrastructure; it just isn’t
the owner’s.
The quickest fix: this is the one device class where replacement costs less
than remediation. If the vendor app is gone, the plug should be, too.
18
OCTOBER 22, 2026

NAS DEVICES
THE FAMILY ARCHIVE WITH AN IP ADDRESS
Network-attached storage records 261.6 million observations; three vendor
lines - WD MyCloud (153.8M), Synology (48.5M) and QNAP (23.3M) - hold
18.7% of everything in the window between them.
A NAS is built to listen: full server stack, file and media services, remote-
access features, admin panels - often on kernels years behind current. The
product design is the exposure, and the public register keeps feeding it: NVD
logged 48 QNAP CVEs and 13 Synology CVEs in 2026 through late
September.
Attackers read the same brochure their buyers did. A NAS holds the only copy
of the photo library, runs 24×7, and sits inside the LAN with reach to
everything - the purest “foothold” in the four-role framing of page 9, and a
proven payload for ransomware operators.
Floor rule: keep the NAS off the open internet entirely - no UPnP ports, no
exposed admin panel - and treat firmware updates as a subscription, not an
option.
19
OCTOBER 22, 2026

TOP CVES IN FIRMWARE
CVE Description / Root Cause Severity / Impact Affected Component
CVE-2025-39905 A bug in the Linux kernel’s CVSS 3.1 = 7 (High) Multiple versions affected
network-link management
code can cause two
operations to wait for each
other indefinitely.
CVE-2025-38204 Out-of-bounds read CVSS 3.1 = 7.1 (High) Multiple versions affected
vulnerability in the Journaled
File System (JFS)
implementation of the Linux
kernel.
CVE-2025-38704 Linux kernel vulnerability in CVSS 3.1 = 7.8 (High) Multiple versions affected
the Read-Copy-Update No-
Callback (RCU/NOCB)
subsystem
20
OCTOBER 22, 2026

m
d e
e m
n
ia o
|     |     |     |     |     |     |      | o    | l o ry |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ---- | ---- | ------ | --- | --- | --- | --- |
|     |     |     |     |     | m   | s q  | v    |  c     |     |     |     |     |
|     |     |     |     |     | e   | l in | e    | f o    |     |     |     |     |
|     |     |     |     |     | m   |      | rflo |  s rru |     |     |     |     |
e
|     |     |     |     |     | o ry    | je  |     | rv   |     |     |     |     |
| --- | --- | --- | --- | --- | ------- | --- | --- | ---- | --- | --- | --- | --- |
|     |     |     |     | d   |         | c   | w   | ic p |     |     |     |     |
|     |     |     |     | e n |  c      | tio |     | tio  |     |     |     |     |
|     |     |     |     | ia  | o       |     |     | e    |     |     |     |     |
|     |     |     |     |     | l o rru | n   |     | n    |     |     |     |     |
|     |     |     |     |     | f s     | p   |     |      |     |     |     |     |
|     |     |     |     |     | e       | tio |     |      |     |     |     |     |
|     |     |     |     |     | rv      | n   |     |      |     |     |     |     |
|     |     |     |     |     | ic      |     |     |      |     |     |     | w   |
|     |     |     |     |     | e       |     |     |      |     |     |     | o   |
erfl
|     |             |     | overflow |     |     |     |     |     |     |     |     | ov  |
| --- | ----------- | --- | -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     | DEVICES BY  |     |          |     |     |     |     | n   |     |     |     |     |
a s
VULNERABILITY
|     |     | sql injection |     |     |     | ro  |     |     |     |     |     |     |
| --- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
u
te
r
TYPE
memory corruption
IoT insecurity stems from simplicity and
scale. Overflow and DoS dominate
denial of service
across all device types, indicating poor
tv
memory safety and insufficient
dvr
validation.
Devices meant to simplify life, like
smart plugs, end up as the easiest
overflow
entry points, while data-heavy
|     | appliances like NAS units become the  |     |     |     |     |     |     |     |     |     |     | m em |
| --- | ------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- |
ory corruption
most valuable targets.
g
u
pl
|     | TVs, NAS, and smart plugs together      |     |     |     |     |     | art  |     |     |     |     |     |
| --- | --------------------------------------- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- |
|     | form the bulk of the modern IoT attack  |     |     |     | o n |     | m    |     |     |     |     |     |
|     |                                         |     |     | pti |     |     | s    |     |     |     |     |     |
|     | surface: complex, under-patched, and    |     |     | u   |     |     |      |     |     |     |     |     |
orr
|     | f u n c t io | n a ll y  e ssential, but often  |     | ory  c | e   |     |     |     |        |      | d   |     |
| --- | ------------ | -------------------------------- | --- | ------ | --- | --- | --- | --- | ------ | ---- | --- | --- |
|     |              |                                  |     |        | c   |     |     |     |        |      | e   |     |
|     |              |                                  |     | m      | vi  |     |     |     |        |      | n   | ia  |
|     | d e f e n c  | e le s s .                       | e   |        | er  |     |     |     |        |      |     |     |
|     |              |                                  | m   |        | s   |     |     |     |        |      |     | l o |
|     |              |                                  |     |        | of  |     |     |     |        |      |     | f s |
|     |              |                                  |     |        | al  |     |     |     |        | g    |     | e   |
|     |              |                                  |     |        | ni  |     |     |     | e      | a in |     | rv  |
|     |              |                                  |     |        | e   |     | w   |     | s x    |      |     | ic  |
|     |              |                                  |     | d      |     |     |     |     | q e    |  p   |     | e   |
|     |              |                                  |     |        |     |     | o   |     | l in c | riv  |     |     |
|     |              |                                  |     |        |     |     | fl  |     | u      |      |     |     |
| 21  |              |                                  |     |        |     |     | er  |     | je te  | ile  |     |     |
|     |              |                                  |     |        |     |     | v   |     |  c     |      |     |     |
|     |              |                                  |     |        |     |     | o   |     | c      | g    |     |     |
|     |              |                                  |     |        |     |     |     |     | tio o  | e    |     |     |
d
|     | OCTOBER 22, 2026 |     |     |     |     |     |     |     | n   | e   |     |     |
| --- | ---------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

CSRF
HTTP response splitting
SQL injection
WHAT ATTACKERS
TRY TO ACHIEVE
Directory traversal
Overflow dominates by a huge margin
(~54%) - bigger than every other Bypass restriction
category combined.
Adversarial capability is rare but
Obtain information
qualitatively different: gain privilege
(5.3%) + execute code (3.8%) + obtain
information (1.2%) = ~10.3% of total.
While small in numbers, these are the Execute code
categories that map to attacker
objectives
Gain privilege
Memory corruption
Denial of service
22
Overflow
OCTOBER 22, 2026
0 10 20 30 40 50 60

OBSERVATIONS AND TRENDS
The same three rooms of the house carry the load. Televisions, smart plugs and NAS appliances absorb 67.1% of all CVE
observations. (page 15). What unites them is not chipsets or vendors but arithmetic: replacement cycles of five to ten years against
support windows of two to four. Whatever else changes in IoT security, that gap decides where observations pile up.
Brute force has a monopoly platform: 97.8% of protocol-level password guessing targeted RDP (455.0 million of 466.6 million).
Attackers spend their credential budgets on services that open a usable console; the entertainment hardware is collateral address
space.
46.9% of CVE observations rate exactly 7.8 - the signature of a small number of common consumer firmware baselines scored
once and inherited everywhere (page 25).
One vendor family can dominate a category. LG-branded TV labels - several naming variants of one platform - carry 197.4 million
observations, 16.6% of the CVE rollup. The same TVs anchor this year’s privacy reporting (page 6). The concentration is a brand
artifact as much as a security artifact; we flag it rather than resolve it.
The ambient layer is structurally constant. Port scans were 93% of network-attack intercepts in the 2025 edition and 90.1% of the
attack stream now, on a footprint roughly 71% larger. The pressure tracks the size of the window, not the news cycle.
23
OCTOBER 22, 2026

VULNERABILITY
TYPES AND RISK
VALUES
Known (and fixed) CVEs represent the Weak Password
0.01%
vast majority of IoT vulnerabilities. Only
a fraction of attacks leverage weak
passwords or plaintext authentication.
HTTP Basic Auth
0.02%
CVE
Looking closer at the CVE distribution,
99.97%
we see that most vulnerabilities are
HIGH severity (CVSS 7.8) and depict a
very common IoT baseline flaw.
24
OCTOBER 22, 2026

A GUIDE TO IOT CVE OUTCOMES
| CVSS SCORE* | % OF TOTAL |                                 | NOTES |
| ----------- | ---------- | ------------------------------- | ----- |
| 7.0         | 15.5%      | Entry floor of the matched set. |       |
7.1 15% Typically network-reachable with preconditions — adjacency, configuration or user interaction.
| 7.2 | 8.4% | (same group as 7.1/7.5)                           |     |
| --- | ---- | ------------------------------------------------- | --- |
| 7.5 | 3.6% | (typically network-reachable with preconditions)  |     |
7.8 46.9% The spike — dominant consumer firmware baselines, inherited at scale.
8.8 2.4% One notch from critical; often pre-auth, LAN/WAN-reachable classes.
| 9.1 | 0.5% | (same group as 9.3)  |     |
| --- | ---- | -------------------- | --- |
9.3 1% Wormable classes under default configurations.
| 9.8 | 1.9% | Classic pre-auth remote-code-execution territory. |     |
| --- | ---- | ------------------------------------------------- | --- |
10 0.8% Maximum severity — remote, low complexity, total impact.
*CVSS Scores are computed using CVSS 3.1, or Common Vulnerability Scoring System version 3.1, a standardized framework used to assess and communicate the
severity of security vulnerabilities in software and systems.  The rest of 4% in the CVSS mappings are values lower than 7.
25
OCTOBER 22, 2026

LOOKING
AHEAD AT 2027
26
OOCCTTOOBBEERR 2222,, 22002266

1 Residential proxy operators
will chase weaker oversight
In 2027, we expect residential proxy operators to expand distribution through
inexpensive Android TV boxes, sideloaded apps and connected devices with less
restrictive software ecosystems. As major TV platforms tighten enforcement, developers
paid to bundle proxy software have an incentive to move to channels where scrutiny is
lower. The attraction remains the household’s internet connection: third parties can route
traffic through a residential IP address, while the owner bears the bandwidth cost and
potential consequences of abuse.
The indicator to watch is a shift in where proxy software appears, including alternative
app stores, preinstalled software and devices sold under multiple unfamiliar brands.
27
OOCCTTOOBBEERR 2222,, 22002266

2 Shared software flaws will
produce security incidents that
cross brand boundaries
In 2027, we expect more IoT vulnerability disclosures to implicate multiple brands
because their products share firmware components, connectivity libraries or underlying
hardware platforms. Attackers do not need to compromise a manufacturer’s
development pipeline to benefit from this concentration. A remotely exploitable flaw in a
widely reused component can provide a common entry point into otherwise unrelated
cameras, recorders and smart-home products.
The resulting exposure will depend on how quickly each manufacturer delivers a working
fix. Watch for coordinated disclosures covering multiple vendors, followed by uneven
patch availability that leaves some products vulnerable after others have been repaired.
28
OOCCTTOOBBEERR 2222,, 22002266

3 Smart-home privacy
investigations will follow data
across devices and accounts
In 2027, we expect greater scrutiny of how television viewing data, connected-device
activity and linked consumer accounts combine into household profiles. Individual
permissions reveal only part of this picture. Understanding the privacy impact requires
tracing which companies receive the data, how they connect it with other information,
and whether consumers can disable those uses without losing core device functions.
The indicator to watch is research and enforcement focused on data sharing between
device manufacturers, advertising platforms and commercial partners. Privacy
assessments will increasingly examine the full data relationship, rather than stopping at
whether a microphone is active or a television collects viewing history.
29
OOCCTTOOBBEERR 2222,, 22002266

HOW TO STAY SAFE
In our experience, many smart home compromises are linked to outdated, misconfigured, or
abandoned devices. Security demands visibility and continuous device monitoring.
• Update the router twice a year, on a schedule. The router is the perimeter this whole report is
measured from — 10.4 million of them generated every number here. Firmware that never updates
is the single largest avoidable risk.
• Retire devices past their support window - especially the cheap ones. The plug and TV classes
dominate our vulnerability charts (67% of observations with NAS, page 12) precisely because they
outlive their patch windows in silence. A $20 plug past end-of-life is a $20 lesson, not an heirloom.
• Keep device services off the open internet. No exposed admin panels; UPnP off at the router; the
NAS stays LAN-only - the class holding 18.7% of all observations should not be answering
strangers
• Use unique passwords; kill factory defaults. 466.6 million credential events this window — 97.8% of
protocol guesses aimed at remote-desktop doors — reward default-password hygiene more than
any other habit.
30
OOCCTTOOBBEERR 2222,, 22002266

The four roles described on page 10 - target, proxy, sensor, foothold - all
assume a stable boundary between the home network and the rest of the
internet. That boundary is the home router, and the threats described
across this report all run through it.
NETGEAR Armor puts a security layer inside that boundary. Powered by
Bitdefender, the platform combines network-level threat detection with
A ROUTER THAT
vulnerability and device-fingerprinting technologies across the household
- including the device classes this report names most often: televisions,
WATCHES THE
smart plugs, NAS devices and IP cameras.
WHOLE HOUSE
A modern home-security layer needs to see all four roles, identify the
device in each case, and provide the household owner with the evidence
to act.
Disclosure: Bitdefender provides the security technology that powers
NETGEAR Armor and has a commercial interest in its distribution. This
report was prepared using Bitdefender and NETGEAR telemetry.
31
OOCCTTOOBBEERR 2222,, 22002266

I. General Disclaimer Regarding the Nature and Purpose of the Report The fact that we mention them in the report does not mean that we consider them involved, complicit, or
negligent in connection with the situations described.
This report serves an exclusively informational and educational purpose. It does not constitute and does
not replace legal, financial, investment, or any other form of professional advice. The information All trademarks, trade names, and logos mentioned belong to their respective owners and are used solely
contained in this document reflects how Bitdefender has analyzed and interpreted its own technical data for identification and reference purposes
(telemetry) and should not be treated as absolute truths or as a complete picture of digital threats
worldwide.
V. Disclaimer Regarding Statements Related to Public Authorities and Third-Party Reporting
The report is published in good faith, to raise awareness of online threats and to contribute to a safer
digital environment. Bitdefender does not warrant that the information is accurate, complete, or up to Information about the actions of public authorities referenced in this report — including Slovakia's
date, and assumes no responsibility for decisions that readers may make based on this report. National Security Authority (NBÚ), the United States Cybersecurity and Infrastructure Security Agency
(CISA), the United States Federal Bureau of Investigation (FBI), and Iran's Supreme Council of Cyberspace-
II. Disclaimer Regarding Methodology and Data Limitations as well as the third-party reporting cited (including the Financial Times, Spur and Gamers Nexus) —
originates from public sources: official reports, press releases, advisories, and journalistic articles.
The data in this report originates from Bitdefender's proprietary systems (telemetry), collected between Bitdefender has not independently verified the accuracy or completeness of this information and does not
January 2026 - September 2026, through the company's products and services. They reflect only what express opinions on the legality, proportionality, or effectiveness of the respective authorities' actions.
Bitdefender was able to observe through its own infrastructure and do not represent a complete picture or
an official statistic of IoT threats at the global, regional, or national level. VI. Disclaimer Regarding Limitation of Liability
Estimates and projections are based on internal analytical models, which may have limitations - for To the maximum extent permitted by law, Bitdefender, its affiliated companies, directors, employees, and
example, incomplete samples, selection bias, or variations over time. The figures and percentages in the collaborators shall not be liable for any damages - direct or indirect, foreseeable or unforeseeable - that
report should be read as indicative markers, not as exact measurements. may result from the use, interpretation, or inability to use the information contained in this report. This
limitation applies regardless of the legal basis invoked (contract, tort, strict liability, or any other ground,
When we classify messages, links, calls, or advertisements as "risky," "malicious," or "fraudulent," we do but does not apply to damage caused intentionally or through gross negligence, or where liability cannot
so based on automated technical criteria. This does not mean that they automatically constitute criminal be determined under mandatory law.
offenses or regulatory violations from a legal standpoint - only judicial and regulatory authorities can
make such a determination. VII. Disclaimer Regarding Governing Law and Jurisdiction
III. Disclaimer Regarding Personal Data Protection This report and any disputes related to its content are governed by Romanian law. Any litigation shall be
resolved exclusively by the courts of Bucharest, Romania, subject to any applicable mandatory rules of
Bitdefender processes the analyzed data in compliance with the European data protection regulation private international law. Nothing in this section deprives consumers of the protection of mandatory
provisions of the law of their habitual residence or of their right to bring proceedings before the courts of
(GDPR - Regulation (EU) 2016/679), applicable national legislation, and internal privacy policies. All data that place.
presented in the report is aggregated and anonymized - in other words, no individual can be identified
based on the published information. VIII. Disclaimer Regarding Updates and Validity of Information
IV. Disclaimer Regarding Third Parties Mentioned in the Report The information in this report is valid as of the date of publication and reflects what was known at that
time. Bitdefender is under no obligation to update, revise, or correct the report after publication.
Cybersecurity threats evolve rapidly, and the data presented herein may become outdated or inaccurate
When we mention platforms, companies, brands, public figures, or authorities in this report, we do so
solely to describe and document the phenomenon from a cybersecurity perspective. We do not accuse or over time.
suggest that these entities have violated the law or bear any fault.
32
OCTOBER 22, 2026

WWW.BITDEFENDER.COM/IOT

<!-- CONVERSION_METADATA: {"source": "https://github.com/jacobdjwilson/awesome-annual-security-reports", "date": "2027-01-01", "model": "unknown"} -->
