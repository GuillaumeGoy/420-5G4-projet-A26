+++
title = "NAS partie 2: Installation"
weight = 40
+++

## Cour Partie 2: Information sur le set-up et les application importantes.

<info>
Les notes de cours ont été spéficiquement créer pour TrueNAS/HexOS. Il est très possible de créer un serveur/NAS sur les autres OS, mais les étapes vont être différentes.
</info>

1. Installation:
Vous avez votre serveur physique prêt, votre rasberry pie, votre laptop, votre tour ou même un rack. Premièrement, vous devez aller chercher le ISO du OS(Operating System/System opérateur). Comme dit dans la première partie, ceci peut être bien ouvert. Cette étape est très similaire peut importe votre OS.

Vous avez besoin d'un clé USB d'au moins 8-16GB et un installateur d'iso.

Un cable ethernet pour TruNAS/HEXOS.

Installé votre OS sur le SSD principal.

<Warning>L'installation du system operateur va #WIPE# votre disque au complet. Fait attention!</Warning>

Faite sûr de noter votre compte utilsateur/password de l'OS.

Si l'installation de TrueNAS/HEXOS à bien fonctionné. Si vous utilisez un display, ceci est ce qui vous aller voir :

<img>./imageNote/truenasTerminal.png</img>
![](../imageNote/truenasTerminal.png)

Si vous voyez ceci, bravo! Vous pouvez maintenant prendre le IP de cet installation et vous connecter par #Réseau LOCAL# sur un autre appareil. 


2: Creation du storage et de Pools.

L'installation est terminer, maintenant, il faut créer la structure de votre storage. 

A. Vocabulaire: 

Pools(Piscine): Les pools sont les rassablement de vos disques. Ceux-ci peuvent être un disque ou plusieurs qui interchange le capacité. Ces pools peuvent avoir des règles fixent, être utilisé pour des applicatiosn spécifique. Ceci permet d'avoir une solution plus rapide et simple quand on arrive à la sauvegarde, pas besoin de regarder chaque drive, le pool agi comme un seul grand drive.
Datasets: Une ?Ficher qui sert de point d'entrer pour le Pool, il peut avoir autant de dataset par pool que vous voulez.

Redondance/redundancy: Ceci est très nécéssaire si vous plusieurs données importante que vous voulez en aucun cas perdres. Votre serveur, comme tout autre appareil, à des pièces qui peut arrêter de fonctionné. Ceci peut apporter une perte de donné. 

La redondance est l'action d'avoir des "fallback" pour vos données. Voici quelque moyens:
1. Garder les données très importantes sur d'autre appareils.(Très bien mais si l'appreil est à la même location, vous pouvez peut-être perdre les deux.)
2. Avoir un "buddy" backup. Avoir un backup dans un autre endroit(serveur cloud, serveur de votre ami, etc.) peut aider avez le risque de a.
3. Avoir un RAID(expliquer en dessous) sur les disques de votre serveur. Ceci ne protêge pas autant que B, mais ceci est le MEILLEUR moyen de ne pas perdre de données au niveau des Failures(Translate this) de votre serveur. 


----

B. Creation du/des pool(s) et du RAID:

Maintenant, c'est la création du des Pools. 

TrueNAS: Pour TrueNAS, connecter vous au dashboard sur votre autre machine et séléctioné Dataset(**Check if true)

![](../imageNote/truenasDataset.png)

Clicquer sur Add et séléctionné les drives que vous voulez et choissizez la redondance voulu.

Sprite: Les drives sont connécter comme tel sans redondance.
Mirroir: Les drives ont chaq'une une copie du fichier donné.
(**Add the raid information of TrueNas here)

HexOS: 

Au début de serveur, HexOS va directement vous demander de choisir les disques voulu et reccomander un raid. Vous pouvez le faire manuel aussi.


