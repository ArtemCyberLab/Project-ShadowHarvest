Project Overview

I conducted an incident investigation on the user Keegan’s workstation to identify the source, mechanism, and impact of suspicious activity that resulted in altered file extensions.
Through detailed analysis of Splunk and Sysmon logs, I successfully reconstructed the entire attack chain, uncovered persistence mechanisms, identified C2 connections, and confirmed the execution of a PowerShell-based ransomware known as BlackSun.

Objective

Determine whether ransomware activity occurred, how the system was compromised, and which artifacts confirm the infection.

Key Findings

Suspicious binary detected:
C:\Windows\Temp\COUTSTANDING_GUTTER.exe

Downloaded from an external address (defanged):
hxxp[://]886e-181-215-214-32[.]ngrok[.]io

Executed via system PowerShell:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

Persistence created through a scheduled task with SYSTEM privileges:

schtasks.exe /Create /TN OUTSTANDING_GUTTER.exe /TR C:\Windows\Temp\COUTSTANDING_GUTTER.exe /SC ONEVENT /EC Application /MO *[System/EventID=777] /RU SYSTEM /f


Task executed under NT AUTHORITY\SYSTEM, initiating a connection to:
hxxp[://]9030-181-215-214-32[.]ngrok[.]io

PowerShell script script.ps1 downloaded and identified as BlackSun.ps1 (PowerShell ransomware).

Ransom note created:
C:\Users\keegan\Downloads\vasg6b0wmw029hd\BlackSun_README.txt

Desktop wallpaper changed to:
C:\Users\Public\Pictures\blacksun.jpg

Attack Chain Summary

Execution of Base64-encoded PowerShell commands.

Windows Defender disabled.

Payload downloaded via PowerShell from ngrok tunnel.

Scheduled task created and run with SYSTEM privileges.

Binary established remote connection to C2.

BlackSun.ps1 ransomware executed.

Ransom note dropped and wallpaper replaced.

Indicators of Compromise (IOC)

Files:

C:\Windows\Temp\COUTSTANDING_GUTTER.exe

C:\Windows\Temp\script.ps1

C:\Users\keegan\Downloads\vasg6b0wmw029hd\BlackSun_README.txt

C:\Users\Public\Pictures\blacksun.jpg

Domains (defanged):

hxxp[://]886e-181-215-214-32[.]ngrok[.]io

hxxp[://]9030-181-215-214-32[.]ngrok[.]io

Processes:

powershell.exe

schtasks.exe

OUTSTANDING_GUTTER.exe

Conclusion

The investigation confirmed the deployment attempt of BlackSun ransomware, distributed through PowerShell.
The attacker gained SYSTEM-level privileges using a scheduled task and leveraged ngrok tunnels for payload delivery and C2 communication.
Artifacts of encryption activity and ransom operations were found on the host.

Recommendations

Immediately isolate the affected workstation (Keegan).

Remove the scheduled task and all related malicious files.

Monitor and block connections to the listed ngrok domains.

Reset all user credentials.

Restore the system from a clean backup.

Strengthen PowerShell monitoring and implement AppLocker restrictions.
