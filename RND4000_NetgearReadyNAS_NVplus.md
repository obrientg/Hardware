# Netgear ReadyNAS NV+  notes & research 
2007 era 4 drive Bay with 2 TB drives max (possible fix on this?? ) 
Model	RND4000
Processor: Infrant/NETGEAR IT3107 network-storage processor
Memory: 256 MB 1x SODIMM 
Drive bays: Four hot-swappable 3.5-inch SATA bays
Network: One Gigabit Ethernet port
USB: Three USB 2.0 ports
RAID: X-RAID; RAID 0, 1, and 5
Dimensions: About 7.9 × 5.2 × 8.7 in
Weight: About 10 lb

Manual: https://www.downloads.netgear.com/files/GDC/RND2110/Duov1_NV%2Bv1_HW_en_06Dec11.pdf 

# Details/specifications
https://business.currys.co.uk/catalogue/computing/servers-networking/nas-drives/netgear-readynas-nv-rnd4250-nas-server-1-tb/P138489P
https://icecat.biz/en/p/netgear/rnd4250-100eus/nas+-+storage+servers-readynas+nv%2B+1tb-879624.html
https://icecat.biz/en-au/p/netgear/rnd4000-100nas/nas+-+storage+servers-readynas+nv%2B+-1236595.html


# Reviews: 
https://www.trustedreviews.com/reviews/netgear-readynas-nv
https://www.storagereview.com/review/netgear-readynas-nv-v2-review
https://www.cnet.com/reviews/netgear-readynas-nv-plus-review/
https://www.cnet.com/reviews/netgear-readynas-nv-plus-v2-review/ 
https://www.computerworld.com/article/1539840/hands-on-the-readynas-nv-provides-serious-storage-for-prosumers-2.html 
https://www.techspot.com/products/storage/netgear-readynas-nv-v2.81970/
https://uk.pcmag.com/network-attached-storage/7012/netgear-readynas-nv 
https://www.reddit.com/r/homelab/comments/ui66e1/thoughts_on_the_netgear_readynas_nv/


# Downloads
https://kb.netgear.com/20684/ReadyNAS-Downloads
https://kb.netgear.com/24545/ReadyNAS-Apps-Add-ons
https://kb.netgear.com/24546/Add-ons-for-RAIDiator-4-1-3-Sparc
https://kb.netgear.com/24557/RAIDiator-Third-Party-Add-ons

Latest RAIDiator is
https://kb.netgear.com/000038792/RAIDiator-Version-4-1-16-Sparc

Manual https://www.downloads.netgear.com/files/GDC/RND2110/RAIDiator4-1_SW_en_06Dec11.pdf


# OS issues/EoL Linux packages: 
Loss of access to ReadyNAS admin due to obsolete TLS 1.0
https://www.gaasen.com/gaasen-blog/nas-servers/51-readynas/50-loss-of-access-to-readynas-admin

https://www.reddit.com/r/techsupport/comments/2qagi0/how_to_change_os_on_readynas_nv_v1/
there are proprietary binary blobs for things like the raid-sata controller. These binaries are hard linked to old versions of libraries.
 root ssh, then apt-get. It's a very old debian, but important updates still get backported. 

To do this, need to install the root SSH access & other plugins: 
https://kb.netgear.com/24546/Add-ons-for-RAIDiator-4-1-3-Sparc

https://kb.netgear.com/app/answers/detail/a_id/24549

Then, apt-get 
https://wiki.nshephard.dev/doku.php?id=linux:readynas:apt-get

https://wiki.lyrion.org/index.php/SqueezeCenter_on_ReadyNAS

Upgrading Samba & linux: 
https://community.netgear.com/t5/ReadyNAS-Storage-Apps-Old-Legacy/Samba-4-1-17-for-ReadyNAS-Duo-v1-sparc/td-p/2000908


SAMBA & SSH updates: https://www.flumps.org/readynas/
Upgraded these, provided new SSH key – delete key, or change IP address so you get a new key 


# Before upgrading OS packages, need to upgrade the RAM to max 1 GB
Came with 256 MB 

RAM upgrade notes: 
https://mymanthemaker.blogspot.com/2019/12/netgear-optimizing-netgear-readynas-nv.html
Apparently, the NETGEAR ReadyNAS NV+ (v1) uses DDR PC2700 Memory

