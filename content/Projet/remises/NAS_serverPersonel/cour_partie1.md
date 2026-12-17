+++
title = "NAS partie 1: Introduction"
weight = 40
+++

## Cour Partie 1: Introduction aux Serveurs NAS: 

1. Vocabulaire important pour le cour.

a. Serveur:
Le serveur est un ordinateur qu'on utilise pour le traitement de données et le traitement de ressource. Il ne sont pas pour être utilisé directement.

Les serveurs recoivennent une requête et répond avec le service demandé.

Le mot serveur est souvent relié au compagnie ou fin de production. Mais il est très possible d'utilisé un serveur en local.

b. NAS(Network Attached Storage):
Un NAS est un type de serveur lié, comme le nom dit, au stockage de données. Les NAS sont le backbone de tout serveur personel. Vous stocké des photos,videos,musique,document. 

La technologie de NAS à évolué énormément au fils des années, au point que le NAS est devenu la base du serveur local et souvent interchangable avec celui-ci.

c. TrueNas:
TrueNAS est un OS, open-source, basée sur Linux. Historiquement, trueNas était basé sur FreeNAS qui était un FreeBSD OS. 

Ce qui rend le TrueNAS moderne incroyable est comment il est facile à utilisé(Comparaison aux ancien NASs) et qu'il permet l'installation d'application, de container et de VM rapidement.


d. HexOs:

HexOs est une application de TrueNas qui simplifie énormément l'installation et la gestion d'un NAS TrueNas. Il permet de rapidement set-up les disques, les applications et VMs.
IMPORTANT: HexOS est très bien, mais toujours se rappeler que si manque quelque chose, vous pouvez le faire avec le TrueNAS qui run en dessus de HexOS.

2. Pourquoi le NAS:

Environ 50+% des utilsateurs moyen vont avoir au moins 2 abonment mensuel. Mais il est fort probable que vous en avez plus.

Musique, Video, Stockage sont tous des services qui ont commencé avec un prix raisonbale mais que le service baisse pendant que les prix augment. 

Ou même, vous avez acheter une license de film et vous l'avez perdu?

Le serveur NAS est un alternatif privée, avec un seul prix au début**(Électricité et drive failure reste un paiment.). Vous construisez le serveur, vous l'implimenté.

Normalment, en quelque années, le serveurs va se payer par lui même.


3. Ce que vous avez besoin pour créer un NAS: 
Un ordinateur, n'importe lequel. Vraiment.

Que vous avez un Raspberry Pie, un vieux laptop ou des pièces non utilisé, vous pouvez créer un NAS.

TrueNAS à des demande un plus hautes, surtout si on recherche des containeurs/app/VMs en même temp.

Et encore, HexOs à des demandes encore plus hautes.

Vous pouvez avoir un NAS sur une installation Windows, Linus(debian,fedora,Ubuntu,etc),TrueNas, software propriétaire.

Si vous acheter une boîte(Exp:Ugreen), il vont venir avec le prôpre NAS manager. 

Le plus chêr? Le RAM et le Storage. Surtout avec le "Rampocalypse" de ce moment. Il est vraiment chêr/compliquer à se trouver ces pièces nécéssaire à un serveur. Par contre, en se moment, il y a un espoir, la bulle Agentique et instable et les demandes sont à la baisse.

Il est important d'avoir un SSD pour le boot drive pour avoir plus de vitesse! Celui n'a pas besoin d'être énorme, 250GB est plus que parfait. En même temps, si vous êtes intéressé au VMs, vous devriez avoir un autre SSD pour ceux-ci. (Par contre, si vous avez un installation hors TrueNas ou similaire, un SSD central peut marcher.)

<Info>
Commencez avec votre demande minimal + une marge de maneuvre: 
Pas besoin de commencez votre serveur avec le meilleur des CPU, 128gb de RAM, 200gb de storage pool en mirroir. 
Si vous voulez seulement stocker des données, trouvé une bonne caisse et achété/Amilioré le serveur au besoin.
</Info>

Dans la prochaine partie, nous allons parler du serveur tel quel.
