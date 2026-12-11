# Netgear AKA Infrant Technologies ReadyNAS 1000S

Infrant Technologies ReadyNAS 1000S
Model: RN1000s-DLS 
Or model: RN1000S 
P/N: RN10B3000
Manufacture date: July 2006
4x 500GB Hitachi Deskstar Sun labeled drives
Memory: 512MB (I suspect & bet it needs to be upgraded to over 1GB to update Linux)


this is older than the NV+ NAS that needs more RAM; consider swapping out the board

or BSD? https://wiki.netbsd.org/ports/sparc/ 
freenas https://www.truenas.com/community/threads/sparc-architecture-support.3731/

Gentoo https://www.gentoo.org/downloads/sparc/ has a recent minimal install CD 
Debian https://wiki.debian.org/Sparc64 
Sadly it seems all OS development for SPARC processors is currently dead 


M&A in 2008 by Netgear https://pitchbook.com/profiles/company/91150-75

Press release: https://infrant.com/company/news_content.php?id=85 

# specification sheet:
https://archive.org/details/generalmanual_000073841/page/n1/mode/2up

In German: https://www.readynas.de/readynas_1000s.html
English: https://www.readynas.de/readynas_1000s_e.html
 
# Details on Infrant
https://web.archive.org/web/20070509211833/http://www.infrant.com/products/products_details.php?name=ReadyNAS%201000S

https://web.archive.org/web/20080106140752/http://infrant.com/products/products_details.php?name=ReadyNAS%201100

# part numbers: 
https://community.netgear.com/discussions/readynas-general/spec-sheets-and-replacement-parts/618716

# Drive size/capacity
per https://community.netgear.com/discussions/readynas-use/readynas-1000s/899957 
The 1000S is compatible with 2TB drives (but not any larger capacity). SPARC units (your 1000S is one) will only go to 2TB per channel: https://community.netgear.com/discussions/readynas-use/readynas-1000s---firmware--3tb-hdd-support/845670 
https://community.netgear.com/discussions/readynas-use/expanding-a-readynas-1000s/826531
https://community.netgear.com/discussions/readynas-general/2tb-hd-for-readynas-1000s-not-on-hcl/870650


# TFTP boot recovery 
(http://www.readynas.com/kb/faq/boot/how_do_i_perform_a_tftp_boot_recovery)
You might need to power down the NAS, remove the CF card and try writing the firmware to it e.g. using rawrite or NTRawrite (depending on which version of Windows you are running). On Linux/Mac you could use DD.

If the CF card is bad, then trying a known working 128MB or higher capacity CF card would be the way to go.

# Replacement fans:
https://community.netgear.com/discussions/readynas-general/replacement-fan-fan-3-for-readynas-1000s/737871
The original chassis fans in the 1000S are made by a company called ADDA - their original part number is AD0412HB-B33. This part number is no longer valid / available because it contains lead. However the good news is that there is a direct "drop in" replacement by ADDA and that part number is AD0412HB-B33-LF. This new part is a RoHS compliant version and is available from Mouser Electronics http://www.mouser.com/ as part number 664-AD0412HB-B33-LF and is described as 40mm 12VDC 3 BLADE fan. Currently these units are on backorder until May as they are a high demand item, but they are available for a small fee $12.08 USD each.

Why you might want to factory reset a Sparc ReadyNAS
A factory reset wipes all data, settings, everything. So obviously it’s quite time consuming as you need to backup all data on the ReadyNAS first, backup the system configuration should you wish to restore it, then do a factory reset, restore configuration backup and restore data from backup. https://web.archive.org/web/20160119050510/https://www.rnasguide.com/2011/06/22/why-you-might-want-to-factory-reset-a-sparc-readynas/ 


# Sales sites:
https://www.newegg.com/infrant-rn-1000s-1000/p/N82E16833329009
https://www.newegg.com/infrant-rn-1000s-1000/p/N82E16833329009R
https://www.interpromicro.com/product/9014-infrant-readynas1000-640-640gb-4x-160gb-hs-sata-raid-5-nas-1u-rm-gb-lan-2x-usb2-0
ReadyNAS 1000 Highlights 
32-bit RISC Network Storage Processor 
Quick wizard setup 
Compatible with Windows®, Mac, UNIX, and Linux systems 
Hardware RAID 0, 1, and 5 
Supports up to 4 Serial ATA (SATA) disks 
Gigabit Ethernet 
Wireless networking ready 
DHCP and static IP support 
Two USB 2.0 ports 
Built-in print server 
UPS monitoring 
Two-click online updates 
Supports five languages 
Front-loaded 1U (1.75" height) rackmount 
4 Hotplug hard disk trays

# On main board: 
Copyright 2005 Paseo 1.4 card in 1U
Jtag near the RAM slot

Noted COM port(s)
IDE (but not populated with pins)
USB (but not populated with pins)
7 populated SATA ports, 4 in use. One not populated with SATA connector

Power supply: 250 Watt
Seventeen
ST-250UAG-05E

