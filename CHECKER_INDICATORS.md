# PC Cheat Investigation Indicators

A reference list for PC checkers. **An indicator is a reason to investigate, not proof of cheating.** Every finding needs independent verification under the [Rulebook](README.md). Private data such as browsing, account, clipboard and payment records needs a documented reason and the player’s separate consent (Article 9.3).

## Files and system

1. Executable with a known cheat name
2. DLL with a known cheat name
3. Folder with a known cheat name
4. Unsigned executable with a random name
5. File imitating a system file name
6. System file running from the wrong folder
7. Executable hidden by a changed extension
8. Double-extension file
9. Suspicious hidden or system-attribute file
10. Executable run from Temp
11. Unknown program in AppData
12. Cheat archive in Downloads
13. Suspicious password-protected archive
14. Cheat loader or injector
15. Game offset or address file
16. Aim, ESP or FOV configuration
17. Cheat script source code
18. Cheat installation instructions
19. Invalid or revoked signature
20. Altered timestamps
21. Packed or obfuscated unknown executable
22. Cheat file in Recycle Bin
23. File hidden in an Alternate Data Stream
24. Mounted VHD or ISO image
25. Encrypted container
26. RAM disk
27. Folder hidden through a link or junction
28. Unknown bootloader or EFI file
29. Changed boot configuration
30. Deleted volume shadow copies
31. Archive holding a cheat that was never extracted
32. Installer that drops an unknown executable

## Process and memory

33. Unknown process holding a handle to the game
34. Unknown program reading game memory
35. Program writing game memory
36. Unsigned module in the game
37. Module with no file on disk
38. Signs of manually mapped code
39. Unusual thread start address
40. Hooks or patches in game code
41. Signs of process hollowing
42. Wrong parent process
43. Hidden process
44. Unknown overlay over the game
45. Hijacked legitimate overlay
46. Debugger running during a match
47. Memory editor
48. Suspicious APC in the game process
49. Signs of thread hijacking
50. Unknown shared memory or named pipe
51. Window hidden from screen capture
52. Helper process that starts with the game
53. Unknown process with unexplained high privileges
54. Game launched through an unknown parent launcher

## Driver, kernel and anti-cheat

55. Vulnerable driver loaded
56. Driver mapper
57. Test Signing Mode enabled
58. Driver Signature Enforcement disabled
59. Kernel debugging enabled
60. Driver service with a random name
61. Service entry of a deleted driver
62. Hardware ID spoofer
63. Modified kernel callbacks
64. Anti-cheat module fails to load
65. Anti-cheat file hash mismatch
66. Modified anti-cheat service
67. Blocked anti-cheat connection to its server
68. Unknown hypervisor running under Windows

## Execution records and logs

69. Cheat record in Prefetch
70. Cheat entry in Amcache
71. Cheat path in Shimcache
72. BAM or DAM record
73. UserAssist record
74. MUICache entry
75. Cheat file in Jump Lists
76. LNK shortcut to a cheat
77. Cheat folder in ShellBags
78. Recent Files record
79. Unknown application activity in SRUM
80. Crash report naming a cheat module
81. Defender detection history
82. Quarantined cheat file
83. Error report for a loader
84. Driver installation log entry
85. Unknown service installation event
86. Blocked driver in Code Integrity logs
87. Cheat menu image in thumbnail cache
88. Cheat file in Windows Search index
89. Gap in logs around match time
90. USB connection time matching the match

## Persistence and scripts

91. Unknown startup entry
92. Suspicious Run or RunOnce key
93. Unknown scheduled task
94. Unknown Windows service
95. WMI event subscription
96. Image File Execution Options debugger entry
97. AppInit or AppCert DLL entry
98. COM hijacking
99. DLL search order hijacking
100. Modified Winlogon entry
101. Unknown LSA or print monitor DLL
102. Encoded PowerShell command
103. Cheat command in PowerShell history
104. Suspicious script block log
105. Suspicious BAT, CMD or VBS script
106. Execution Policy bypass
107. Script that deletes itself after running
108. Task that runs only while the game is open

## Network and accounts

109. Cheat website in DNS records
110. Connection to a cheat server
111. Cheat download history
112. Cheat loader login or key check
113. Cheat subscription payment record
114. Unknown proxy or tunnel
115. Game packet interception tool
116. Unknown firewall allow rule
117. Modified hosts file
118. Unapproved remote access session
119. Cheat command in clipboard history
120. Cheat alert in notification history
121. Second account used to hide activity
122. Cloud storage download of a suspicious file

## Hardware and external help

123. Unknown PCIe device
124. Signs of a spoofed device ID
125. Input adapter or converter
126. Scripted microcontroller device
127. Macro stored on mouse or keyboard
128. Second PC fed by a capture card
129. Video or input cable to a second PC
130. Unexplained USB history
131. Unknown network card
132. Video fuser device
133. Software sending input over a network
134. Radar on an extra monitor
135. Web radar on a phone or tablet
136. Hidden earpiece or unauthorized call
137. Stream sniping
138. Player substitution or account sharing
139. Controller script adapter
140. Modified peripheral firmware
141. Modified network adapter used by a DMA setup
142. Undeclared second monitor or capture output

## Automation

143. No-recoil macro
144. Gameplay automation script
145. Recoil script in mouse software
146. Triggerbot script
147. Colour or pixel detection tool
148. AI aiming tool using screen capture
149. Aim model file
150. Rapid-fire or bunny-hop script
151. Input timing too uniform to be manual

## Tampering and environment

152. Cleared event logs
153. Deleted or disabled Prefetch
154. Deleted USN Journal
155. Cleaner run just before inspection
156. Changed system time
157. Disabled antivirus
158. Suspicious antivirus exclusion
159. Secure Boot suddenly disabled
160. Restart or shutdown during inspection
161. File wiping tool
162. Windows reinstalled just before inspection
163. Unapproved virtual machine
164. Unknown dual boot
165. Program run from an external drive
166. Game file hash mismatch
167. Modified game configuration
168. Hidden second user account
169. Recycle Bin emptied just before inspection
170. Browser history cleared after inspection notice

## Player behaviour

171. Refusing inspection
172. Deliberately delaying inspection
173. Removing or unplugging devices
174. False or contradictory statements
175. Undeclared software
176. Closing programs after inspection notice
177. Trying to influence or pay the Checker

---

**This list is not exhaustive.** New cheats and methods keep appearing, so there may be indicators that are not listed here. Checkers may record any other relevant finding and verify it under the same rules.