C. Création du dataset. 
TrueNAS: Maintenant que le pool est créer, il faut(pas nécéssairement, mais c'est très utile.) créer un dataset. 

Aller sur Datasets, rajouter un dataset au Pool et lui donner un nom et les droits que vous voulez.

HexOs: À la creation du Pool, HexOS va vous demander si vous voulez créer le dataset en même temps avec les fichiers de base. Suivez les instructions à l'écrant.

Après avoir créer votre premier dataset, vous être libre de faire ce que vous voulez. Un étape restante avant d'envoyer les fichiers.

<info>
Vous êtes aucunement oubliger de créer un dataset pour avancer, mais plusieurs application vont DEMANDER d'en avoir un.

Vous pouvez avoir un dataset dans un autre dataset. Similaire à avoir un /<- fichier root ou un C: et après avoir plusieurs différent fichers.
</info>

3. Envoyer/Recevoir des fichiers (NAS)

On est maintenant enfin au moment du transfer des fichiers. Votre serveur est a deux doit de devenir un vrai NAS.

Il y a des millions de façons de transfer les fichiers, tous vont avoir leurs positifs et leurs negatifs. Je vous donne celui le plus simple et "universel" de TrueNAS.

Cette méthode marche sur les deux serveur. (*Rappel! HexOs est un wrappeur TrueNAS, il peut faire tout ce que TrueNAS peut faire.)

# La méthode SMB. 

A.
<!Warning>
HexOS après la creation du premier fichier va activer le SMB automatiquement** Vous pouvez sautez à la partie B. si vous voulez.

Si vous voulez suivre pour connaitre le TrueNAS, aller dans settings-> TrueNAS et connecter vous avec Truenas_admin et votre mot de passe. 
</!Warning>

Premièrement, assurer vous d'avoir un dataset dans votre pool. 

Deuxièment, aller dans l'onglet "Shares" de TrueNAS. Ceci va vous montrer quatres options.

1. SMB(windows)
(describe it here)

(*Rajout des trois autre options et description.)


Nous allons utiliser le SMB windows. Choisissez le dataset, le user/user groupes qui peut y acceder et accepter.

Et voilà, vous avez maintenant un moyen d'y acceder. 

<info>
Il est possible de créer plusieurs SMB de chaque types sur different dataset ou le même.
</info>

B. 
Maintenant que le SMB est actif, sur n'importe quel machine de votre network, vous pouvez y acceder.

(
Sur Windows


File Explorer (Quick Access)

• Open File Explorer (Win + E), click the address bar at the top, and type:text
\\<SERVER_IP>\<SHARE_NAME>
Use code with caution.
• Press Enter and sign in with your TrueNAS SMB username and password. (Tip: Type \ or . in the Domain field if Windows asks for one.)

File Explorer (Map as a Permanent Drive)

• Open This PC, click the three dots (...) in the top toolbar, and select Map network drive.
• Choose a drive letter, enter \\<SERVER_IP>\<SHARE_NAME> in the Folder box, check Reconnect at sign-in, and click Finish.

Terminal (Command Prompt / PowerShell)

• Connect temporarily:cmd
net use Z: \\<SERVER_IP>\<SHARE_NAME> /user:<USERNAME> <PASSWORD>
Use code with caution.
• Disconnect:cmd
net use Z: /delete
Use code with caution.

Sur Linux


File Explorer (No Root Required)

Most Linux desktop file managers (Nemo on Linux Mint, Nautilus, Dolphin, Thunar) support SMB natively via GVFS/KIO:
• Open your file manager and press Ctrl + L to focus the address bar (or click Connect to Server / Network in the sidebar).
• Type:text
smb://<SERVER_IP>/<SHARE_NAME>
Use code with caution.
• Press Enter and enter your TrueNAS credentials. Leave the Domain field as WORKGROUP (or blank).

Terminal: Interactive Client (FTP-Style)

If you just want to browse or grab a file from the terminal without mounting anything to your filesystem, install smbclient and run:
bash
smbclient //<SERVER_IP>/<SHARE_NAME> -U <USERNAME>
Use code with caution.
Once connected, use standard commands like ls, cd, get <filename>, and put <filename>.

Terminal: Temporary Mount

To attach the share to a local folder so any app or script can read/write to it:
1. Install CIFS utilities (if not already installed): sudo apt install cifs-utils
2. Create a local mount point: sudo mkdir -p /mnt/truenas
3. Mount the share:bash
sudo mount -t cifs //<SERVER_IP>/<SHARE_NAME> /mnt/truenas -o username=<USERNAME>,uid=$(id -u),gid=$(id -g)
Use code with caution.

Terminal: Permanent Auto-Mount (/etc/fstab)

To make the share mount automatically on boot without storing your password in plain text:
1. Create a hidden credentials file:bash
nano ~/.smbcredentials
Use code with caution.
Add these two lines and save:text
username=<USERNAME>
password=<PASSWORD>
Use code with caution.
2. Lock down the file permissions:bash
chmod 600 ~/.smbcredentials
Use code with caution.
3. Add the mount entry to /etc/fstab (sudo nano /etc/fstab):text
//<SERVER_IP>/<SHARE_NAME> /mnt/truenas cifs credentials=/home/<LOCAL_USER>/.smbcredentials,uid=1000,gid=1000,_netdev,nofail 0 0
Use code with caution.
(The _netdev and nofail flags ensure your machine won't hang on boot if the server or VPN is offline.)
4. Test it immediately: sudo mount -a)**Transform this for the notes in French + Add the direct file explorer(both linux and windows) way + Remove some shit so it feels like I wrote it.**

Liste de méthodes à essayer.
- Linux: commande rsync
- Une application file manager.
- HexOS seulement (Folder->Drag and Drop) ,ceci marche avec HTTP
- etc.
(**Maybe add some of it here)


4. Installation d'appliation, containeurs, VMs.




