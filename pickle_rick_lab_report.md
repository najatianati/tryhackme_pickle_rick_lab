
# Penetration Testing Lab Report: Pickle Rick CTF

**Platform:** TryHackMe  
**Room:** Pickle Rick (Offensive Red Team CTF)  
**Target Machine IP:** `10.48.186.192`  
**Assigned Attacker IP:** `192.168.188.13` (OpenVPN)  
**VPN Server:** `ap-south-1-aynajatib5-regular`  
**Student Account:** `aynajatib5`  
**Completion Status:** Completed  
**Date:** November 21, 2026

---

# Executive Summary
<div align="justify">
  
This report presents the penetration testing activities carried out against the Pickle Rick CTF machine hosted on the TryHackMe platform. The main objective of this practical exercise was to identify security weaknesses in the target system, gain access to the web application, execute commands on the server, and retrieve all three required ingredient flags.

The assessment was performed using Kali Linux as the attacking machine, connected to the TryHackMe network through an OpenVPN connection. Several penetration testing techniques were used throughout the exercise, including network reconnaissance, service discovery, web application enumeration, credential gathering, initial access, command execution, and privilege escalation.

During the assessment, a username was discovered in the website's HTML source code, while a password-like string was found in the `robots.txt` file. These findings were used to access the web portal, which provided a command execution interface. Further investigation allowed the retrieval of the first two ingredient flags. Finally, the sudo permissions of the web server account were examined and used to access the root directory, allowing the third ingredient flag to be retrieved.

All three required ingredient flags were successfully recovered, demonstrating the security weaknesses present in the target system.

---

# 1. Challenge Room & Environment Setup

The Pickle Rick CTF challenge was performed using the TryHackMe platform. TryHackMe provides an isolated environment where users can practise penetration testing techniques against intentionally vulnerable machines.

Before starting the assessment, the challenge room was accessed and the target virtual machine was started. Since the target machine operates within the TryHackMe network, an OpenVPN connection was required to establish communication between the attacking machine and the target system.

The OpenVPN connection allowed the attacking machine to access the private IP address assigned to the target machine. Without an active VPN connection, the target machine would not be reachable through the lab network.

<div align="center">

![Figure 1: TryHackMe Pickle Rick Challenge Room Overview](reports/figure1_room_overview.png)

*Figure 1: TryHackMe Pickle Rick challenge room overview page.*

</div>

After starting the challenge machine, the OpenVPN client was connected using the configuration file provided by TryHackMe. Once the connection was successful, the attacking machine received the IP address `192.168.188.13`.

<div align="center">

![Figure 2: OpenVPN Client Connection Confirmation](reports/figure2_vpn_connected.png)

*Figure 2: OpenVPN GUI connection popup confirming the assigned local IP address 192.168.188.13.*

</div>

## Network Connectivity Verification

After establishing the VPN connection, network connectivity to the target machine was tested using the `ping` command from the Windows Command Prompt.

The following command was executed:

```bash
ping 10.48.186.192
```

The ping command sends ICMP echo requests to the target machine and waits for responses. Receiving replies indicates that the target machine is reachable through the established network connection.

<div align="center">

![Figure 3: Target System Ping Verification](reports/figure3_ping_target.png)

*Figure 3: Successful ICMP ping output confirming network connectivity to the target machine.*

</div>

Based on the successful ping responses, the network connection between the attacking machine and the target system was confirmed. This verification was important because it ensured that the penetration testing activities could continue without network connectivity problems.

---

# 2. Reconnaissance & Service Discovery

After confirming network connectivity, the next stage involved performing reconnaissance to identify the services running on the target machine.

Reconnaissance is an important part of penetration testing because it helps identify which services are available and where potential security weaknesses may exist. In this exercise, Nmap was used to scan the target machine and identify its open ports, service names, and version information.

The scan was performed against the target IP address `10.48.186.192`.

<div align="center">

![Figure 4: Nmap Port and Service Scan Output](reports/figure4_nmap_scan.png)

*Figure 4: Nmap scan output identifying the open SSH and HTTP services.*

</div>

## Summary of Discovered Services

The Nmap scan identified two open TCP ports on the target machine:

| Port | Protocol | Service | Version Banner | Security Relevance |
|---|---|---|---|---|
| 22 | TCP | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 | Provides remote access to the Linux system when valid authentication details are available. |
| 80 | TCP | HTTP | Apache httpd 2.4.41 (Ubuntu) | Hosts the web application and provides a possible entry point for further investigation. |

The first discovered service was SSH running on port 22. SSH is commonly used to manage Linux systems remotely through an encrypted connection. Although the service was available, valid authentication details were still required before remote access could be obtained.

