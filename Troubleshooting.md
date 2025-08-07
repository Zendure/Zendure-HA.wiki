When you have trouble connecting a device, I would propose the following:

1) Enable the debuglogging of the ZendureIntegration

2) Delete the entry of the Integration

<img width="836" height="498" alt="Image" src="https://github.com/user-attachments/assets/ada02590-546c-448c-b04a-cee76ceb5a3c" />

3) Reboot your device
4) Update to the latest Version
5) Add the Entry with the Token from your ZendureApp, make sure you select the mqtt logging
6) Select local mqtt, and enter all relevant fields
7) Select connection mode cloud, if all works well you can change it back later

<img width="400" height="70" alt="Image" src="https://github.com/user-attachments/assets/67bd1519-d894-42f3-8cb5-4c5c6ee11864" />

8) Select FuseGroup: FuseGroup max. 800w, also you can change it later if you want. Set all other devices to unused.

<img width="403" height="65" alt="Image" src="https://github.com/user-attachments/assets/e35cc61c-9470-4d36-a18e-a0c3cd8c5a1d" />

9) Make sure your hyper has the latest firmware (master: v2.1.30)

10) Check if your hyper has a Bluetooth Mac address, if not make sure this is available. The Integration scans each 90 seconds for the mac address.

<img width="249" height="254" alt="Image" src="https://github.com/user-attachments/assets/d78b90b6-2327-4a01-941c-5e0dc624b9c7" />

11) Check your connection status, it should say connected. If not you can change the 

<img width="394" height="57" alt="Image" src="https://github.com/user-attachments/assets/e277bd1c-2679-422b-8423-8d0b9975c2e1" />

12) Wait at least 10 minutes for the connection to become connected. Each 5 minutes the Hyper is updated via Bluetooth 

13) If the connection is still not ok, send me the logfile of the complete process until this point

14) Check if your p1 meter gives the correct reading (from the logfile this seemed ok)

15) Select the ZendureManager operation "Manual Power" and enter for instance 300w in the Zendure Manager Manual Power. After say 10 second, set manual power to 400w

16) If the hyper is not reacting, send me the logfile of the complete process until this point

17) Select the ZendureManager operation "Smart Matching" 

18) If the hyper is not reacting, send me the logfile of the complete process until this point

Hope that in this way we can identify the problem!
