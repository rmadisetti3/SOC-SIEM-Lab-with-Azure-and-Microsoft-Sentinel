# SOC-SIEM-Lab-with-Azure-and-Microsoft-Sentinel

### Lab Architecture and Overview
This lab demonstrates a cloud-based SOC workflow using Azure virtual machines as a honeypot combined with Microsoft Sentinel for centralized SIEM and log analysis. You will deploy an Azure VM, deliberately weaken its network and OS protections to generate security events, forward those events to a Log Analytics workspace, and ingest them into Sentinel. Using Kusto Query Language (KQL) and a geo-IP watchlist, the lab teaches log enrichment and geolocation of attacker IPs to create actionable threat intelligence. Finally, you will build a Sentinel workbook to visualize attacker activity on an interactive attack map and document findings for remediation and monitoring. 

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/1c53ea1e-1030-437d-8f1f-9dca5e004078" />

---

- **Steps**:
  - Setting up a Azure virtual machine (VM) as Honey Pot.
  - Logging into the VM and inspecting logs
  - Log Forwarding and KQL
  - Log Enrichment and Finding Location Data
  - Attack Map Creation

- **Tools Used**:
  - Azure VM Service
  - Microsoft Sentinel
  
---

### Lab Walkthrough

- Create a Resource Group by selecting Azure subscription, name, and region.

<img width="1216" height="947" alt="image" src="https://github.com/user-attachments/assets/aeb0c510-eb8e-4e45-a525-4d8dc8283d22" />

- Create a Virtual Network with the appropriate default subnet 10.0.0.0/16 or 10.1.0.0/16.

<img width="1579" height="788" alt="image" src="https://github.com/user-attachments/assets/14d4de55-53b5-4ff1-9f86-e306e6b9e373" />

- Create Virtual Machine and select your Subcription and the previously created Resource Group. For Image, select Windows 10 Pro, version 22H2 - x64 Gen2.

<img width="1529" height="895" alt="image" src="https://github.com/user-attachments/assets/38930107-2f7f-49a6-b1d2-9f6357c836cd" />

- Choose the Standard_DS1_v2 size in order to not incur unneeded costs. Set a username and password and check the box under the Licensing Tab to confirm that you have an eligible Windows 10/11 license with multi-tenant hosting rights.

<img width="1364" height="950" alt="image" src="https://github.com/user-attachments/assets/a6efb116-452f-4566-af76-27309e79f318" />

- Change the OS disk type to Standard HDD (locally redudant storage).

<img width="1499" height="950" alt="image" src="https://github.com/user-attachments/assets/b8be3007-0249-4136-84d2-fccac37b990a" />

- Choose the previously created Virtual Network and the corresponding Subnet. For NIC network security group, select Basic. Check Delete public IP and NIC when VM is deleted. 

<img width="1492" height="951" alt="image" src="https://github.com/user-attachments/assets/86607074-4c77-40f7-8a8a-dedca089433e" />

- Under the Diagnostics tab, Disable Boot Diagnostics. Then, click Review + create to finish deploying the VM.

<img width="1531" height="949" alt="image" src="https://github.com/user-attachments/assets/c01389dd-3f0b-4f5f-a190-f83017b54a41" />

- After the Virtual Machine is finished setting up, navigate to Resource Groups and locate and click on the Network Security Group.

<img width="1739" height="945" alt="image" src="https://github.com/user-attachments/assets/8bb46e04-b60a-4142-ad3b-64e204e30112" />

- Delete the default Priority 300 RDP Rule by pressing the trash icon and confirming.

<img width="958" height="26" alt="image" src="https://github.com/user-attachments/assets/556bf330-00cf-4ba2-bac4-01e4d72d8cae" />

- Head to Settings -> Inbound Security Rules and create this exact rule (Priority: 100, Name: DANGER_AllowAnyCustomAnyInbound, Port Ranges: *, Protocol, Source, Destination: Any, Action: Allow).

<img width="1918" height="916" alt="image" src="https://github.com/user-attachments/assets/44b1a71e-31f9-41f7-ad17-4f3a604e578f" />

- Next, we RDP (Remote Desktop Connection) into the Virtual Machine. Open RDP and input the Public IP address of the VM located in the Overview section if you click on the name of the VM. Connect using the credentials you inputted during the VM creation process.

<img width="302" height="183" alt="image" src="https://github.com/user-attachments/assets/00e8fc83-a3d2-4587-af76-5dde92e94b4d" />

Once logged in, type "wf.msc" in the search bar next to the Windows Logo to open the Windows Firewall controls and turn off the Firewall state in the Domain, Public, and Private Profiles, then hit Apply and OK.

<img width="899" height="662" alt="image" src="https://github.com/user-attachments/assets/93fb43dd-e5ec-4820-9d52-9f3c4ed504c6" />

- Log out of the VM. Go to Microsoft Remote Desktop and intentionally fail to log into the VM with the user name "employee" three times. These actions will be saved in Event Viewer under the event ID 4625 as Audit Failures. Log back into the VM with the correct credentials and observe the failed login attempts in Event Viewer.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/32bebb34-abe4-4ec5-a413-0381540aaf06" />