The second service was HTTP running on port 80, which was provided by the Apache web server. This service was particularly important because it hosted the Pickle Rick web application. Since the website was accessible through a browser, it became the main area for further investigation.

Based on these findings, the web application was selected as the initial focus of the assessment. The next step was to inspect the website and search for information that could help identify possible weaknesses or access credentials.

---

# 3. Web Application Enumeration & Credential Gathering

After identifying the HTTP service, the target website was accessed through a web browser using the following URL:

`http://10.48.186.192`

The website displayed a Rick and Morty-themed landing page titled "Help Morty!". This confirmed that the Apache web server was hosting an active web application.


<div align="center">

![Figure 5: Target Web Application Landing Page](reports/figure5_web_homepage.png)

*Figure 5: Pickle Rick web application landing page hosted on the target machine.*

</div>

The website was then examined to identify information that might not be immediately visible on the main page. This stage involved inspecting the HTML source code and checking publicly accessible web files.

## A. Inspecting HTML Page Source

The first activity involved inspecting the HTML source code of the landing page. This was performed by pressing `Ctrl + U` in the browser, which displayed the underlying HTML document used to generate the webpage.

During the inspection, a comment was discovered near the bottom of the HTML source code.

```html
<!--
Note to self, remember username!

Username: R1ckRul3s
-->
```

<div align="center">

![Figure 6: HTML Source Code Inspection](reports/figure6_page_source_username.png)

*Figure 6: HTML source code revealing the hidden username comment R1ckRul3s.*

</div>

The comment revealed the username `R1ckRul3s`, which was not displayed directly on the website. This finding was important because HTML comments are visible to anyone who knows how to inspect the page source.

From a security perspective, storing sensitive information such as usernames in publicly accessible source code is not a good practice. Although HTML comments are not normally displayed on the webpage, they can still be viewed through the browser's source inspection feature.

The discovered username was recorded for further investigation because it could be useful during the authentication stage.

## B. Directory and robots.txt Inspection

After discovering the username, the next step was to inspect the website's `robots.txt` file.

The `robots.txt` file is normally used by website administrators to provide instructions to search engine crawlers about which directories or pages should not be accessed or indexed. However, the file is publicly accessible and should not be used to store passwords or other confidential information.

The following URL was entered into the browser:

`http://10.48.186.192/robots.txt`

The file displayed the following string:

```text
Wubbalubbadubdub
```

<div align="center">

![Figure 7: Robots.txt Secret Password File](reports/figure7_robots_txt.png)

*Figure 7: Plain-text string Wubbalubbadubdub discovered inside the robots.txt file.*

</div>

The discovered string appeared to be a password and was recorded for further investigation. This finding demonstrated how sensitive information can be exposed when developers place confidential details inside publicly accessible website files.

The presence of this information represented an information disclosure weakness because an attacker could retrieve it without needing to authenticate first.

At this stage, two important pieces of information had been collected:

- **Username:** `R1ckRul3s`
- **Password:** `Wubbalubbadubdub`

These credentials were then used to investigate whether access to the website's login portal could be obtained.

---

# 4. Initial Access & Web Shell Execution

After collecting the username and password, the next stage involved attempting to authenticate to the web application.

The login page was accessed using the following URL:

`http://10.48.186.192/login.php`

The login interface provided fields for entering the username and password.

<div align="center">

![Figure 8: Web Portal Login Interface](reports/figure8_login_page.png)

*Figure 8: Login page of the Pickle Rick web application.*

</div>

The previously discovered credentials were entered into the login form. Authentication was successful, and the application redirected to `portal.php`.

This confirmed that the discovered username and password were valid for accessing the web portal.

After logging in, an interactive Command Panel was available. This panel allowed commands to be entered and executed directly on the underlying Linux server.

The ability to execute system commands through a web interface is a serious security concern. Normally, a web application should restrict users to specific functions instead of allowing unrestricted operating system commands. If an attacker gains access to such functionality, they may be able to interact with the server, inspect files, and perform actions using the permissions of the account running the web application.

In this challenge, the commands were executed using the `www-data` account, which is commonly used by Apache web servers to handle web application processes.

Therefore, successful authentication provided the initial access needed to continue investigating the target system and searching for the required ingredient flags.

---

# 5. Command Execution & Flag Retrieval

After obtaining access to the Command Panel, the next objective was to explore the target system and locate the ingredient files.

The commands were executed through the web application interface. During this stage, directory listing and file-reading commands were used to identify the locations of the required information.

## A. Ingredient 1: Web Root File (`Sup3rS3cretPickl3Ingred.txt`)

The first step was to examine the contents of the web server directory.

The following command was executed:

