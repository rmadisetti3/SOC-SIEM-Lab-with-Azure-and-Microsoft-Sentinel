# SOC-SIEM-Lab-with-Azure-and-Microsoft-Sentinel

- Create a Resource Group in region in which Azure tools are located

- Create a Virtual Network with the appropriate default subnet 10.0.0.0/16 or 10.1.0.0/16

<img width="1579" height="788" alt="image" src="https://github.com/user-attachments/assets/14d4de55-53b5-4ff1-9f86-e306e6b9e373" />

- Create Virtual Machine and select your Subcription and the previously created Resource Group. For Image, select Windows 10 Pro, version 22H2 - x64 Gen2.

<img width="1529" height="895" alt="image" src="https://github.com/user-attachments/assets/38930107-2f7f-49a6-b1d2-9f6357c836cd" />

- Choose the Standard_DS1_v2 size in order to not incur unneeded costs. Set a username and password and check the box under the Licensing Tab to confirm that you have an eligible Windows 10/11 license with multi-tenant hosting rights.

<img width="1364" height="950" alt="image" src="https://github.com/user-attachments/assets/a6efb116-452f-4566-af76-27309e79f318" />

- Change the OS disk type to Standard HDD (locally redudant storage)

<img width="1499" height="950" alt="image" src="https://github.com/user-attachments/assets/b8be3007-0249-4136-84d2-fccac37b990a" />

- Choose the previously created Virtual Network and the corresponding Subnet. For NIC network security group, select Basic. Check Delete public IP and NIC when VM is deleted. 

<img width="1492" height="951" alt="image" src="https://github.com/user-attachments/assets/86607074-4c77-40f7-8a8a-dedca089433e" />

- Under the Diagnostics tab, Disable Boot Diagnostics. Then, click Review + create to finish deploying the VM.

<img width="1531" height="949" alt="image" src="https://github.com/user-attachments/assets/c01389dd-3f0b-4f5f-a190-f83017b54a41" />

- After the Virtual Machine is finished setting up, navigate to Resource Groups and locate and click on the Network Security Group.

<img width="1739" height="945" alt="image" src="https://github.com/user-attachments/assets/8bb46e04-b60a-4142-ad3b-64e204e30112" />

- Delete the default Priority 300 RDP Rule by pressing the trash icon and confirming.

<img width="958" height="26" alt="image" src="https://github.com/user-attachments/assets/556bf330-00cf-4ba2-bac4-01e4d72d8cae" />

- Head to Settings -> Inbound Security Rules and create this exact rule (Priority: 100, Name: DANGER_AllowAnyCustomAnyInbound, Port Ranges: *, Protocol, Source, Destination: Any, Action: Allow)

<img width="1918" height="916" alt="image" src="https://github.com/user-attachments/assets/44b1a71e-31f9-41f7-ad17-4f3a604e578f" />

- Next, we RDP (Remote Desktop Connection) into the Virtual Machine. Open RDP and input the Public IP address of the VM located in the Overview section if you click on the name of the VM. Connect using the credentials you inputted during the VM creation process.

<img width="302" height="183" alt="image" src="https://github.com/user-attachments/assets/00e8fc83-a3d2-4587-af76-5dde92e94b4d" />

Once logged in, type "wf.msc" in the search bar next to the Windows Logo to open the Windows Firewall controls and turn off the Firewall state in the Domain, Public, and Private Profiles, then hit Apply and OK.

<img width="899" height="662" alt="image" src="https://github.com/user-attachments/assets/93fb43dd-e5ec-4820-9d52-9f3c4ed504c6" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/32bebb34-abe4-4ec5-a413-0381540aaf06" />


<img width="1736" height="854" alt="image" src="https://github.com/user-attachments/assets/a7abeb7b-d59f-4b9d-86f9-53c16718412a" />

<img width="1778" height="310" alt="image" src="https://github.com/user-attachments/assets/d0ff9376-782f-4937-a95b-1900e922ad45" />

<img width="1915" height="913" alt="image" src="https://github.com/user-attachments/assets/ac7fd0e9-68a5-4729-91a8-2ece67b81d3e" />

<img width="1916" height="919" alt="image" src="https://github.com/user-attachments/assets/840dcb07-53f3-4cea-949f-3f184a85c5f7" />
