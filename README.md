![CTF Investigation by Turki Alajmi with a luminous fingerprint over circuit traces](assets/banner.png)

# Web exposure and Linux privilege escalation

**Turki Alajmi | La Trobe University | CSE3002**

I investigated a single Linux virtual machine in a controlled academic capture the flag lab. I confirmed that exposed web content disclosed a secret, verified command injection in the web application and recovered passwords for two lab accounts. I then verified root access using the identity reported by Linux.

**Scope.** This was a university exercise. All findings concern the lab machine. The defensive lessons are recommendations. I did not assess a client environment or measure production impact.

## Investigation map

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/investigation_flow.png">
  <img src="assets/investigation_flow.gif" alt="Five phases in reading order from service discovery through data exposure, web execution, account review and root verification">
</picture>

[View the static investigation map](assets/investigation_flow.png)

The map follows the order of the investigation. The archive disclosure and command injection were separate web findings. The evidence does not establish that one was necessary for the other.

## 01   Service discovery

**Observation.** The first question was which services the machine exposed. The scan identified web access and remote login, but several other responses remained unclassified.

![Two rows marked open for SSH and HTTP](assets/services.png)

*Figure 01. The service inventory shows SSH and HTTP in an open state. Source page 2.*

The two rows established that both services were reachable. They gave me a reason to examine the web application, but neither row established a vulnerability or a successful login.

![The scanner reports five unrecognized services despite receiving data](assets/unknown.png)

*Figure 02. Five responses remained unidentified by the scanner. Source page 2.*

The scanner received data without identifying every service. I kept those responses separate from the confirmed service names. The scan and its written summary also differ on the total, so I have omitted an overall count.

**Outcome.** I established a starting point for web analysis while preserving the limits of the service inventory.

**Defensive lesson.** Compare reachable services with an approved inventory. An unidentified response merits review before anyone assigns it a purpose or a risk rating.

## 02   Data exposure

**Observation.** An encoded web listing pointed to content that the application made available. I found a directory index and a QR image. The key question was whether the exposed material revealed anything that granted access to protected content.

![Directory index showing a Name column and a Parent Directory link](assets/listing.png)

*Figure 03. The browser displays directory navigation. Source page 4.*

The parent link and column heading show how the server presented the directory. The original listing also displayed an image entry. The index establishes visibility, while the next two exhibits explain why that visibility mattered.

![The scanned text begins with a vCard version 3 header](assets/card.png)

*Figure 04. The decoded QR content begins with a contact record header. Source page 4.*

I identified the decoded content as a vCard. The full record disclosed the archive password, as documented on pages 10 and 20. Only the record header is shown here because the QR image itself would reproduce the secret.

![The archive utility reports successful extraction and two files](assets/archive.png)

*Figure 05. The archive utility reports a successful extraction of two files. Source page 5.*

The extraction result established that the exposed information was usable. The written account on page 20 lists more items than this capture shows. I can confirm the successful extraction, but the screenshot alone cannot establish a complete inventory.

**Outcome.** I connected a disclosure in web content to access to a protected archive. The evidence supports that specific result without assuming that every file described later came from this extraction.

**Defensive lesson.** Keep secrets out of public content, including encoded records and images. Restrict access to sensitive files independently of whether the server lists them. Disabling directory browsing alone would leave a directly accessible file exposed.

## 03   Web execution

**Observation.** The lab dashboard included a task referring to command injection. I treated that label as a lead and looked for evidence of what the application actually did.

![A dashboard task reads Test Command Injection](assets/clue.png)

*Figure 06. A task label in the application response identifies the issue to examine. Source page 7.*

The words in the dashboard describe a test. They cannot establish that the application ran anything. The stronger evidence was the response documented on page 23, which returned the identity of the web service account.

**Outcome.** I confirmed that input to the web application could cause the operating system to run commands under the service account. That established application level execution. It did not establish administrator access.

**Defensive lesson.** Keep user input separate from operating system commands. Review unexpected activity under a web service account and restrict the resources that identity can access.

## 04   Account review

**Observation.** The account review raised a different question. Could the stored password data reveal usable account secrets? I examined the local account records and recovered passwords for two lab accounts from stored hashes.

![The virtual machine console identifies Debian GNU Linux](assets/platform.png)

*Figure 07. The console identifies the Debian GNU/Linux environment. Source page 29.*

The console places the account review on the Linux machine. The uncropped capture also shows account activity. The platform label cannot prove password recovery, so I rely on the account results recorded on pages 10 and 13 for that finding.

**Outcome.** I documented two recoverable account passwords. I kept that result separate from the service account finding and the later privilege checks. The evidence does not show that both passwords were required for root access.

**Defensive lesson.** Protect stored password data from unnecessary access and discourage predictable passwords. Review authentication events alongside activity under service identities so that a change in account context is visible.

## 05   Root verification

**Observation.** The report describes a Linux utility with elevated permissions on pages 11 and 25. I examined the resulting session identity to distinguish the permissions a process could exercise from the identity associated with the session.

![The effective user and group fields both show root](assets/effective.png)

*Figure 08. The effective user and group both indicate root privileges. Source page 30.*

A process can exercise elevated permissions while retaining a different original identity. This excerpt shows the effective privileges. It does not establish that someone authenticated directly as an administrator.

![The lab displays a congratulatory message for reaching root](assets/message.png)

*Figure 09. The lab displays its completion message. Source page 16.*

The message records the intended challenge outcome. Text printed by a challenge can be copied or displayed independently of a session’s permissions, so I checked the identity output as well.

![Linux reports root for the user, group and group membership](assets/access.png)

*Figure 10. The session reports root as its user and group. Source page 16.*

This result goes beyond the effective fields in Figure 08. The reported user and group themselves are root. The distinction is why I use this output as the strongest evidence of the final privilege level.

**Outcome.** I verified root access on the lab machine. The results table on page 17 and conclusion on page 33 record completion of all five challenge objectives. These objectives are separate from the five editorial phases used here.

**Defensive lesson.** Review which utilities can run with elevated permissions and whether they need them. Investigate unexpected changes in effective identity even when the original account remains unchanged.

## 06   Findings and defensive lessons

Each row connects one lab observation to a recommended safeguard. The pairs are independent. The animation highlights the connections without ranking the findings or showing a sequence of events.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/defensive_map.png">
  <img src="assets/defensive_map.gif" alt="Unidentified services call for inventory review. Exposed secrets call for removing secrets from public files. Command injection calls for separating input from system commands. Recoverable passwords call for protecting hashes and avoiding weak passwords. Elevated utility privileges call for restricting which utilities can run as root.">
</picture>

[View the static map of findings and defensive lessons](assets/defensive_map.png)

**How to read the evidence.** The unidentified services call for an inventory check because their purpose was unclear. The archive disclosure calls for a different review. A secret in a public file remains exposed even when the directory listing is hidden.

The privilege findings also raise two distinct questions. Which actions can the web application request, and which permissions does Linux grant the process? A review should address both boundaries. The source documents no tests of these safeguards.

## 07   What the investigation demonstrated

The most important distinction was between a clue and a verified result. A directory index showed visibility. The extraction result showed access. A dashboard label suggested a weakness. The application response established execution. Linux identity output established the privilege level.

**Skills demonstrated.** Network service analysis, web security testing, encoded data interpretation, password auditing, Linux privilege analysis and evidence reporting.

**Evidence note.** Page references follow the original 34 page CSE3002 submission. The figures are permanent crops of original screenshots. The source document and sensitive values are excluded from this portfolio.