```bash
ls
```

The output displayed several files and directories located in `/var/www/html`, including:

- `Sup3rS3cretPickl3Ingred.txt`
- `assets`
- `clue.txt`
- `denied.php`
- `index.html`
- `login.php`
- `portal.php`
- `robots.txt`

<div align="center">
  
![Figure 9: Web Root Directory Listing](reports/figure13_ls_output.png)

*Figure 9: Command Panel output showing the files and directories available in `/var/www/html`, including the first ingredient file.*

</div>

The discovery of `Sup3rS3cretPickl3Ingred.txt` indicated that the first ingredient was stored directly inside the web server's root directory.

However, when attempting to read the file using the `cat` command, the application blocked the command due to its server-side command filtering mechanism.

To continue the investigation, another file-reading command, `less`, was used instead.

```bash
less Sup3rS3cretPickl3Ingred.txt
```

<div align="center">

![Figure 10: Ingredient 1 Execution Output](reports/figure9_ingredient1_output.png)

*Figure 10: Command Panel output displaying Ingredient 1.*

</div>

The command successfully displayed the contents of the file, revealing the first ingredient.

**Ingredient 1 Flag:** `mr. meeseek hair`

This finding demonstrated that the application had insufficient command restrictions. Although the `cat` command was blocked, other commands capable of reading files were still available.

This means that blocking individual commands is not an effective security measure when the application continues to allow alternative commands that perform the same function.


## B. Ingredient 2: User Home Directory (`/home/rick`)

<div align="justify">

After successfully retrieving the first ingredient, the next objective was to investigate other user directories on the Linux system to locate the second ingredient. The investigation started by checking the current working directory to understand the location from which the commands were being executed.

The following command was executed:

</div>

```bash
pwd
```

<div align="center">

![Figure 11: Current Working Directory Verification](reports/figure14_pwd.png)

*Figure 11: Command Panel output showing the current working directory as `/var/www/html`.*

</div>

<div align="justify">

The output confirmed that the current working directory was `/var/www/html`, which is the default web server directory. After confirming the current location, the next step was to examine the `/home` directory to identify the available user directories.

The following command was executed:

</div>

```bash
ls /home
```

<div align="justify">

The output displayed two user directories, namely `rick` and `ubuntu`, as shown below:

</div>

```text
rick
ubuntu
```

<div align="center">

![Figure 12: Home Directory Listing](reports/figure10_ls_home.png)

*Figure 12: Command Panel output showing the user directories `rick` and `ubuntu` inside `/home`.*

</div>

<div align="justify">

The presence of the `rick` directory was relevant because it provided another location to investigate for the required ingredient. Therefore, the contents of Rick's home directory were examined to identify any files that might contain useful information.

The following command was executed:

</div>

```bash
ls /home/rick
```

<div align="justify">

The output revealed a file named `second ingredients` inside the directory. This discovery identified a possible location of the second ingredient and provided the filename required for the next step.

</div>

<div align="center">

