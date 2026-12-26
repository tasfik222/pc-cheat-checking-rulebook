# pc-cheat-checking-rulebook
PC cheat checking rulebook and anti-cheat inspection guide for esports tournaments.anti-cheat, pc-check, cheat-detection, esports, tournament-rules, digital-forensics, rulebook, competitive-gaming

# PC Cheat Checking Rulebook for Esports Tournaments

Official Competitive Integrity and PC Inspection Standard · Author: Tasfik Abdullah

A **PC check guide and anti-cheat inspection rulebook** for esports and competitive gaming tournaments. It covers how to check a PC for cheats, live inspection, Windows forensic artifacts (Prefetch, Amcache, Shimcache, BAM, UserAssist), cheat logs, DMA hardware cheats, evidence handling, penalties and appeals.

**Useful for:** tournament organizers, PC checkers, anti-cheat staff, team managers and players.

## Article 1. Purpose, Scope and Authority

1.1 **Purpose.** This Rulebook sets the mandatory standard for inspecting computers used in competitive gaming, so that every match is fair and every decision rests on verifiable evidence.

1.2 **Scope.** It binds all players, team managers, coaches, PC Checkers, administrators, investigators, reviewers and technical supervisors, for both LAN and online events.

1.3 **Authority.** Inspections are conducted only by personnel authorized in writing by the Tournament Organizer. No individual may create new rules or penalties.

1.4 **Acceptance.** Registration requires written or recorded digital acceptance of this Rulebook. A player under 18 also requires the consent of a parent or legal guardian.

1.5 **Precedence.** Applicable law prevails over this Rulebook. This Rulebook prevails over informal instructions from staff.

## Article 2. Definitions

| Term | Meaning |
| --- | --- |
| Cheat | Any software, hardware or method that gives a prohibited competitive advantage. |
| Inspection | An authorized, limited examination of a player’s system for compliance. |
| Checker | A staff member authorized to perform inspections. |
| Reviewer | A qualified person, independent of the original Checker, who verifies findings. |
| Artifact | A system record that may indicate past activity. |
| Tampering | Any act that destroys, hides or alters potential evidence after notice of inspection. |

## Article 3. Prohibited Conduct

3.1 **Game cheats.** Aimbots, triggerbots, wallhacks, ESP, radar hacks, recoil or no-recoil cheats, speed and teleport hacks, and any memory-based game manipulation.

3.2 **Unauthorized modification.** Altered game executables, libraries or configuration files, injection frameworks, unapproved launchers, and tools that interfere with the anti-cheat system.

3.3 **Automation.** Gameplay scripts, unapproved macros, automated aiming and input manipulation.

3.4 **Hardware cheats.** Direct memory access (DMA) devices, input-spoofing adapters, secondary computers used to assist play, and peripherals running prohibited scripts.

3.5 **External assistance.** Stream sniping, unauthorized overlays, live coaching outside permitted windows, and account sharing or substitute players.

3.6 **Obstruction.** Tampering, refusing a properly authorized inspection, or giving false information.

3.7 **Permitted exceptions.** Accessibility tools and peripheral software are allowed when declared before the match and approved under the event’s rules. The Organizer shall publish an allowed-software list for each event.

## Article 4. Inspection Procedure

4.1 **Grounds.** An inspection may be routine, random, or triggered by a documented report or anti-cheat alert. Random selection must follow a recorded, impartial method.

4.2 **Before inspection.** The Checker shall:

1. Verify the player’s identity and assigned computer.
2. Show proof of their own authorization.
3. Explain the scope, tools and expected duration.
4. Confirm and record the player’s consent.
5. Start a screen recording and an inspection log.
6. Record the Windows version, hardware, connected devices and system time zone.

4.3 **During inspection.** The player, and a guardian or team representative if requested, may observe. The player performs or watches every action on their own system. Online inspections take place in a recorded session through an approved method, and remote access ends when the session ends.

4.4 **Order of examination.** Volatile information is collected first: running processes and network connections. Persistence, files and historical artifacts follow. The computer should not be restarted before volatile information is recorded.