- Navigate to Log Analytics workspace in Azure and create one connected to your resource group.

<img width="1543" height="942" alt="image" src="https://github.com/user-attachments/assets/0df202f8-e50b-4ec2-b463-155892d990b4" />

- Navigate to the Microsoft Sentinel tab and add it to the Log Analytics workspace that was just created.

<img width="1910" height="956" alt="image" src="https://github.com/user-attachments/assets/f47030df-8d83-47a4-a87f-a1e615450a47" />

- Click on the Log Analytics workspace in Sentinel and under Content Management -> Content hub, search for "Windows Security" and install the Windows Security Events package.

<img width="1917" height="920" alt="image" src="https://github.com/user-attachments/assets/5d4789a9-7ed8-4f27-830b-218e4186cf64" />

- After the install, click Manage and select "Windows Security Events via AMA" and click "Open connector page".
  
<img width="1916" height="919" alt="image" src="https://github.com/user-attachments/assets/840dcb07-53f3-4cea-949f-3f184a85c5f7" />

- Select "Create data collection rule". Name the rule and select the correct subscription and resource group.

<img width="1918" height="951" alt="image" src="https://github.com/user-attachments/assets/5dc41740-f5ec-4716-8f59-a44ef450adc4" />

- Expand the subscription and the resource group to select the virtual machine then Review + create.

<img width="1911" height="920" alt="image" src="https://github.com/user-attachments/assets/4e1d8d6c-1413-4dfb-9127-1c234352d301" />

- Navigate back to Log Analytics workspaces. Select the corresponding workspace and go to "Logs". Change the Mode of the query to KQL mode and type "SecurityEvent" in the query then Run. If there are no events generated, that is completely normal. Now, all security events will be logged here. Please take a break for about 30 minutes - 1 hour to allow logs to generate for the honey pot.

<img width="1915" height="949" alt="image" src="https://github.com/user-attachments/assets/5d8c96e4-94fc-461f-8816-7f4e33082175" />

- Now that sufficient time has passed. Enter these lines of KQL into the query in order to display all attempted and failed logon attempts to the VM.
<br />```SecurityEvent``` <br />
```| where EventID == 4625``` <br />
```| project TimeGenerated, Account, Computer, EventID, Activity, IpAddress ``` <br />

<img width="1916" height="950" alt="image" src="https://github.com/user-attachments/assets/bfd31bb4-2e27-428e-ac0b-e19588d6502f" />

- Next, we will geolocate all of the IP addresses that attempted to log on to the VM. Please download this geoip file ([geoip-summarized.csv](https://drive.google.com/file/d/1PdrIzWmicOL41lOASefelNo49kqz8QWg/view?usp=sharing)). Then, navigate to Microsoft Sentinel -> Configuration -> Watchlist. Fill in the Name and Alias as "geoip".

<img width="1366" height="948" alt="image" src="https://github.com/user-attachments/assets/ecf37c38-4388-42c9-b7d3-2c8d018a0f9e" />

- Upload the downloaded .csv file and choose the SearchKey as "network". Click Review + create. Wait for the upload to finish.

<img width="1915" height="952" alt="image" src="https://github.com/user-attachments/assets/922e8afe-1ae5-4f77-a71e-99949c71ca97" />

- Proceed back to Log Analytics workspace and enter this KQL query to identify the attackers' locations.
<br />```let GeoIPDB_FULL = _GetWatchlist("geoip");``` <br />
```let WindowsEvents = SecurityEvent``` <br />
```| where EventID == 4625``` <br />
```| order by TimeGenerated desc``` <br />
```| evaluate ipv4_lookup(GeoIPDB_FULL, IpAddress, network);``` <br />
```WindowsEvents``` <br />
```| project TimeGenerated, Account, Computer, AttackerIp = IpAddress, cityname, countryname, latitude, longitude``` <br />

<img width="1917" height="952" alt="image" src="https://github.com/user-attachments/assets/616f0bce-bc7e-4bd5-a9d9-fdbf777c82bb" />

- Finally, we will generate an attack map using Microsoft Sentinel. Navigate back to Microsoft Sentinel and under Threat Management, select Workbooks. Add a workbook, then edit and remove the prepopulated queries.
  
<img width="1915" height="950" alt="image" src="https://github.com/user-attachments/assets/8f1d6964-81a7-4d4a-88da-95a99a6cc24c" />

- Next, please copy the contents of [map.json](https://drive.google.com/file/d/1HSY5VKASVtFuzwVQmmy5GAYn6YM-2-pv/view?usp=sharing). Select Add -> Add query and paste the contents of map.json in the Advanced Editor section of the query. Click Done Editing. 

<img width="1916" height="947" alt="image" src="https://github.com/user-attachments/assets/26a50f99-36cf-4e7d-989e-e7af214e4d48" />

- An attack map should be displayed on the screen. Select Save, name it Windows VM Attack Map, select the resource group, and click Save As. Congratulations, we have successfully pinpointed the location of all potential attackers due to our Honey Pot and Microsoft Sentinel (SIEM)!

<img width="1916" height="948" alt="image" src="https://github.com/user-attachments/assets/bbb167ab-d5c4-4208-86f9-91651cc9988d" />
