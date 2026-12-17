+++
title = "NAS partie 3: Apps,VMs,Containers"
weight = 40
+++

# Apps, VMs,Containers.

Vous avez terminer l'installation, vous avez créer vos folders et envoyer vos fichiers. Vous avez bien créer un NAS.

Mais ce qui sépare les NAS d'avant et les NAS d'aujourd'hui sont les applications et le création de VMs et de containeur rapide et efficace. 

1. Les Applications: 

pour commencer, dans TrueNAS ou dans HexOS, aller tout simplement dans l'onglet APP. 

TrueNAS: Cliquer sur add App et rechercher votre application voulu.

HexOS: Browser les applications que HexOS vous offre.(Attention/Rappel: Si il manque une application dans HexOS qui existe dans TrueNAS, vous pouvez aller l'installer directement dans TrueNAS(Example:Tailscale))

Certaines applications vont vous demander des options ou des dépendances(**add to this part)


# Suggestion d'application: 

Les applications que je vous suggère sont:

Le plus important: Si vous voulez un moyen simple de vous connecter à votre serveur a distance, cette application est parfait pour vous.

Tailscale: Tailscale est un service vpn qui fait la connection comme si elle était local et sans avoir besoin d'ouvrir les ports.

ports: Ligne de connection du routeur. Normalment fermé aux appareils hors du network. Il faut les ouvrirs manuellement mais ceci auvre un vunérabilité au system.

Tailscale est étremement sécuraite, alors l'accès va être très utile. 

Jellyfin: Une application open-source qui laisse votre serveur être utilisé comme Netflix ou tout autre service de média.(Vidéo, audio, images,etc.)


2. Les Containers et VMs.

<!Warning>
Pour faire des VMs dans TrueNAS ou HexOS il faut un minimum de puissance:
8GB de RAM
Environ 20GB+ d'espace HDD(Non recommendé) ou SSD.
Il faut aussi avoir les minimu nécessaire pour la VM et pour créeer des VMs.
<!Warning>

Si les applications ne sont pas suffisant pour vous, les VMs et les containeurs vont être votre meilleur amis. Les conteneur sont encore nouveau dans TrueNAS et pas encore accessible dans HexOS. 

Les VMs sont souvent utilsé pour avoir des services non offert dans TrueNAS. Les deux plus grandes utilisation des VMs en ce moment est Home Assistant OS(Un OS qui gère les objects "Smart Home") et les AIs.

(**Add some container stuff here)


