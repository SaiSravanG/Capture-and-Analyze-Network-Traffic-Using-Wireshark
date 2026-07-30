# Capture-and-Analyze-Network-Traffic-Using-Wireshark
Installing Wire shark and Capturing an Active Interface by Pinging Spotify as a Live example and filtering the packets by protocol and Documenting the Findings.

Applications Used:
->WireShark
->Spotify

Steps:
->Download & Install WireShark from the website

<img width="1839" height="801" alt="image" src="https://github.com/user-attachments/assets/80f10991-323e-4cc1-bec9-34e2c4175765" />

->After Installing Wireshark use your active network interface (Active Network Interface is Basically the Network Adapter Currently in use Like Wi-Fi or Ethernet etc etc)

->Try to Browse a Website or Ping a server to generate traffic and data packets

->For This Task Spotify is being used as generating traffic

<img width="1869" height="937" alt="image" src="https://github.com/user-attachments/assets/4861d757-c714-4de6-bf0b-fe847c48bef7" />

->Wait for a minute and then stop capturing
<img width="356" height="188" alt="image" src="https://github.com/user-attachments/assets/b5ea531b-21ab-4842-aae1-7114e1c22428" />


->Filter the Capturered Packets
<img width="531" height="499" alt="image" src="https://github.com/user-attachments/assets/6e90fa15-51b5-4534-b5f1-2459d323d3ec" />

We are Filtering HTTP, DNS, TCP

HTTP:
<img width="1917" height="955" alt="image" src="https://github.com/user-attachments/assets/ebcdd675-b16f-4f38-9e56-a01c41724c87" />

DNS:
<img width="1913" height="982" alt="image" src="https://github.com/user-attachments/assets/85c914cd-dc9f-453c-bc5d-fa57f0eb758f" />

TCP:
<img width="1912" height="951" alt="image" src="https://github.com/user-attachments/assets/73f8c7c7-3132-4995-9129-130d3a40228c" />

From Obervation:

HTTP:
Method Used: GET
HTTP Version: HTTP/1.1
Request: /dd.xml
Responses: 200->OK
404 -> NOT FOUND

TCP:
Source Port: 16229
Destination Port: 60000
Sequence Number: 1
Acknowledgment Number: 1

DNS:
Protocol: DNS Response
Transport Protocol: UDP
Source Port: 53
Destination Port: 63220
IP Version: IPv6

Exporting Pcap: https://www.mediafire.com/file/bzarmvomzu6nxos/network_capture.pcap/file