According to NETGEAR, the ReadyNAS NV+ (v1) shipped with 256Mb of RAM.  Hey, that's not a lot of RAM at the best of times, and Unix Operating Systems like to have as much RAM as possible.
OK - so what type of RAM for the NETGEAR ReadyNAS NV+ (v1) need and how much would a single 1Gb stick of it cost?  

Well, according to the specifications from NETGEAR themselves, the ReadyNAS NV+ (v1) uses PC2700 / DDR333 SODIMM memory. 
Kingston 1Gb PC2700 RAM 
333 MHz DDR non-ECC CL2.5 200 pin SODIMM

https://community.netgear.com/t5/Using-your-ReadyNAS-in-Business/Upgrading-RAM-on-ReadyNAS-NV/td-p/864814 
 running a Crucial module that reads [2.5-3-3-7] 

PICTURES & DIRECTIONS https://community.spiceworks.com/t/upgrading-the-ram-in-the-desktop-netgear-readynas-devices/1004939
My NV+ is PC2700 or PC3200, the device had a 256MB stick PC3200.
I had a old Dell Laptop with a 1GB stick that was PC2700. Stuck it in and it works great with no problems so far.
It was a free upgrade, after it runs for a while I might invest in a PC3200 1GB.

Boot menu: 
How do I access the boot menu on my ReadyNAS 2304, 3130 or 3138 storage system? https://kb.netgear.com/27204/How-do-I-access-the-boot-menu-on-my-ReadyNAS-2304-3130-or-3138-storage-system


On the ReadyNAS Duo v1 (SPARC), start the built-in memory test from the boot menu:
1.	Shut the NAS down.
2.	Press and hold the power button. Watch the two drive-activity LEDs; after about five seconds they should flash. Keep holding until they have flashed five times, then release.
3.	The memory test should begin. The power LED blinks during the test, and the drive LEDs cycle through patterns. Leave the unit undisturbed; the fan may run at full speed, and the test can take around 90 minutes.
4.	At completion, the center status LED plus both drive LEDs lit indicates a pass; both drive LEDs flashing indicates failure. Press the power button to restart.
This sequence is documented in a Duo v1 hands-on test report; Netgear’s broader boot-menu documentation also lists Memory Test for the ReadyNAS Duo family. Don’t select Factory Default—that option can erase data.

See: https://elephantandchicken.co.uk/stuffandnonsense/?p=487 


# Further research: 

ReadyNasNextGen – currently in development!!!11 but is for a ReadyNAS Duo v1 (Infrant SPARC processor). The Duo v2 is different hardware.
https://github.com/beudbeud/ReadyNasNextGen runs off of USB

https://github.com/Zalaano666/readynas-sparc 
readynas-sparc
Cross-compiled static binaries and build instructions for the Netgear ReadyNAS family based on the Infrant Technologies NEON IT3107 SoC (plain SPARC V8, ~256 MB RAM, Linux 2.6.17.14, glibc 2.3.2).


ReadyNASDuoSparc
https://github.com/mfe-/ReadyNASDuoSparc 


Dead project: https://listed.to/@estysdesu/17598/replacing-the-os-on-a-netgear-readynas-duo-v1


Unofficial ReadyNAS USB Boot Recovery Extended Instructions for Sparc based Systems
https://github.com/rdynsxtrs/rn4bin/wiki/Unofficial-ReadyNAS-USB-Boot-Recovery-Extended-Instructions-for-Sparc-based-Systems





The information in this article is for programmers, and is unnecessary for most NETGEAR home users. If you are looking for technical support, firmware downloads, or user manuals, please visit our support site.

Certain NETGEAR products include software code developed by third parties, including software code subject to the GNU General Public License ("GPL") or GNU Lesser General Public License ("LGPL"). Please see the GPL and LGPL Web sites to view the terms of each license.

To access the GPL Code and LGPL Code used in NETGEAR products, select a product from the list below. The GPL Code and LGPL Code used in NETGEAR products is distributed WITHOUT ANY WARRANTY and is subject to the copyrights of one or more authors. For details, see the GPL Code and LGPL Code for NETGEAR products and the terms of the GPL and LGPL.
https://www.downloads.netgear.com/files/GDC/2649_GPLv1.html 







