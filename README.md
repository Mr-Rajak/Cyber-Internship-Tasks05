==========================================================================================================================================================
                                         Task 5 - Capture and Analyze Network Traffic (Wireshark)
==========================================================================================================================================================

Analyst: Aman Rajak
Date: 2025-09-29
Objective: Capture live network traffic using Wireshark, identify different protocols, and analyze their function.

--------------------------------------------------------------------------------------------------------------------------------
STEPS PERFORMED
--------------------------------------------------------------------------------------------------------------------------------

1. Opened Wireshark application.
   - Selected the active network interface (Wi-Fi in this case).
   - Started live packet capture using the blue shark fin icon.

2. Generated sample network traffic.
   - Visited multiple websites in a browser.
   - Used command prompt command: ping google.com

3. Stopped capture after approximately 60 seconds using the red stop icon.

4. Applied protocol filters to view specific data types.
   - Used filters:
       http   -> web browsing traffic
       dns    -> domain name lookups
       tcp    -> general transport layer packets

5. Observed different captured protocols in the Protocol column.
   - Example protocols found: HTTP, DNS, TCP, ARP, and TLSv1.3

6. Saved the capture file.
   - File Name: task5_capture.pcap
   - Stored locally as part of task evidence.

7. Prepared a written summary of analysis in capture-summary.txt and detailed report.txt.

--------------------------------------------------------------------------------------------------------------------------------
TOOLS USED
--------------------------------------------------------------------------------------------------------------------------------
- Wireshark v4.x (Network Analyzer)
- Command Prompt (for ping testing)
- Web Browser (to generate HTTP traffic)

--------------------------------------------------------------------------------------------------------------------------------
DELIVERABLES
--------------------------------------------------------------------------------------------------------------------------------
- task5_capture.pcap (Wireshark raw capture)
- capture-summary.txt (protocol details)
- report.txt (detailed analysis)

--------------------------------------------------------------------------------------------------------------------------------