4.5 **Tools.** Checkers shall use tools on the approved list, except as permitted under 4.7. All tools are downloaded from their official or original sources, with version numbers recorded. Recommended tools are Microsoft Sysinternals Process Explorer, Process Monitor, Autoruns, TCPView and Sigcheck, and Windows Event Viewer. Checkers shall not upload a player’s files to any external service without specific consent.

4.6 **Refusal.** A player may decline. The Checker records the refusal and explains its consequence under Article 10. No force, threat or covert access is permitted.

4.7 **Self-developed and unofficial tools.** A Checker may use a self-developed or unofficial tool only after proving that it is not harmful to the player’s system or data. The proof is shown before use to the player and the Reviewer or Technical Supervisor, and recorded in the inspection log with the tool’s name, version, source and SHA-256 hash. A tool that has not been proven safe shall not be run.

4.8 **Mandatory live inspection.** The full check shall be conducted live, from the first step to the final one. The player must be able to watch every action, on site or through a live screen-sharing session. No part of the check may be carried out secretly or offline. If the live session is interrupted, the check pauses until it resumes. Later analysis of evidence collected during the live check follows Article 6.

## Article 5. Technical Examination Standards

5.1 **Processes and persistence.** Examine process paths, digital signatures, parent and child relationships, loaded modules, startup entries, services, scheduled tasks and Run or RunOnce keys. A name or an unfamiliar entry alone proves nothing.

5.2 **Files and artifacts.** Relevant sources include Prefetch, Amcache, AppCompatCache (Shimcache), BAM and DAM, UserAssist, ShellBags, LNK files, Jump Lists and event logs.

5.3 **Limits of artifacts.** Shimcache or Amcache entries do not by themselves prove that a program ran. Records may be missing for ordinary reasons. Timestamps must be converted to a common time zone and compared with the match schedule.

5.4 **Memory forensics.** Memory capture requires a trained investigator, a documented reason and separate consent, because it can contain passwords and private messages. Analysis may cover injected modules, unusual thread start addresses, Virtual Address Descriptor (VAD) records and memory protections. Read-write-execute memory alone is not proof of cheating.

5.5 **Devices and network.** Examine connected hardware, device history, remote access tools, virtual machines and unexplained network connections. Remote access software is judged under the event’s specific rules.

5.6 **Corroboration.** A confirmed violation requires either one piece of Level A evidence or at least two independent Level B indicators that together meet the standard in Article 7.

5.7 **Cheat logs.** Any file, process, registry record, execution artifact, download record, driver, device record or other trace that matches or closely resembles a cheat shall be recorded as a cheat log, in one of two categories.

| Category | Criteria | Effect |
| --- | --- | --- |
| Confirmed Cheat Log | A direct, verified match with a known cheat, such as an identical file hash, a unique code signature, or a loader or driver positively identified by analysis | Level A evidence of the cheat’s presence. It is treated as a violation after independent verification, unless the player’s evidence shows a legitimate cause. |
| Suspected Cheat Log | A partial or indirect resemblance, such as a similar file name, folder, string, website record or behaviour | Level B or C evidence. The case is placed Under Review and no penalty is issued on resemblance alone. |

5.8 **Recording and verification.** For each cheat log the Checker records the item, its location, timestamps, hash where available, the cheat it resembles, the reason for the match and a screen capture. The Reviewer checks possible legitimate causes, including security software, development tools, peripheral software, file name coincidence and files that were downloaded but never run. The player is shown the log and may explain it before a decision.

## Article 6. Evidence and Chain of Custody

6.1 Each item of evidence receives a unique ID, collection time, collector name, method and, for files, a SHA-256 hash.

6.2 Originals are preserved unaltered. Analysis is performed on copies where possible.

6.3 Every transfer or access is entered in a chain-of-custody log. Evidence is encrypted and limited to authorized personnel.

6.4 Evidence is retained for \[number\] days after the case closes, then securely deleted unless the law or an open appeal requires otherwise.

| Level | Classification | Effect |
| --- | --- | --- |
| A | Direct and independently verifiable proof of a specific violation | May support a confirmed violation |
| B | Strong indicator consistent with a violation | Needs independent corroboration |
| C | Suspicious but unverified indicator | Further review only |
| D | Informational or legitimate activity | No action |

