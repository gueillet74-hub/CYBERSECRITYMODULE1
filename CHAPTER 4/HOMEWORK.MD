[07/12/2026 11:18:51 AM] GW: STEP 1 — Run the Book’s Exercise 4.1

Binary, Hexadecimal and Decimal Conversion

The task

•⁠  ⁠Open Command Prompt (CMD) on Windows.
•⁠  ⁠Type the command:

ipconfig /all

•⁠  ⁠Find your IPv4 address.
•⁠  ⁠Convert each octet of your IPv4 address into Binary and Hexadecimal.

Example

IPv4 Address: 192.168.1.10

Decimal	Binary	Hexadecimal
192	11000000	C0
168	10101000	A8
1	00000001	01
10	00001010	0A

Answer:

•⁠  ⁠Decimal: 192.168.1.10
•⁠  ⁠Binary: 11000000.10101000.00000001.00001010
•⁠  ⁠Hexadecimal: C0.A8.01.0A

STEP 2 — Draw the MAC Address Diagram from Memory

MAC Address Structure

The task

Draw a 48-bit MAC address split into its OUI and device-specific halves. Label where the I/G and L/G bits are located and explain what each means.

MAC Address Diagram

              MAC ADDRESS (48 BITS)
┌────────────────────────┬────────────────────────┐
│      OUI (24 bits)     │ Device (24 bits)      │
├────────────────────────┼────────────────────────┤
│     00:1A:2B           │     3C:4D:5E           │
└────────────────────────┴────────────────────────┘

I/G Bit and L/G Bit

Both bits are located in the first byte of the MAC address.

Bit	Meaning	Value 0	Value 1
I/G	Individual / Group	Individual (Unicast)	Group (Multicast)
‎Voir plus
[07/12/2026 11:27:29 AM] GW: STEP 3 — Run the Book’s Exercise 4.2

Ethernet Standards

The task

Look at your computer, switch, router, and Internet connection.

For each physical link, write down:

•⁠  ⁠What it connects
•⁠  ⁠Ethernet standard
•⁠  ⁠Maximum speed
•⁠  ⁠Maximum distance
•⁠  ⁠Media type

Example answer in English

You can use this as a sample answer for your exercise.

Physical link	Ethernet standard	Max speed	Max distance	Media type
Computer to Switch	1000BASE-T	1 Gbps	100 m	UTP Cat 5e copper
Switch to Router	1000BASE-T	1 Gbps	100 m	UTP Cat 5e copper
Router to Modem	1000BASE-T	1 Gbps	100 m	Twisted-pair copper
Router to Internet	Depends on ISP	Depends on ISP	Depends on ISP	Fiber or copper

Note: This is a sample. Your actual equipment may use different standards and speeds.

STEP 4 — Decode Three Standard Names Cold

Ethernet Naming

The task

Explain the meaning of:

•⁠  ⁠10GBASE-LR
•⁠  ⁠1000BASE-SX
•⁠  ⁠100BASE-TX

State the speed, medium, and maximum distance for each.

Answers in English

Ethernet standard	Speed	Medium	Maximum distance
10GBASE-LR	10 Gbps	Single-mode fiber	10 km
1000BASE-SX	1 Gbps	Multimode fiber	Up to 550 m
100BASE-TX	100 Mbps	Twisted-pair copper	100 m

Meaning of each name

1.⁠ ⁠10GBASE-LR

‎Voir plus
[07/12/2026 11:31:14 AM] GW: STEP 5 — Check Your Link’s Speed and Duplex

Networking Exercise

1.⁠ ⁠The task

On Windows, run a PowerShell command to check your network adapter’s:

•⁠  ⁠Speed
•⁠  ⁠Duplex
•⁠  ⁠Ethernet standard (IEEE 802.3)

2.⁠ ⁠Explanation in simple English

Speed is how fast data travels through the network.

Examples:

•⁠  ⁠10 Mbps
•⁠  ⁠100 Mbps
•⁠  ⁠1 Gbps

Duplex describes how devices send and receive data.

•⁠  ⁠Full duplex: A device can send and receive data at the same time.
•⁠  ⁠Half duplex: A device can send or receive data, but not both at the same time.

Auto-negotiation: The two connected devices automatically agree on the best supported speed and duplex mode.

3.⁠ ⁠PowerShell command

Open PowerShell and type:

Get-NetAdapter | Select-Object Name, Status, LinkSpeed

This displays your network adapter’s connection speed
