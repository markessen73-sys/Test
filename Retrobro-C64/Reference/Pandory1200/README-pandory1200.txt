Pandory1200 - For THEA1200

- Tested on firmware 1.0.0 up to 1.0.5. Avoid updating further unless confirmed working!

Installation:

- Format a usb stick as mbr/exfat. Use the software Rufus to make it painless.
- Download and copy on https://retrogames.biz/support/thea1200/whdload/ to your usb stick.
- Copy the pandory files and folders to the USB stick. Don't use a subfolder. gamecontrollerdb.txt should be at the root/top of the USB stick.
- Turn on your machine, start something from Pandory.
- Use a good power adapter 5V/3A or 5V/4A.

Using Pandory:
- Put your roms in Pandory/.roms/
- Put any required bios files in Pandory/.roms/bios/


Drivers loaded:

Wi-Fi   
Realtek RTL8188EU/EUS/ETV, RTL8187/8187B, RTL8188CU/8192CU, RTL8811CU/8821CU,
Ralink RT73/RT2571W/RT2671, TI ACX/TNETW1450

Ethernet          
Realtek RTL8150/8152/8153, ASIX AX88172/88178/88772/88772A/88772B/88179/88178A;
Pegasus/Pegasus II, Kawasaki KL5USB101/KL5KUSB101; 
CATC, CDC Ethernet, iPhone tethering interfaces

Bluetooth
Realtek RTL8821CU interface 0bda:c820; generic USB HCI and matching CSR/Broadcom adapters

Experimental (drivers are loaded but only lightly tested - support will vary via app):
USB serial - CH340/CH341, CP210x, PL2303
Optical drives - USB/SCSI CD/DVD, SCSI generic commands, ISO9660 and UDF
MIDI - ALSA raw MIDI, sequencer, virtual ports and MIDI-to-sequencer bridge
