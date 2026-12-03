# Windows 11 Troubleshooting Lab

## Project Overview

A practical Windows 11 lab demonstrating common IT service desk troubleshooting techniques, including performance, connectivity, startup applications, drivers and virtual printer support.

## Practical Tasks

### Diagnosing slow computers

Scenario: An employee has submitted an IT support ticket complaining that their Windows 11 computer is running slowly.

Used Windows Task Manager to monitor CPU, memory, disk and network usage. Identified Firefox as the largest memory consumer, using 1,459 MB of RAM, with overall memory usage at 86%, indicating a potential performance bottleneck..

![Windows 11 troubleshooting screenshot 1](screenshots/01-windows-11.png)

Investigated memory performance using Task Manager and identified that 76% of usable RAM was being consumed, leaving only 1.8 GB available.

![Windows 11 troubleshooting screenshot 2](screenshots/02-windows-11.png)

Reduced memory usage by terminating Firefox through Task Manager. RAM usage decreased from 76% to 60%, increasing available memory from 1.8 GB to 3.0 GB and reducing memory pressure.

![Windows 11 troubleshooting screenshot 3](screenshots/03-windows-11.png)

### Fixing Network Connectivity

Used the ipconfig /all command to examine network adapter settings, IP addresses, DHCP configuration, default gateway and DNS servers before troubleshooting network connectivity.

![Windows 11 troubleshooting screenshot 4](screenshots/04-windows-11.png)

Used the ping command to test connectivity between the computer and the default gateway. The test returned four successful replies with 0% packet loss, confirming successful local network connectivity.

![Windows 11 troubleshooting screenshot 5](screenshots/05-windows-11.png)

Used the ping 8.8.8.8 command to verify internet connectivity. The test returned four successful replies with 0% packet loss and an average response time of 32 ms, confirming successful connectivity to an external IP address.

![Windows 11 troubleshooting screenshot 6](screenshots/06-windows-11.png)

Used the nslookup google.com command to verify DNS resolution. The command successfully returned IPv4 and IPv6 addresses, confirming that DNS services were functioning correctly.

![Windows 11 troubleshooting screenshot 7](screenshots/07-windows-11.png)

Opened Command Prompt with administrator privileges and executed the ipconfig /flushdns command to successfully clear the DNS resolver cache, demonstrating a common network troubleshooting technique.

![Windows 11 troubleshooting screenshot 8](screenshots/08-windows-11.png)

Executed the ipconfig /release and ipconfig /renew commands to release and renew the DHCP-assigned IPv4 address, demonstrating a troubleshooting technique for IP configuration and connectivity issues.

![Windows 11 troubleshooting screenshot 9](screenshots/09-windows-11.png)

![Windows 11 troubleshooting screenshot 10](screenshots/10-windows-11.png)

![Windows 11 troubleshooting screenshot 11](screenshots/11-windows-11.png)

Performed a final connectivity test using the ping google.com command after clearing the DNS cache and renewing the IP address. The test confirmed successful DNS resolution and internet connectivity with 0% packet loss.

![Windows 11 troubleshooting screenshot 12](screenshots/12-windows-11.png)

### Managing startup applications

Objective: Identify and disable unnecessary startup applications to improve Windows boot performance and reduce resource usage.

Reviewed startup applications using Windows Task Manager to identify unnecessary programs that could affect system performance. No applications with a measured high startup impact were identified. Existing startup settings were retained. If unnecessary applications are identified in the future, they can be disabled to reduce startup time and resource consumption.

![Windows 11 troubleshooting screenshot 13](screenshots/13-windows-11.png)

### Installing and updating drivers

Objective: Use Device Manager to identify missing, outdated or faulty device drivers and practise updating them.

Inspected Windows Device Manager to identify potential hardware and driver issues. No visible warning indicators or unknown device categories were detected during the initial inspection.

![Windows 11 troubleshooting screenshot 14](screenshots/14-windows-11.png)

Examined the wireless network adapter's driver properties to identify the installed driver version, release date, provider and digital signature before checking for available updates.

![Windows 11 troubleshooting screenshot 15](screenshots/15-windows-11.png)

Performed an automatic driver update check through Device Manager. Windows reported that the best available driver was already installed for the Realtek wireless network adapter. The existing driver was retained to avoid unnecessary changes.

![Windows 11 troubleshooting screenshot 16](screenshots/16-windows-11.png)

Reviewed optional driver updates through Windows Update and identified a newer Realtek network driver version that was not found during the automatic Device Manager search.

![Windows 11 troubleshooting screenshot 17](screenshots/17-windows-11.png)

Verified the successful installation of the Realtek network driver through Windows Update history on 1 December 2026.

![Windows 11 troubleshooting screenshot 18](screenshots/18-windows-11.png)

Verified the updated network adapter driver through Device Manager, confirming that the driver version changed from 6101.19.136.0 to 6101.19.139.0.

![Windows 11 troubleshooting screenshot 19](screenshots/19-windows-11.png)

Performed a post-installation connectivity test using the ping google.com command. All four packets were successfully received with 0% packet loss, confirming that internet connectivity remained functional after the driver update.

![Windows 11 troubleshooting screenshot 20](screenshots/20-windows-11.png)

### Resolving printer problems

Inspected the installed virtual printer through Windows Settings and confirmed that Microsoft Print to PDF was available with an idle status.

![Windows 11 troubleshooting screenshot 21](screenshots/21-windows-11.png)

Performed an initial printer functionality test by generating a Windows Printer Test Page using Microsoft Print to PDF. The document was successfully created and opened.

![Windows 11 troubleshooting screenshot 22](screenshots/22-windows-11.png)

Located the Print Spooler service in Windows Services and confirmed that it was running with an automatic startup configuration.

![Windows 11 troubleshooting screenshot 23](screenshots/23-windows-11.png)

Temporarily stopped the Print Spooler service to simulate a printer connectivity and functionality problem.

![Windows 11 troubleshooting screenshot 24](screenshots/24-windows-11.png)

Attempted to print a document after stopping the Print Spooler service. The print dialog failed to display available printers and remained stuck loading the preview, demonstrating the simulated printing problem.

![Windows 11 troubleshooting screenshot 25](screenshots/25-windows-11.png)

Resolved the simulated printing problem by starting the Print Spooler service through Windows Services and verifying that its status returned to Running with an automatic startup configuration.

![Windows 11 troubleshooting screenshot 26](screenshots/26-windows-11.png)

Verified successful printer recovery by printing a test document using Microsoft Print to PDF after restoring the Print Spooler service.

![Windows 11 troubleshooting screenshot 27](screenshots/27-windows-11.png)

The printer troubleshooting was performed using a virtual printer rather than a physical printer
