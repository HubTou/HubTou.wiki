## Genèse
Il y a quelques années, j'ai loué chez [Kimsufi](https://www.kimsufi.com/fr/) (l'annexe low cost d'[OVH](https://www.ovhcloud.com/fr/)) un second serveur pour faire mes backups.

Tout ce que je voulais, c'était une machine avec le plus de stockage pour le prix le plus bas.
Le meilleur compromis que j'ai trouvé à l'époque c'était une machine "KS-3 - Atom N2800 - 4GB DDR3 1066 MHz - 2To SATA" à 9,99 €/mois (depuis le prix minimum, mais aussi les configs, sont bien montés...).

L'inconvénient chez Kimsufi c'est qu'ils ne proposent pas de méthode directe  pour installer son OS favori (type ILO/[IDRAC](https://www.scaleway.com/en/docs/dedibox-kvm-over-ip/how-to/dell-idrac6/) comme chez [Scaleway Dedibox](https://www.scaleway.com/fr/dedibox/) ou [IPMI avec applet Java](https://support.us.ovhcloud.com/hc/en-us/articles/360007816120-How-to-use-the-IPMI-console-with-a-dedicated-server) comme chez OVH).
A l'époque, toutefois, ils proposaient une image d'installation sous [FreeBSD](https://www.freebsd.org/) 11, ainsi qu'un mode rescue sous cet OS, qui permettait de refaire une installation "pure" par dessus leur image, et c'est donc ce que j'avais utilisé.

## Badaboum !
Le temps a passé et cette installation FreeBSD, montée entre temps en version 14.3, avait atteint sa [date de fin de support](https://www.freebsd.org/releases/).

Lors de la mise à jour en version 15.x, le serveur n'a plus redémarré et le mode rescue BSD, toujours en FreeBSD 11, ne fonctionnait plus lui non plus.

J'ai pu récupérer mes fichiers les plus récents en montant mes systèmes de fichiers [UFS](https://man.freebsd.org/cgi/man.cgi?query=ffs&sektion=4) (non je n'utilise toujours pas ZFS) depuis Linux, mais cet OS ne propose qu'un mode en lecture seule : 
```sh
# modprobe ufs
# mkdir /ufs
# mount -t ufs -o ufstype=ufs2,ro /dev/sda3 /ufs # rw doesn't work
```

J'ai donc décidé de réinstaller complètement mon serveur.
La méthode initiale n'étant plus disponible, j'aurais pu utiliser la méthode classique à base de [Qemu et VNC](https://cryptohaz.medium.com/installing-a-custom-operating-system-on-a-server-using-qemu-b1cb76db51d4), comme sur mes machines Kimsufi suivantes, mais j'ai décidé de revenir à ma propre méthode [Virtual-to-Remote-Physical (V2RP)](https://frbsd.org/fr/dedibsd/index.html), mise au point à l'époque de mon système de [cloudware HeV](https://web.archive.org/web/20131228145350/http://www.projet-hev.org/fr/) en 2009.

## V2RP
Le principe est simple et confortable, bien qu'assez long (mais lisez moi jusqu'à la fin pour voir comment supprimer cet inconvénient !).
Il consiste : 
* à installer le FreeBSD le plus récent (15.1 à l'heure où j'écris ces lignes) dans une machine virtuelle sous [VirtualBox](https://www.virtualbox.org/) :
  * ![paramètres FreeBSD VirtualBox](https://frbsd.org/img/config_virtualbox_kimsufi.png) 
  * en utilisant exactement la même taille de disque dur (dans le temps je faisais ça avec une image disque minimaliste, genre 16 Go, que j'agrandissais ensuite, mais j'ai eu des difficultés avec ça cette année) : 
    * ![paramètres disque dur VirtualBox ](https://frbsd.org/img/config_virtualbox_kimsufi_dd.png)
    * Pour le trouver un petit coup de fdisk en mode rescue (ce qui m'intéresse c'est le nombre de secteurs pour avoir la taille précise du disque) : 
```sh
# fdisk -l /dev/sda
Disk /dev/sda: 1.82 TiB, 2000398934016 bytes, 3907029168 sectors
Disk model: HGST HUS726020AL
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: BBD0AC49-B170-11EA-AD39-00224D7C45A5

Device       Start        End    Sectors  Size Type
/dev/sda1       40       1063       1024  512K FreeBSD boot
/dev/sda2     1064    8389671    8388608    4G FreeBSD swap
/dev/sda3  8389672 3907029127 3898639456  1.8T FreeBSD UFS
```
  * en faisant toutes les configurations souhaitées en mode interactif (super cool !). Personnellement je me suis contenté de régler : 
    * /boot/loader.conf
    * /etc/rc.conf
    * /etc/resolv.conf
    * /etc/ttys
    * /etc/ssh/sshd_config
    * et de définir mes moyens d'authentification SSH
    * pour  le reste j'attends d'être sur le système cible pour finir la configuration...
  * puis avant l'ultime [shutdown](https://man.freebsd.org/cgi/man.cgi?query=shutdown&apropos=0&sektion=8&manpath=FreeBSD+15.1-RELEASE+and+Ports.quarterly&format=html) à configurer la carte et l'adressage réseau de la machine cible.
* à convertir l'image du disque dur virtuel en image brute ("raw") à l'aide d'une commande cachée de VirtualBox : 
  ```cmd
  cd 'C:\Program Files\Oracle\VirtualBox\'
  .\VBoxManage.exe internalcommands converttoraw D:\VM\kimsufi\kimsufi.vdi D:\kimsufi.raw
  ```
* à compresser cette image : 
  ```cmd
  'C:\Program Files\7-Zip\7z.exe a -txz D:\kimsufi.raw.xz D:\kimsufi.raw'
  ```
* à l'uploader sur un serveur Web ou un service de partage de fichiers (un petit coup de [FileZilla](https://filezilla-project.org/) pour ce qui me concerne);
* puis à démarrer la machine à réinstaller en mode rescue Linux (le seul qui fonctionne actuellement, et encore, nécessitant une intervention du support à chaque utilisation dans mon cas !)
* et à replaquer cette image sur le disque dur : 
```sh
Linux rescue12-customer-eu 6.12.57-mod-std #4361175 SMP PREEMPT_DYNAMIC Tue Jun                                                                                                                                                                                                                                               9 15:20:02 UTC 2026 x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

root@rescue12-customer-eu (MA_MACHINE) ~ # cd /tmp

root@rescue12-customer-eu (MA_MACHINE) /tmp # wget https://MON_SERVEUR_WEB/kimsufi.raw.xz
--2026-07-14 05:14:52--  https://MON_SERVEUR_WEB/kimsufi.raw.xz
Resolving MON_SERVEUR_WEB (MON_SERVEUR_WEB)... MON_IP
Connecting to MON_SERVEUR_WEB (MON_SERVEUR_WEB)|MON_IP|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 713457292 (680M) [application/x-xz]
Saving to: ‘kimsufi.raw.xz’

kimsufi.raw.xz                                                                100%[====================================================================================================================================================================================================>] 680.41M  5.02MB/s    in 2m 7s

2026-07-14 05:17:00 (5.37 MB/s) - ‘kimsufi.raw.xz’ saved [713457292/713457292]

root@rescue12-customer-eu (MA_MACHINE) /tmp # xzcat kimsufi.raw.xz | dd of=/dev/sda bs=1M
0+239373067 records in
0+239373067 records out
2000398843904 bytes (2.0 TB, 1.8 TiB) copied, 23858.2 s, 83.8 MB/s
```
* Bon, c'était vraiment très long !
* On peut ensuite rebasculer le boot sur disque dur et redémarrer la machine.

## Suite de la configuration
Après un temps certain et plusieurs reboots (pourquoi ?), je finis par avoir ma mire de connexion à mon embryon de système.

```sh
root@arche6:~ # dmesg # je ne copie ici que les extraits intéressants
---<<BOOT>>---
FreeBSD 15.1-RELEASE releng/15.1-n283562-96841ea08dcf GENERIC amd64
FreeBSD clang version 19.1.7 (https://github.com/llvm/llvm-project.git llvmorg-19.1.7-0-gcd708029e0b2)

CPU: Intel(R) Atom(TM) CPU N2800   @ 1.86GHz (1866.80-MHz K8-class CPU)
  Origin="GenuineIntel"  Id=0x30661  Family=0x6  Model=0x36  Stepping=1
  Features=0xbfebfbff<FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CLFLUSH,DTS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE>
  Features2=0x40e39d<SSE3,DTES64,MON,DS_CPL,EST,TM2,SSSE3,CX16,xTPR,PDCM,MOVBE>
  AMD Features=0x20100800<SYSCALL,NX,LM>
  AMD Features2=0x1<LAHF>
  TSC: P-state invariant, performance statistics

real memory  = 4294967296 (4096 MB)
avail memory = 4093890560 (3904 MB)

FreeBSD/SMP: Multiprocessor System Detected: 4 CPUs
FreeBSD/SMP: 1 package(s) x 2 core(s) x 2 hardware threads

em0: <Intel(R) Gigabit CT 82574L> port 0x2000-0x201f mem 0xd0400000-0xd041ffff,0xd0000000-0xd03fffff,0xd0420000-0xd0423fff irq 16 at device 0.0 on pci1
em0: EEPROM V2.1-2
em0: Using 1024 TX descriptors and 1024 RX descriptors
em0: Using 2 RX queues 2 TX queues
em0: Using MSI-X interrupts with 3 vectors
em0: Ethernet address: 00:22:4d:7c:45:a5
em0: netmap queues/slots: TX 2/1024, RX 2/1024

ada0 at ahcich0 bus 0 scbus0 target 0 lun 0
ada0: <HGST HUS726020ALA610 A5GNT920> ACS-2 ATA SATA 3.x device
ada0: Serial Number K5GPAVJA
ada0: 300.000MB/s transfers (SATA 2.x, UDMA6, PIO 8192bytes)
ada0: Command Queueing enabled
ada0: 1907729MB (3907029168 512 byte sectors)

GEOM: ada0: the secondary GPT header is not in the last LBA.
GEOM: diskid/DISK-K5GPAVJA: the secondary GPT header is not in the last LBA.
```

Apparemment, je n'ai pas entré EXACTEMENT la bonne taille de disque dur dans VirtualBox, ce qui provoque le dernier message d'erreur de GEOM indiquant que la copie secondaire de l'en-tête GPT ne se trouve pas dans le dernier secteur physique du disque dur.

Cela fait apparaître l'en-tête GPT comme corrompu, mais cela n'affecte en rien l'utilisation du système...

```sh
root@arche6:~ # gpart show
=>        40  3907028912  ada0  GPT  (1.8T) [CORRUPT]
          40        1024     1  freebsd-boot  (512K)
        1064    16777216     2  freebsd-swap  (8.0G)
    16778280  3890216960     3  freebsd-ufs  (1.8T)
  3906995240       33712        - free -  (16M)

root@arche6:~ # df -ki
Filesystem  1024-blocks    Used      Avail Capacity iused     ifree %iused  Mounted on
/dev/ada0p3  1884036592 1765088 1731548580     0%   18508 243490482    0%   /
devfs                 1       0          1     0%       0         0     -   /dev
```

Je peux maintenant poursuivre tranquillement la configuration de mon système...

## Epilogue

Je me suis finalement aperçu que ce problème de corruption de la copie secondaire de l'en-tête GPT, qui m'empêchait de démarrer avec une image disque minimaliste (16 Go suffisaient) et de l'agrandir ensuite, pouvait en fait se régler assez facilement, la commande suivante fonctionnant en mode multi-utilisateurs et avec les différents *file systems* montés : 

```sh
root@arche6:~ [1] gpart recover ada0
ada0 recovered

root@arche6:~ [2] gpart show
=>        40  3907029088  ada0  GPT  (1.8T)
          40        1024     1  freebsd-boot  (512K)
        1064    16777216     2  freebsd-swap  (8.0G)
    16778280  3890216960     3  freebsd-ufs  (1.8T)
  3906995240       33888        - free -  (17M)
```

Ceci permet de récupérer les secteurs manquants (1 Mo seulement dans cet exemple), mais surtout de pouvoir ensuite utiliser la commande [growfs](https://man.freebsd.org/cgi/man.cgi?query=growfs&manpath=FreeBSD+9.0-RELEASE) pour agrandir le *file system* racine.

Cela supprime la lenteur de cette méthode, son inconvénient principal, et en fait certainement la meilleure option pour installer un Unix doté de growfs ou de son équivalent !