![Figure 13: Rick's Home Directory File Listing](reports/figure15_ls_rick.png)

*Figure 13: Command Panel output showing the file `second ingredients` inside `/home/rick`.*

</div>

<div align="justify">

After identifying the filename, the next step was to read its contents. Since the filename contained a space between the words, quotation marks were placed around the complete file path to ensure that the command interpreted it as a single filename.

The following command was executed:

</div>

```bash
less "/home/rick/second ingredients"
```

<div align="center">

![Figure 14: Ingredient 2 Execution Output](reports/figure11_ingredient2_output.png)

*Figure 14: Command Panel output displaying the contents of the second ingredient file.*

</div>

<div align="justify">

The command successfully displayed the contents of the file, revealing the second ingredient required to complete the challenge.

</div>

**Ingredient 2 Flag:** `1 jerry tear`

<div align="justify">

This stage demonstrated the importance of performing directory enumeration when investigating a Linux system. By checking the available user directories and examining their contents, it was possible to identify files that were not located in the main web server directory. The second ingredient was successfully retrieved, allowing the investigation to proceed to the final stage of locating the third ingredient inside the root directory.

</div>

---

# 6. System Privilege Escalation & Root Flag Extraction

<div align="justify">

After successfully retrieving the first two ingredients, the final objective was to locate the third ingredient, which was stored inside the root directory.

In Linux systems, the root account has the highest level of privileges and can access files and directories that are normally restricted to ordinary users. Since the Command Panel was operating under the `www-data` account, the next step was to investigate whether this account had permission to perform administrative operations.

The first step was to check the sudo permissions available to the current account. The `sudo -l` command was used to display the commands that the current user was allowed to execute with elevated privileges.

The following command was executed:

</div>

```bash
sudo -l
```

<div align="center">

![Figure 15: Sudo Permission Enumeration](reports/figure17_sudo_permissions.png)

*Figure 15: Command Panel output showing the sudo permissions assigned to the www-data account.*

</div>

<div align="justify">

The output indicated that the `www-data` account had permission to execute commands using sudo without requiring a password. The following entry was displayed:

</div>

```text
(ALL : ALL) ALL
```

<div align="justify">

This finding was important because it showed that the account had unrestricted sudo permissions. In other words, the `www-data` account could execute commands with elevated privileges, including commands that required root-level access.

From a security perspective, allowing a web server account to execute unrestricted sudo commands creates a serious security risk. If an attacker gains control of the web application, they may also be able to use the account's sudo permissions to access sensitive system resources.

After identifying these permissions, the next step was to investigate the contents of the root directory to locate the final ingredient.

</div>

## A. Accessing the Root Directory

<div align="justify">

Since the `www-data` account had sudo privileges, the `ls` command was executed with sudo to list the contents of the `/root` directory.

The following command was executed:

</div>

```bash
sudo ls /root
```

<div align="center">

![Figure 16: Root Directory Listing](reports/figure16_root_directory.png)

*Figure 16: Command Panel output showing the file `3rd.txt` inside the root directory using sudo privileges.*

</div>

<div align="justify">

The output displayed a file named `3rd.txt`. This discovery indicated that the final ingredient was stored inside the root directory, which is normally restricted to users without sufficient administrative permissions.

After identifying the filename, the next step was to read the file contents using the `less` command with sudo privileges.

The following command was executed:

</div>

```bash
sudo less /root/3rd.txt
```

<div align="center">

![Figure 17: Ingredient 3 Execution Output](reports/figure12_ingredient3_output.png)

*Figure 17: Command Panel output displaying the contents of the third ingredient file.*

</div>

<div align="justify">

The command successfully displayed the contents of the file, revealing the third and final ingredient required to complete the challenge.

</div>

**Ingredient 3 Flag:** `fleeb juice`

<div align="justify">

The successful execution of these commands demonstrated that the sudo permissions assigned to the `www-data` account allowed access to protected root-owned files.

This confirmed that the target system contained a serious privilege escalation weakness. Instead of requiring a separate vulnerability to obtain access to the protected files, the existing sudo configuration allowed the compromised web server account to perform privileged operations.

As a result, the third ingredient was successfully retrieved, completing the final objective of the Pickle Rick CTF challenge.

</div>

---

# 7. Results & Challenge Completion Summary

After completing the penetration testing activities, all three required ingredient flags were successfully retrieved from the target system.

The results are summarised in the following table.

| Task / Question | Captured Flag Value | Exploitation Methodology | Status |
|---|---|---|---|
| First Ingredient | `mr. meeseek hair` | HTML Source Inspection and Alternative File-Reading Command (`less`) | Completed |
| Second Ingredient | `1 jerry tear` | Credential Discovery and `/home/rick` Directory Enumeration | Completed |
| Third Ingredient | `fleeb juice` | Passwordless Sudo Privileges and Root Directory Access | Completed |

The assessment demonstrated how information exposed through website files can be used to obtain initial access to a web application. After authentication, the available Command Panel provided access to the underlying Linux system.

Further investigation revealed that the application used insufficient command restrictions and that the `www-data` account had unrestricted sudo permissions. These weaknesses allowed the retrieval of files from different system directories, including the root directory.

All three required ingredient flags were successfully recovered, and the challenge was completed on the TryHackMe platform.

---

# Conclusion

In conclusion, the Pickle Rick CTF challenge provided practical experience in performing penetration testing against a vulnerable Linux-based web application. The assessment followed several stages, beginning with network connectivity verification and service discovery before moving on to web application enumeration, credential gathering, initial access, command execution, and privilege escalation.

During the investigation, important security weaknesses were identified, including sensitive information exposed through HTML comments and the `robots.txt` file. These findings provided the credentials needed to access the web portal. The Command Panel then allowed interaction with the underlying Linux system, where alternative file-reading commands were used to retrieve the first two ingredients.

The final stage involved examining the sudo permissions of the `www-data` account. The discovery of unrestricted passwordless sudo privileges allowed access to the root directory and successful retrieval of the final ingredient.

Overall, the challenge improved my understanding of how attackers can use information disclosure, weak access controls, and incorrect privilege configurations to gain access to a system. It also highlighted the importance of protecting sensitive information, restricting command execution, and applying proper privilege management to reduce the risk of unauthorised access.

All three required ingredient flags were successfully retrieved, and the Pickle Rick CTF challenge was completed.

</div>