## Article 7. Findings and Decisions

7.1 **Burden of proof.** The Organizer must prove the violation. The player does not have to prove innocence.

7.2 **Standard of proof.** A violation is confirmed only when the evidence makes it clearly and substantially more likely than not, considering all reasonable innocent explanations.

7.3 **Two-person rule.** No confirmed violation is issued without verification by an independent Reviewer.

| Status | Meaning |
| --- | --- |
| CLEAN | No violation identified within the scope of this inspection. |
| UNDER REVIEW | Further analysis is in progress. |
| SUSPICIOUS | Multiple relevant indicators exist, but no violation is established. |
| CONFIRMED VIOLATION | The standard of proof is met and independently verified. |
| INCONCLUSIVE | Evidence or technical limits prevent a reliable conclusion. |

7.4 **Timelines.** A review shall be completed within \[number\] hours. Any provisional suspension must be written, reasoned and time-limited.

## Article 8. Checker Qualifications and Conduct

8.1 A Checker must complete the organization’s training, pass its assessment and sign a confidentiality and conflict-of-interest declaration.

8.2 A Checker shall not inspect a player from their own team, a rival with a direct stake, or anyone with whom they have a personal or financial conflict.

8.3 The following are prohibited: harassment, fabricating or hiding evidence, unauthorized data access or copying, altering a system without authorization, accepting any payment or gift connected to a result, and disclosing case information.

8.4 Breaches may lead to removal, a ban from the organization and referral to the relevant authorities.

## Article 9. Player Rights, Duties and Privacy

9.1 **Rights.** Players may know the rules, observe the inspection, receive written findings, see the evidence relied on, respond with their own evidence, have a representative and appeal.

9.2 **Duties.** Players shall cooperate, declare permitted tools, answer truthfully and preserve the state of their system once notified.

9.3 **Privacy.** Inspection is limited to what is reasonably necessary. Checkers shall not ask for passwords or open personal documents, photos, private messages or browsing history unless a specific, documented integrity reason exists, the law permits it and the player gives separate consent. The player closes personal applications before inspection begins.

9.4 **Public statements.** No player may be publicly named as a cheater before a final decision. Public notices state only the rule breached and the penalty.

## Article 10. Penalties

| Violation | First offence | Repeat offence |
| --- | --- | --- |
| Undeclared but otherwise permissible software | Warning | Match disqualification |
| Prohibited macro or automation | Match disqualification and up to 6 months ban | 12 to 24 months ban |
| Confirmed game or hardware cheat | Tournament disqualification and 24 months ban | Permanent ban |
| Refusal of an authorized inspection | Match disqualification | Tournament disqualification and ban up to 12 months |
| Proven evidence tampering | Tournament disqualification and 12 months ban | Permanent ban |
| False report made in bad faith | Warning or suspension | Ban up to 12 months |

10.1 **Aggravating factors:** repetition, planning, involvement of others, prize gain and leadership roles.

10.2 **Mitigating factors:** prompt honest disclosure, age, a verified technical explanation and lack of competitive effect.

10.3 Team penalties apply only where team involvement or knowledge is established, or where the event rules expressly provide for forfeiting affected matches.

## Article 11. Appeals

11.1 An appeal must be filed within \[7\] days of written notice, stating the player’s name, tournament, match ID, decision, grounds and supporting evidence.

11.2 An Appeal Panel of at least three people, none involved in the original decision, shall review it.

11.3 The Panel may uphold, reduce, overturn or return the case for further analysis, and shall give written reasons within \[14\] days.

11.4 The Panel’s decision is final within the organization, without limiting any legal right of the player.

## Article 12. Amendments and Interpretation

12.1 Amendments require written approval, a new version number and public notice before taking effect. They do not apply retroactively.

12.2 The Organizer interprets this Rulebook consistently with its purpose, fairness and applicable law. Technical conclusions shall never be changed for administrative convenience.

*Fair Play. Verified Evidence. Due Process.*
