# Rapport : pare-feu OPNsense dans VMware Fusion sur Mac M1

État au 2 janvier 2027. Ce rapport couvre l'installation et l'adressage du premier pare-feu, le raccordement d'un poste client, l'accès à l'interface web, le clonage vers un second pare-feu, la haute disponibilité, la détection d'intrusion sur le réseau SOC, le filtrage entre les zones et un test de panne complet.

## Sommaire

- [Récapitulatif de la première phase](#récapitulatif-de-la-première-phase)
- [Récapitulatif de la deuxième phase](#récapitulatif-de-la-deuxième-phase)
- [Récapitulatif de la troisième phase](#récapitulatif-de-la-troisième-phase)
- [Récapitulatif de la quatrième phase](#récapitulatif-de-la-quatrième-phase)
- [Récapitulatif de la cinquième phase](#récapitulatif-de-la-cinquième-phase)

1. [Objectif et choix techniques](#1-objectif-et-choix-techniques)
2. [Plan d'adressage](#2-plan-dadressage)
3. [Création du réseau SOC](#3-création-du-réseau-soc)
4. [Préparation de l'image OPNsense](#4-préparation-de-limage-opnsense)
5. [Création de la machine virtuelle FW1](#5-création-de-la-machine-virtuelle-fw1)
6. [Premier démarrage et incidents](#6-premier-démarrage-et-incidents)
7. [Adressage final de FW1](#7-adressage-final-de-fw1)
8. [Poste client du SOC](#8-poste-client-du-soc)
9. [Interface web d'administration](#9-interface-web-dadministration)
10. [Clonage et adressage de FW2](#10-clonage-et-adressage-de-fw2)
11. [Adresse virtuelle CARP](#11-adresse-virtuelle-carp)
12. [Synchronisation des deux pare-feu](#12-synchronisation-des-deux-pare-feu)
13. [Détection d'intrusion avec Suricata](#13-détection-dintrusion-avec-suricata)
14. [Cinq zones et filtrage](#14-cinq-zones-et-filtrage)
15. [Test final de panne](#15-test-final-de-panne)
16. [Contrôles](#16-contrôles)
17. [Limites et améliorations](#17-limites-et-améliorations)
18. [Suite du projet](#18-suite-du-projet)

## Récapitulatif de la première phase

Phase du 21 au 22 décembre 2026. À la fin, un pare-feu OPNsense fonctionne sur le Mac M1 et protège un premier réseau interne, avec un poste client qui accède à Internet à travers lui.

| Étape | Ce qui a été fait | Résultat | Détail |
|---|---|---|---|
| 1 | Choix d'OPNsense ARM64 à la place de pfSense | Compatible avec le Mac M1 | [Section 1](#1-objectif-et-choix-techniques) |
| 2 | Création du réseau SOC, `vmnet2` | Réseau isolé, sans NAT ni DHCP de Fusion | [Section 3](#3-création-du-réseau-soc) |
| 3 | Vérification et conversion de l'image avec QEMU | Empreinte conforme, disque `vmdk` prêt | [Section 4](#4-préparation-de-limage-opnsense) |
| 4 | Création de la machine FW1 | 2 cœurs, 2 Go, deux cartes réseau | [Section 5](#5-création-de-la-machine-virtuelle-fw1) |
| 5 | Résolution de trois incidents | Mémoire, ordre des cartes, conflit d'adresses | [Section 6](#6-premier-démarrage-et-incidents) |
| 6 | Adressage de FW1 | WAN `192.168.100.128/24`, SOC `192.168.10.1/26` | [Section 7](#7-adressage-final-de-fw1) |
| 7 | Raccordement d'un poste client Ubuntu | `192.168.10.21` reçue par DHCP, Internet joignable | [Section 8](#8-poste-client-du-soc) |
| 8 | Ouverture de l'interface web | Tableau de bord de `FW1.internal` accessible | [Section 9](#9-interface-web-dadministration) |

**Ce que cette phase a montré :**

- vérifier l'architecture du processeur avant de choisir une image système ;
- contrôler l'empreinte d'une image téléchargée avant de l'utiliser ;
- ne jamais avoir des plages d'adresses qui se chevauchent des deux côtés d'un pare-feu ;
- tester dans l'ordre : le pare-feu vers Internet, le client vers le pare-feu, puis le client vers Internet.

## Récapitulatif de la deuxième phase

Phase du 22 décembre 2026. Un second pare-feu est en place et fonctionne en même temps que le premier.

| Étape | Ce qui a été fait | Résultat | Détail |
|---|---|---|---|
| 1 | Clonage complet de FW1 | Machine FW2 créée | [Section 10](#10-clonage-et-adressage-de-fw2) |
| 2 | Nouvelle identité pour FW2 | `FW2.internal`, `192.168.10.2/26` | [Section 10](#10-clonage-et-adressage-de-fw2) |
| 3 | Vérification du DHCP de FW2 | Aucune plage : FW1 reste seul à distribuer | [Section 10](#10-clonage-et-adressage-de-fw2) |
| 4 | Démarrage des deux pare-feu ensemble | Tous deux répondent, Internet reste joignable | [Section 10](#10-clonage-et-adressage-de-fw2) |
| 5 | Adresse virtuelle CARP `192.168.10.3` | FW1 maître, FW2 en secours | [Section 11](#11-adresse-virtuelle-carp) |
| 6 | Arrêt de FW1 pendant un ping vers Internet | FW2 devient maître, 3 paquets perdus sur 366 | [Section 11](#11-adresse-virtuelle-carp) |
| 7 | Redémarrage de FW1 | FW1 redevient maître, FW2 repasse en secours | [Section 11](#11-adresse-virtuelle-carp) |
| 8 | Adresse virtuelle distribuée par le DHCP | Le client l'utilise comme passerelle et DNS | [Section 11](#11-adresse-virtuelle-carp) |
| 9 | Nouveau test avec FW1 éteint | Les noms de domaine se résolvent toujours | [Section 11](#11-adresse-virtuelle-carp) |

## Récapitulatif de la troisième phase

Phase du 29 au 30 décembre 2026. Les deux pare-feu partagent maintenant l'état de leurs connexions, FW1 envoie sa configuration à FW2, et Suricata surveille le réseau SOC sur chacun d'eux.

| Étape | Ce qui a été fait | Résultat | Détail |
|---|---|---|---|
| 1 | Ajout de six cartes réseau à chaque pare-feu | Huit cartes, dans le même ordre sur les deux | [Section 3](#3-création-du-réseau-soc) |
| 2 | Correction des interfaces renumérotées | Affectation identique sur FW1 et FW2 | [Section 6](#6-premier-démarrage-et-incidents) |
| 3 | Lien SYNC réservé aux deux pare-feu | Ping réussi dans les deux sens | [Section 12](#12-synchronisation-des-deux-pare-feu) |
| 4 | Synchronisation des états avec pfsync | Une connexion passée par FW1 est visible sur FW2 | [Section 12](#12-synchronisation-des-deux-pare-feu) |
| 5 | Recopie de la configuration avec XMLRPC | Un alias créé sur FW1 apparaît sur FW2 | [Section 12](#12-synchronisation-des-deux-pare-feu) |
| 6 | Détection d'intrusion avec Suricata, sans blocage | Un motif de test déclenche des alertes sur FW1 et sur FW2 | [Section 13](#13-détection-dintrusion-avec-suricata) |

## Récapitulatif de la quatrième phase

Phase du 31 décembre 2026 au 1er janvier 2027. Les sept réseaux internes prévus sont en place, et un accès interdit est bloqué et journalisé.

| Étape | Ce qui a été fait | Résultat | Détail |
|---|---|---|---|
| 1 | Adressage des cinq zones restantes | Mêmes réseaux sur FW1 et FW2 | [Section 14](#14-cinq-zones-et-filtrage) |
| 2 | Une adresse virtuelle par zone | FW1 maître des six, FW2 en secours | [Section 14](#14-cinq-zones-et-filtrage) |
| 3 | Trois règles pour quatre zones | DNS et Internet autorisés, réseaux internes bloqués | [Section 14](#14-cinq-zones-et-filtrage) |
| 4 | Correction de deux erreurs | Règles limitées aux bonnes zones, alias chargé | [Section 14](#14-cinq-zones-et-filtrage) |
| 5 | Test depuis une machine de la DMZ | Internet joignable, accès au SOC bloqué et journalisé | [Section 14](#14-cinq-zones-et-filtrage) |

## Récapitulatif de la cinquième phase

Phase du 1er au 2 janvier 2027. FW1 est arrêté puis rallumé, avec toutes les zones en place, et l'interruption est mesurée dans les deux sens.

| Étape | Ce qui a été fait | Résultat | Détail |
|---|---|---|---|
| 1 | Arrêt de FW1 pendant un ping rapide | FW2 maître des six zones, 3,12 s sans réponse au maximum | [Section 15](#15-test-final-de-panne) |
| 2 | Accès à Internet avec FW1 arrêté | Réponses depuis le SOC et depuis la DMZ | [Section 15](#15-test-final-de-panne) |
| 3 | Accès interdit avec FW1 arrêté | Bloqué et journalisé par FW2 | [Section 15](#15-test-final-de-panne) |
| 4 | Détection avec FW1 arrêté | 6 alertes Suricata sur FW2 | [Section 15](#15-test-final-de-panne) |
| 5 | Retour de FW1 | FW1 maître des six zones, 4,78 s sans réponse au maximum | [Section 15](#15-test-final-de-panne) |

## 1. Objectif et choix techniques

Le projet consiste à segmenter un réseau d'entreprise en plusieurs zones et à contrôler le trafic entre elles avec un pare-feu. Deux pare-feu se relaient en cas de panne, et Suricata surveille le trafic du SOC.

Une solution courante pour ce type de lab est pfSense dans VMware Workstation, sur un PC. Ici, la machine hôte est un Mac M1 avec 16 Go de mémoire, donc un processeur ARM. Deux contraintes en découlent :

- pfSense CE est prévu pour les processeurs x86 ;
- VMware Fusion sur Apple Silicon ne lance que des systèmes ARM.

Le choix s'est porté sur **OPNsense**, issu de pfSense, qui reprend les mêmes notions : interfaces, règles, NAT, DHCP et CARP. L'image ARM64 utilisée est [construite par la communauté](https://github.com/maurice-w/opnsense-vm-images). Elle n'est pas officielle, ce qui convient à un lab mais pas à une production.

## 2. Plan d'adressage

| Réseau | Plage | FW1 | FW2 | Adresse virtuelle | État |
|---|---|---|---|---|---|
| WAN | 192.168.100.0/24 | DHCP (.128) | DHCP (.129) | aucune | **En place** |
| SOC | 192.168.10.0/26 | .1 | .2 | .3 | **En place** |
| LANDOCKER | 192.168.60.0/28 | .1 | .2 | .3 | **En place** |
| DMZ | 192.168.20.0/28 | .1 | .2 | .3 | **En place** |
| Active Directory | 192.168.30.0/26 | .1 | .2 | .3 | **En place** |
| USERS | 192.168.50.0/24 | .1 | .2 | .3 | **En place** |
| HONEYPOT | 192.168.40.0/28 | .1 | .2 | .3 | **En place** |
| SYNC | 172.16.1.0/24 | .2 | .3 | aucune | **En place** |

L'adresse virtuelle sert de passerelle aux postes clients. Elle passe d'un pare-feu à l'autre en cas de panne, sans rien changer sur les postes. Les six adresses virtuelles ont basculé lors du [test final](#15-test-final-de-panne).

## 3. Création du réseau SOC

Un réseau personnalisé de Fusion se comporte comme un switch virtuel. `vmnet2` porte le réseau SOC, avec trois options à désactiver :

| Option | Pourquoi la désactiver |
|---|---|
| NAT | La seule sortie vers Internet doit être le pare-feu |
| Connexion de l'hôte Mac | Le Mac ne doit pas se trouver dans la zone isolée |
| DHCP | C'est le pare-feu qui distribue les adresses |

![Réglages du réseau vmnet2 dans Fusion](captures/01-reseau-soc-vmnet2.png)

*Les trois options sont désactivées. La valeur grisée `192.168.71.0` est générée par Fusion et ne sert pas ici : c'est le pare-feu qui porte l'adressage du SOC.*

Les six autres réseaux du plan ont été créés ensuite, un par zone. SYNC est adressé à la section 12, les cinq autres à la section 14 :

![Liste des réseaux créés dans Fusion](captures/26-reseaux-fusion-crees.png)

*La capture montre la liste complète et les réglages de `vmnet10`, prévu pour la synchronisation des deux pare-feu. Les réglages des cinq autres restent à contrôler.*

Six cartes réseau ont ensuite été ajoutées à FW1, puis à FW2. Chaque pare-feu en compte désormais huit :

![Les huit cartes réseau de FW1](captures/27-fw1-huit-cartes-reseau.png)

*L'écran de FW2 est identique.*

Cette vue ne dit pas à quel réseau chaque carte est reliée. Or l'ordre doit être le même sur les deux pare-feu, sinon la synchronisation mélangerait les réseaux. Il est donc lu directement dans les fichiers de configuration des deux machines (`.vmx`) :

```bash
grep -E '^ethernet[0-9]+\.vnet' FW1.vmx | sort
```

![Réseau relié à chaque carte de FW1 et FW2](captures/28-vmnet-des-huit-cartes.png)

*Les deux listes sont identiques. Commandes simplifiées ci-dessus ; le fichier de FW1 porte le nom donné par Fusion à la création, « ARM FreeBSD 15 64 bits ».*

| Carte Fusion | Réseau | Zone |
|---|---|---|
| `ethernet0` | `vmnet3` | WAN |
| `ethernet1` | `vmnet2` | SOC |
| `ethernet2` | `vmnet4` | LANDOCKER |
| `ethernet3` | `vmnet5` | DMZ |
| `ethernet4` | `vmnet6` | Active Directory |
| `ethernet5` | `vmnet7` | USERS |
| `ethernet6` | `vmnet9` | HONEYPOT |
| `ethernet7` | `vmnet10` | SYNC |

## 4. Préparation de l'image OPNsense

L'image est fournie au format `qcow2`, que Fusion ne lit pas. Elle est donc vérifiée, agrandie, puis convertie en `vmdk` sur le Mac.

```bash
brew install qemu
cd ~/Downloads

# Vérifier l'intégrité du téléchargement
shasum -a 256 OPNsense-26.7-ufs-efi-vm-aarch64.qcow2.bz2

# Décompresser, agrandir à 20 Go, convertir pour VMware
bunzip2 -k OPNsense-26.7-ufs-efi-vm-aarch64.qcow2.bz2
qemu-img resize OPNsense-26.7-ufs-efi-vm-aarch64.qcow2 20G
qemu-img convert -p -f qcow2 -O vmdk \
  OPNsense-26.7-ufs-efi-vm-aarch64.qcow2 OPNsense-FW1.vmdk
```

Empreinte SHA-256 obtenue, à comparer à celle de la [page de publication de l'image](https://github.com/maurice-w/opnsense-vm-images/releases/tag/26.7) :

```
bb1868bf63ae29cd124538901a8c803fcd2ea35e1d092331a3b6845cf12f7e2b
```

![Vérification de l'empreinte et conversion de l'image](captures/02-image-verifiee-et-convertie.png)

*La première commande `shasum` échoue car le fichier n'était pas encore présent dans le dossier. La seconde donne l'empreinte ci-dessus.*

## 5. Création de la machine virtuelle FW1

La machine est créée autour du disque converti. OPNsense y est déjà installé, il n'y a donc pas d'image ISO à démarrer.

| Réglage | Valeur |
|---|---|
| Système invité | FreeBSD 15, ARM 64 bits |
| Disque | `OPNsense-FW1.vmdk`, copie séparée, 20 Go, NVMe |
| Processeurs et mémoire | 2 cœurs, 2048 Mo |
| Carte réseau 1 | WAN |
| Carte réseau 2 | SOC (`vmnet2`) |

La copie séparée garde le disque d'origine intact, ce qui permet de repartir de zéro sans nouveau téléchargement.

![Choix du disque virtuel existant](captures/03-vm-disque-existant.png)

![Les deux cartes réseau de FW1](captures/04-vm-deux-cartes-reseau.png)

## 6. Premier démarrage et incidents

### 6.1 Mémoire insuffisante

**Symptôme.** Au premier démarrage, le système tue un processus PHP et la génération des modèles de configuration échoue.

```
Generating configuration: templates...failed
pid 428 (php), jid 0, uid 0, was killed: failed to reclaim memory
```

![Processus tué faute de mémoire](captures/05-incident-memoire.png)

**Correction.** Arrêt de la machine et mémoire réglée à 2048 Mo. Au démarrage suivant, OPNsense 26.7 se lance jusqu'à l'écran de connexion.

### 6.2 Cartes WAN et LAN inversées

**Symptôme.** Le WAN n'a pas d'adresse. OPNsense a affecté le LAN à `em0` et le WAN à `em1`, à l'inverse du câblage voulu.

![LAN sur em0 et WAN sur em1](captures/06-incident-cartes-inversees.png)

**Correction.** Option `1) Assign interfaces` de la console : ni LAGG, ni VLAN, WAN sur `em0`, LAN sur `em1`. LAGG sert à regrouper plusieurs cartes et VLAN à partager une carte entre plusieurs réseaux. Aucun des deux n'est utile quand chaque réseau a sa propre carte.

### 6.3 Conflit d'adresses entre le WAN et le SOC

**Symptôme.** Le WAN reçoit `192.168.10.137/24`. Son réseau, `192.168.10.0/24`, englobe entièrement celui prévu pour le SOC, `192.168.10.0/26` (adresses .0 à .63).

![La plage du WAN englobe celle du SOC](captures/07-incident-conflit-adresses.png)

**Cause.** Le NAT par défaut de Fusion distribuait des adresses en `192.168.10.x`. Avec deux réseaux qui se chevauchent, les adresses .0 à .63 existent des deux côtés : le pare-feu suit la route la plus précise, celle du SOC, et ne peut plus joindre une machine du WAN qui porterait une de ces adresses.

**Correction.** Le plan d'adressage du SOC est conservé et c'est le WAN qui change. Un réseau dédié, `vmnet3`, est créé en `192.168.100.0/24` avec NAT et DHCP, puis relié à la première carte de FW1. Contrairement au SOC, ce réseau représente l'extérieur : c'est donc Fusion qui fournit l'adresse et la sortie vers Internet.

![Réglages du réseau vmnet3 dans Fusion](captures/08-reseau-wan-vmnet3.png)

Après redémarrage, le WAN obtient `192.168.100.128/24`.

![WAN dans une plage distincte](captures/09-wan-corrige.png)

### 6.4 Interfaces renumérotées après l'ajout de six cartes

*Incident du 29 décembre, corrigé et vérifié le 30.*

**Symptôme.** Après l'ajout des six cartes de la section 3, l'interface web de FW1 ne répond plus depuis le poste client.

**Cause.** FreeBSD numérote les cartes dans l'ordre où il les détecte, pas dans l'ordre de Fusion. L'ajout a donc décalé les noms : `em1`, qui portait le SOC, est devenu la carte reliée à LANDOCKER. OPNsense a gardé le LAN sur `em1`, donc sur le mauvais réseau.

![Les cartes vues par OPNsense](captures/29-incident-cartes-renumerotees.png)

**Diagnostic.** L'adresse MAC ne dépend pas de la numérotation. En comparant celles de Fusion (fichier `.vmx`) et celles d'OPNsense, on retrouve la vraie place de chaque carte :

| Réseau | MAC sur FW1 (fin) | MAC sur FW2 (fin) | Nom dans FreeBSD | Interface OPNsense |
|---|---|---|---|---|
| WAN | `68` | `1d` | `em0` | WAN |
| SOC | `72` | `27` | `em3` | LAN |
| LANDOCKER | `7c` | `31` | `em1` | OPT1 |
| DMZ | `86` | `3b` | `em4` | OPT2 |
| Active Directory | `90` | `45` | `em6` | OPT3 |
| USERS | `9a` | `4f` | `em7` | OPT4 |
| HONEYPOT | `a4` | `59` | `em2` | OPT5 |
| SYNC | `ae` | `63` | `em5` | OPT6 |

**Correction.** L'option `1) Assign interfaces` de la console réaffecte les huit interfaces selon ce tableau. OPT1 gardait encore l'ancienne adresse du LAN, `192.168.10.1/26` ; ce doublon a disparu à la vérification suivante.

![Interfaces de FW1 après correction](captures/30-fw1-interfaces-corrigees.png)

L'interface web s'ouvre de nouveau sur `192.168.10.1`.

**Même opération sur FW2.** Ses cartes ont leurs propres adresses MAC, différentes de celles de FW1, mais FreeBSD les a numérotées dans le même ordre. Les huit interfaces ont donc reçu la même affectation, avec le LAN en `192.168.10.2/26`. Cette symétrie est nécessaire pour la synchronisation.

## 7. Adressage final de FW1

L'option `2) Set interface IP address` donne au LAN son adresse fixe dans le SOC. Un pare-feu garde une adresse fixe côté interne, car les postes l'utilisent comme passerelle.

| Interface | Carte | Réseau Fusion | Adresse |
|---|---|---|---|
| WAN | `em0` | `vmnet3` | 192.168.100.128/24 (DHCP) |
| LAN (SOC) | `em1`, puis `em3` ([section 6.4](#64-interfaces-renumérotées-après-lajout-de-six-cartes)) | `vmnet2` | 192.168.10.1/26 (fixe) |

![Adresses finales de FW1](captures/10-fw1-adresses-finales.png)

L'interface web est annoncée sur `https://192.168.10.1`. Elle est ouverte depuis le poste client à la section 9.

L'option `7) Ping host` confirme que FW1 sort sur Internet par son WAN : les 3 paquets envoyés à `8.8.8.8` reviennent, sans perte, en 8,9 ms en moyenne.

![Ping de 8.8.8.8 depuis FW1](captures/11-fw1-ping-internet.png)

## 8. Poste client du SOC

Une machine Ubuntu avec bureau, nommée `FW-ROUTER-01`, sert de poste client. Malgré son nom, elle ne route rien : elle est simplement reliée à `vmnet2`. Le serveur DHCP de FW1 distribue les adresses de `192.168.10.20` à `192.168.10.50`, ce qui laisse les premières adresses aux pare-feu et aux serveurs.

```bash
ip -br a
ping -c 3 192.168.10.1   # la passerelle, FW1
ping -c 3 8.8.8.8        # Internet, à travers FW1
```

![Adresse et pings du poste client](captures/12-client-soc-dhcp-et-pings.png)

Le client reçoit `192.168.10.21/26`. Comme le DHCP de Fusion est désactivé sur ce réseau, l'adresse vient bien de FW1.

Les deux pings aboutissent sans perte. Les réponses de `8.8.8.8` arrivent avec un TTL de 127, contre 128 depuis FW1 (section 7). Chaque routeur traversé retire 1 au TTL : le trafic du client passe donc par un saut de plus, le pare-feu.

## 9. Interface web d'administration

L'interface web s'ouvre depuis le navigateur du poste client, à l'adresse `https://192.168.10.1`. Le Mac hôte n'est pas relié au SOC et n'y a donc pas accès : l'administration se fait depuis la zone interne.

Le navigateur affiche « Non sécurisé » car le certificat de FW1 est auto-signé. C'est attendu dans un lab. En production, il faudrait un certificat émis par une autorité reconnue.

![Nom et adresses de FW1 dans le tableau de bord](captures/13-interface-web-tableau-de-bord.png)

Le tableau de bord confirme la configuration faite en console :

- le pare-feu porte le nom `FW1.internal`, qui le distinguera du futur FW2 ;
- le WAN est en `192.168.100.128/24` et le LAN en `192.168.10.1/26`, tous deux actifs.

## 10. Clonage et adressage de FW2

FW2 est un clone complet de FW1, avec les mêmes ressources : 2 cœurs et 2 Go de mémoire. Le clonage évite de refaire l'installation, mais il copie aussi l'identité de FW1. Il faut donc changer l'adresse du clone avant de faire fonctionner les deux pare-feu ensemble, sinon ils se disputeraient `192.168.10.1`.

FW2 est donc démarré seul, FW1 éteint. L'option `2) Set interface IP address` de la console lui donne sa propre adresse dans le SOC, puis son nom est changé dans l'interface web :

| Élément | FW1 | FW2 |
|---|---|---|
| Nom | `FW1.internal` | `FW2.internal` |
| WAN (`em0`, DHCP) | 192.168.100.128/24 | 192.168.100.129/24 |
| LAN (`em1`, fixe) | 192.168.10.1/26 | 192.168.10.2/26 |

![Nom et adresses de FW2 dans le tableau de bord](captures/14-fw2-tableau-de-bord.png)

Avant de rallumer FW1, il faut aussi s'assurer que FW2 ne distribue pas d'adresses : deux serveurs DHCP non coordonnés sur le même réseau pourraient donner la même adresse à deux machines. Aucune plage DHCP n'est définie sur FW2, FW1 reste donc le seul à en distribuer dans le SOC.

![Aucune plage DHCP sur FW2](captures/15-fw2-sans-plage-dhcp.png)

FW1 est ensuite rallumé. Depuis le poste client, les deux pare-feu et Internet répondent, 3 paquets sur 3 à chaque fois :

![Pings vers FW1, FW2 et Internet](captures/16-deux-pare-feu-ensemble.png)

Les deux pare-feu cohabitent donc sans conflit d'adresse. Ils ne se remplacent pas encore : le client passe par une seule passerelle, et rien ne bascule si elle tombe.

*Reste à traiter : le certificat web de FW2 a la même empreinte que celui de FW1. Il est à régénérer pour que chaque pare-feu ait le sien.*

## 11. Adresse virtuelle CARP

*Le basculement fonctionne dans les deux sens, résolution de noms comprise après correction.*

CARP permet à deux pare-feu de partager une adresse IP. Un seul la porte à un instant donné, le maître. L'autre attend et la reprend s'il n'entend plus le maître. Les postes utilisent cette adresse comme passerelle et n'ont rien à changer en cas de panne.

![Schéma : l'adresse virtuelle passe de FW1 à FW2](captures/00-schema-basculement.png)

| Paramètre | FW1 | FW2 | Rôle |
|---|---|---|---|
| Adresse virtuelle | 192.168.10.3/26 | 192.168.10.3/26 | La future passerelle du SOC |
| VHID | 1 | 1 | Identifie le groupe, identique des deux côtés |
| Fréquence de base | 1 | 1 | Une annonce par seconde environ |
| Décalage (skew) | 0 | 100 | Le plus faible est prioritaire : FW1 doit être le maître |

Le mot de passe CARP doit aussi être le même sur les deux pare-feu.

Une fois les réglages appliqués, chaque pare-feu prend le rôle attendu. FW1 est maître :

![FW1 en MASTER](captures/17-carp-fw1-master.png)

FW2 est en secours :

![FW2 en BACKUP](captures/18-carp-fw2-backup.png)

Un seul maître signifie que FW2 reçoit bien les annonces de FW1. Sinon, les deux pare-feu se croiraient maîtres en même temps. Les annonces CARP passent donc entre deux machines virtuelles dans Fusion sur puce Apple, ce qui était le point le plus incertain du projet.

### Test de basculement

Le client utilise d'abord l'adresse virtuelle comme passerelle. Ce réglage est provisoire : il disparaît au redémarrage, et à ce stade le DHCP distribue encore `192.168.10.1`.

```bash
sudo ip route replace default via 192.168.10.3
```

![Le client joint l'adresse virtuelle et l'utilise comme passerelle](captures/19-client-passerelle-virtuelle.png)

Un ping continu vers `8.8.8.8` est ensuite lancé, puis FW1 est éteint pendant le ping :

![Statistiques du ping](captures/20-basculement-ping.png)

Sur 366 paquets envoyés en six minutes environ, 363 ont reçu une réponse, soit 3 perdus (0,8 %). Les captures ne montrent pas à quel moment ces paquets ont été perdus : ce premier test ne donne donc pas la durée de l'interruption. Elle est mesurée en [section 15](#15-test-final-de-panne).

FW1 toujours éteint, FW2 est passé de BACKUP à MASTER :

![FW2 devenu MASTER](captures/21-basculement-fw2-master.png)

Une fois FW1 rallumé, il est redevenu MASTER et FW2 est repassé en BACKUP. Les deux écrans sont identiques à ceux du début de cette section et ne sont donc pas répétés. Le retour a été vérifié par l'état des pare-feu, sans ping continu. L'interruption au retour est mesurée en [section 15](#15-test-final-de-panne).

### Problème trouvé et corrigé : la résolution de noms

Le ping vers `8.8.8.8` passe, mais avec FW1 éteint le client ne sait plus traduire un nom de domaine :

![Échec de la résolution de noms avec FW1 éteint](captures/22-dns-en-panne-fw1-eteint.png)

- **Cause :** le DHCP de FW1 donne au client un seul serveur DNS, `192.168.10.1`, c'est-à-dire FW1 lui-même. L'adresse virtuelle protège la passerelle, pas ce service.
- **Conséquence :** pour un utilisateur, la navigation web s'arrête, alors que le ping laisse croire que tout fonctionne.
- **Correction :** distribuer `192.168.10.3` comme passerelle et comme serveur DNS dans le DHCP de FW1.

![Options DHCP pointant vers l'adresse virtuelle](captures/23-options-dhcp-adresse-virtuelle.png)

Après renouvellement de son adresse, le client reçoit `192.168.10.3` comme passerelle et comme DNS. La route ajoutée à la main n'est plus nécessaire :

![Passerelle et DNS reçus par le client](captures/24-client-passerelle-et-dns-virtuels.png)

Le test est refait avec FW1 éteint. Le cache DNS du client est vidé juste avant, pour que la réponse vienne bien de FW2 et non d'une recherche précédente :

```bash
ping -c 2 192.168.10.1
resolvectl flush-caches
ping -c 3 google.com
```

![FW1 injoignable, google.com résolu et joignable](captures/25-dns-retabli-fw1-eteint.png)

FW1 ne répond plus, et `google.com` est résolu et joignable. Une limite demeure : le DHCP n'existe que sur FW1.

## 12. Synchronisation des deux pare-feu

### 12.1 Lien SYNC

pfsync et XMLRPC utilisent un réseau réservé aux deux pare-feu, `vmnet10`. Il n'a ni passerelle, ni DHCP, ni adresse virtuelle : aucun client ne s'en sert.

| Pare-feu | Interface | Adresse SYNC |
|---|---|---|
| FW1 | `em5` (OPT6) | 172.16.1.2/24 |
| FW2 | `em5` (OPT6) | 172.16.1.3/24 |

OPNsense bloque par défaut tout le trafic entrant sur une nouvelle interface. Une règle identique est donc créée sur les deux pare-feu. Sa source et sa destination sont limitées au réseau SYNC : elle n'ouvre rien vers les autres zones.

![Règle SYNC sur FW1](captures/31-regle-sync-fw1.png)

L'option `7) Ping host` de la console confirme que chaque pare-feu joint l'autre :

![Pings entre les deux pare-feu](captures/32-pings-sync.png)

### 12.2 pfsync : partager les connexions

Un pare-feu à états retient chaque connexion autorisée. Sans synchronisation, FW2 ne connaît pas les connexions ouvertes à travers FW1. pfsync lui en envoie une copie.

Chaque pare-feu utilise l'interface SYNC et désigne l'autre comme correspondant. Avec une adresse précise, les échanges sont envoyés directement à l'autre pare-feu, au lieu d'être diffusés en multicast.

![Réglages pfsync sur FW1 et FW2](captures/33-pfsync-parametres.png)

**Vérification.** Le client lance un ping vers `8.8.8.8`, qui passe par FW1. La table des états est ensuite consultée sur FW2 :

![États du ping du client, vus sur FW2](captures/34-pfsync-etats-fw2.png)

FW2 affiche les deux états du ping. Le second a pour source `192.168.100.128`, l'adresse WAN de FW1, alors que celle de FW2 est `192.168.100.129`. Il a donc été créé sur FW1, puis reçu par FW2.

**Ce que ce test ne prouve pas.** Aucune session n'a encore été maintenue pendant une panne. Pour les connexions vers Internet, une coupure est même probable : elles sortent avec l'adresse WAN propre à FW1, que FW2 ne reprend pas. Il faudrait une adresse virtuelle côté WAN. Le trafic entre zones internes, sans traduction d'adresse, n'a pas cette contrainte.

### 12.3 XMLRPC : recopier la configuration

pfsync partage les connexions, pas les réglages. XMLRPC recopie la configuration choisie de FW1 vers FW2, pour ne pas saisir chaque règle deux fois.

Le réglage se fait sur FW1 seulement. Si chaque pare-feu envoyait sa configuration à l'autre, une modification pourrait être écrasée.

![Réglages XMLRPC sur FW1](captures/35-xmlrpc-parametres.png)

Le DHCP n'est volontairement pas synchronisé : FW2 se mettrait à distribuer les mêmes adresses que FW1.

**Vérification.** Un alias de test, `TEST_SYNC`, est créé sur FW1 avec l'adresse du client. Il est absent de FW2 avant la synchronisation, puis il y apparaît :

![Alias créé sur FW1 et retrouvé sur FW2](captures/36-xmlrpc-alias.png)

Les adresses virtuelles font partie des éléments recopiés. Si FW2 avait reçu la priorité de FW1, les deux pare-feu auraient pu se disputer le rôle de maître. Ce n'est pas le cas : FW2 garde sa valeur 100 et reste en secours.

![FW2 toujours en secours après la synchronisation](captures/37-fw2-backup-apres-xmlrpc.png)

**Ce que ce test ne prouve pas.** Seul un alias a été vérifié à cette étape. La recopie des règles et des adresses virtuelles est observée à la section 14 ; celle du NAT reste à contrôler.

**Point de sécurité.** La synchronisation utilise le compte `root`, et l'option « Vérifier le pair » n'est pas cochée : FW1 ne contrôle pas le certificat de FW2. Le réseau SYNC isolé réduit ce risque, sans le supprimer.

## 13. Détection d'intrusion avec Suricata

Le filtrage décide quel trafic passe. Suricata examine le contenu de ce trafic et signale ce qui ressemble à une attaque connue. Il est intégré à OPNsense, dans `Services > Détection d'Intrusion`.

### 13.1 Réglages

Trois choix ont été faits :

- **Détection seule (IDS).** Suricata alerte mais ne bloque rien. Une règle trop large pourrait sinon couper du trafic légitime.
- **Une seule interface, le LAN.** C'est le réseau SOC, le seul qui accueille un client pour l'instant.
- **Une seule liste de signatures**, `emerging-attack_response`. Le pare-feu n'a que 2 Go de mémoire, et chaque liste en consomme.

![Réglages de Suricata sur FW1 et FW2](captures/38-suricata-parametres.png)

Sur FW1, au premier essai, la liste restait « non installé » : sa ligne était cochée, mais la liste n'était pas activée. Une fois activée puis téléchargée, elle affiche sa date de mise à jour.

![Service démarré et règles chargées sur FW1](captures/39-suricata-regles.png)

### 13.2 Test de détection

**Premier essai, sans résultat.** Le site de test `testmynids.org`, souvent cité pour cet usage, n'a rien déclenché : le domaine est à vendre et ne renvoie plus la réponse attendue.

**Second essai, sans dépendre d'Internet.** La règle 2100498 recherche le texte `uid=0(root)`, la réponse d'un système Linux quand une commande est exécutée en administrateur. Le client envoie donc un ping qui contient ce texte, écrit en hexadécimal :

```bash
ping -c 3 -p 7569643d3028726f6f7429 192.168.10.1
```

![Ping de test et alertes sur FW1](captures/40-suricata-alerte-fw1.png)

Suricata signale le motif dans les deux sens, car la réponse à un ping recopie le contenu de la demande. L'action `allowed` confirme que le trafic est signalé sans être bloqué. L'écran compte 12 alertes, alors que trois pings en expliquent six : l'origine des six autres n'a pas été vérifiée.

### 13.3 Vérification séparée sur FW2

FW2 a reçu les mêmes réglages que FW1, saisis à part : rien ne garantit que la synchronisation recopie l'état de Suricata. Il est donc aussi testé à part.

Le même ping, envoyé vers `192.168.10.2`, n'a d'abord donné aucune alerte. Les règles étaient pourtant téléchargées. La cause : la case « Activé » de Suricata n'avait pas été cochée sur FW2. Après correction, trois pings donnent six alertes :

![Alertes sur FW2](captures/41-suricata-alertes-fw2.png)

**À retenir.** Une liste d'alertes vide a deux explications : il ne se passe rien, ou la détection ne fonctionne pas. Seul un test volontaire permet de les distinguer.

**Ce que ces tests ne prouvent pas.** FW2 est testé ici alors que FW1 est allumé ; le même test pendant une panne est en [section 15](#15-test-final-de-panne). Le motif envoyé est inoffensif : il valide la chaîne de détection, pas la capacité à repérer une véritable attaque.

## 14. Cinq zones et filtrage

### 14.1 Adresses et passerelles virtuelles

Les cinq zones restantes sont adressées selon le [plan](#2-plan-dadressage) : `.1` sur FW1, `.2` sur FW2.

![Adresses des zones sur FW1 et FW2](captures/42-zones-adresses.png)

Chaque zone reçoit ensuite une adresse virtuelle en `.3`, avec son propre identifiant VHID. Ces adresses sont créées sur FW1 seulement, puis envoyées à FW2 par XMLRPC. FW2 les reçoit avec une priorité de 100 et reste donc en secours.

![Les six adresses virtuelles sur FW1 et FW2](captures/43-zones-adresses-virtuelles.png)

### 14.2 Politique de filtrage

Une zone compromise ne doit pas servir de passage vers les autres. LANDOCKER, DMZ, AD et USERS partagent donc trois règles, appliquées dans cet ordre :

| Ordre | Règle | Raison |
|---|---|---|
| 1 | Autoriser le DNS vers le pare-feu | Les machines doivent résoudre les noms |
| 2 | Bloquer et journaliser l'accès aux réseaux internes | Isoler les zones entre elles et du SOC |
| 3 | Autoriser le reste | Laisser sortir vers Internet |

L'ordre compte : la première règle qui correspond s'applique. Placée en premier, la règle 3 rendrait le blocage inutile. Les réseaux internes sont regroupés dans un alias, `RESEAUX_INTERNES`, qui contient aussi SYNC et le côté WAN.

![Règles de filtrage des zones sur FW1](captures/44-regles-zones.png)

Deux zones sont traitées à part. HONEYPOT n'a volontairement aucune règle : OPNsense bloque donc par défaut ce qui en vient. Le SOC garde sa règle d'origine, qui autorise tout, car il sert à administrer le lab.

### 14.3 Deux erreurs corrigées

**Des règles sans interface.** À la première saisie, les règles 2 et 3 n'avaient pas d'interface. OPNsense les appliquait alors partout (`*`) : la règle 3 autorisait tout, y compris ce qui arrivait par le WAN. Les quatre zones ont été sélectionnées, puis les règles appliquées de nouveau.

![Règles 2 et 3 appliquées à toutes les interfaces](captures/45-regles-erreur-interfaces.png)

**Une règle de blocage sans effet.** L'alias contenait ses huit réseaux dans la configuration, mais `Pare-feu > Diagnostics > Alias` montrait une liste vide. La règle 2 ne correspondait donc à aucun trafic, et la règle 3 aurait laissé passer les accès internes. Rien ne le signalait dans la page des règles.

L'alias a été enregistré de nouveau, puis appliqué depuis sa propre page :

![Alias vide, puis chargé](captures/46-alias-vide-puis-charge.png)

La cause probable est d'avoir appliqué les règles avant l'alias, un comportement [décrit par d'autres utilisateurs](https://forum.opnsense.org/index.php?topic=52570.0). Elle n'a pas été reproduite pour le confirmer.

Après la synchronisation, FW2 a les mêmes règles et le même alias, lui aussi chargé :

![Règles et alias sur FW2](captures/47-regles-fw2.png)

### 14.4 Preuve du blocage

Une machine Ubuntu, `DMZ-WEB-01`, est placée dans la DMZ en `192.168.20.5/28`. Deux obstacles l'ont d'abord retardée :

| Symptôme | Constat | Correction |
|---|---|---|
| La machine refuse de démarrer, disque impossible à ouvrir | Un fichier de verrou (`.lck`) datait de plus d'un mois, alors que la machine était éteinte | Verrou déplacé hors du dossier |
| Carte réseau inactive, sans adresse | `startConnected = "FALSE"` dans le fichier `.vmx` : le câble virtuel restait débranché | Valeur passée à `TRUE`, machine éteinte |

La machine joint ensuite Internet, mais pas le réseau interne :

![Pings depuis la DMZ](captures/48-test-dmz.png)

Une absence de réponse ne suffit pas à prouver un blocage : la cible pourrait être éteinte. Deux vérifications lèvent ce doute. Le poste du SOC, `192.168.10.21`, répond à FW1. Quatre minutes plus tard, les pings de la DMZ vers ce même poste sont arrêtés, et le journal nomme la règle responsable :

![Journal de FW1](captures/49-journal-blocage.png)

**Ce que ce test ne prouve pas.** Seule la DMZ a été testée, avec des pings. LANDOCKER, AD et USERS utilisent les mêmes règles, mais aucune machine n'y a encore été placée.

## 15. Test final de panne

*FW2 reprend les six zones avec le même filtrage et la même détection. Le retour de FW1 interrompt plus longtemps que son arrêt.*

Le [premier test de panne](#test-de-basculement) ne concernait que le SOC et ne donnait pas de durée. Celui-ci est fait avec les six zones, les règles et Suricata en place.

### 15.1 Méthode

Le client du SOC envoie cinq pings par seconde vers l'adresse virtuelle. L'option `-D` ajoute l'heure à chaque réponse. FW1 est ensuite arrêté proprement, depuis son interface web.

```bash
ping -D -i 0.2 192.168.10.3 | tee ~/bascule.txt
```

Une commande relève ensuite le plus long écart entre deux réponses :

```bash
LC_ALL=C awk -F'[][]' '/ttl=/{if(p && $2-p>m)m=$2-p; p=$2} END{print "Coupure max :", m, "s"}' ~/bascule.txt
```

La cible est l'adresse virtuelle, et non Internet : la mesure porte ainsi sur CARP seul.

### 15.2 Bascule et retour des six zones

FW1 arrêté, FW2 porte les six adresses virtuelles. FW1 rallumé, il les reprend toutes :

![Les six adresses virtuelles pendant la panne et après le retour](captures/50-panne-six-zones.png)

### 15.3 Durée de l'interruption

![Statistiques et plus long écart entre deux réponses](captures/51-duree-interruption.png)

| Mesure | Arrêt de FW1 | Retour de FW1 |
|---|---|---|
| Pings envoyés | 1548 | 1605 |
| Réponses reçues | 1534 | 1583 |
| Pings perdus | 14 (0,9 %) | 22 (1,4 %) |
| Plus long écart entre deux réponses | **3,12 s** | **4,78 s** |

À cinq pings par seconde, 14 et 22 pertes correspondent à peu près à ces deux durées. Les pertes semblent donc groupées en une seule interruption à chaque fois.

Le retour est plus long que la panne. La cause n'a pas été recherchée, et un seul essai a été fait dans chaque sens : ces valeurs donnent un ordre de grandeur, pas une moyenne.

### 15.4 Le service avec FW1 arrêté

Une fois FW2 maître, le SOC et la DMZ joignent toujours Internet, noms de domaine compris. La DMZ n'atteint toujours pas le poste du SOC :

![Pings depuis le SOC et la DMZ avec FW1 arrêté](captures/52-acces-fw1-arrete.png)

Le journal de FW2 confirme que c'est bien la règle recopiée depuis FW1 qui bloque :

![Journal de FW2](captures/53-journal-fw2.png)

Le motif de test de la [section 13](#13-détection-dintrusion-avec-suricata) est renvoyé, cette fois vers l'adresse virtuelle. Suricata le signale sur FW2 :

![Alertes Suricata sur FW2 pendant la panne](captures/54-suricata-fw2-panne.png)

**À retenir.** Un retour à la normale est aussi une interruption. Il se planifie comme une panne, à un moment choisi.

**Ce que ce test ne prouve pas :**

- les pings vers Internet ont été lancés après la bascule : la survie d'une connexion déjà ouverte n'est pas testée ;
- FW1 a été arrêté proprement : une coupure brutale peut se comporter autrement ;
- la durée est mesurée sur le SOC seulement, et le trafic vérifié depuis le SOC et la DMZ. LANDOCKER, AD, USERS et HONEYPOT ont basculé, mais n'ont pas encore de machine.

## 16. Contrôles

| Contrôle | Résultat attendu | Résultat observé |
|---|---|---|
| Intégrité de l'image | Empreinte identique à la référence | **Conforme** (section 4) |
| Isolement du réseau SOC | NAT, hôte et DHCP désactivés sur `vmnet2` | **Conforme** (section 3) |
| Liaison des huit cartes | Mêmes réseaux et même ordre sur FW1 et FW2 | **Conforme** (section 3) |
| Affectation des cartes | WAN sur `em0`, LAN sur `em1` | **Conforme** (section 7) |
| Adresse WAN de FW1 | Adresse reçue par DHCP, hors plage SOC | **Conforme** : 192.168.100.128/24 |
| Adresse SOC de FW1 | 192.168.10.1/26 | **Conforme** (section 7) |
| Accès Internet depuis FW1 | Réponse au ping | **Conforme** : 3 paquets sur 3 (section 7) |
| DHCP du SOC | Un client reçoit une adresse de FW1 | **Conforme** : 192.168.10.21/26 (section 8) |
| Accès Internet depuis le SOC | Réponse au ping, à travers FW1 | **Conforme** : 3 paquets sur 3 (section 8) |
| Interface web | Accessible depuis le SOC | **Conforme** (section 9) |
| Clonage de FW1 en FW2 | Nom et adresses propres, aucun doublon | **Conforme** (section 10), certificat à régénérer |
| DHCP unique dans le SOC | Aucune plage DHCP sur FW2 | **Conforme** (section 10) |
| FW1 et FW2 allumés ensemble | Les deux répondent au client | **Conforme** : 3 paquets sur 3 chacun (section 10) |
| Lien SYNC | Ping dans les deux sens | **Conforme** : 3 paquets sur 3 dans chaque sens (section 12) |
| pfsync | Connexion de test visible sur FW2 | **Conforme** : états du ping créés par FW1 et visibles sur FW2 (section 12) |
| XMLRPC | Élément de test répliqué sur FW2 | **Conforme** : alias créé sur FW1 et présent sur FW2, toujours en secours (section 12) |
| CARP au repos | FW1 maître, FW2 en secours | **Conforme** : FW1 MASTER, FW2 BACKUP (section 11) |
| Basculement | FW2 prend le relais, le trafic reprend | **Conforme** : FW2 MASTER, 363 réponses sur 366 (section 11) |
| Résolution de noms avec FW1 éteint | Les noms de domaine se résolvent toujours | Non conforme au premier test, **conforme** après correction (section 11) |
| Retour de FW1 | FW1 redevient maître, FW2 repasse en secours | **Conforme** (section 11) |
| Suricata sur FW1 | Service actif, règles chargées, alerte sur un motif de test | **Conforme** (section 13) |
| Suricata sur FW2 | Alerte sur le même motif | **Conforme** : 3 pings, 6 alertes (section 13) |
| Suricata après un basculement | Alerte sur FW2 quand FW1 est éteint | **Conforme** : 3 pings, 6 alertes (section 15) |
| Cinq autres réseaux | Adresses propres et adresse virtuelle sur chaque réseau | **Conforme** : six adresses virtuelles, FW1 MASTER et FW2 BACKUP (section 14) |
| Recopie des règles | Mêmes règles et même alias sur FW2 | **Conforme** : trois règles et huit réseaux chargés (section 14) |
| Règle de blocage | Trafic interdit bloqué et visible dans les journaux | **Conforme** depuis la DMZ, sur FW1 (section 14) et sur FW2 pendant la panne (section 15) ; autres zones non testées |
| Test final de panne | Toutes les zones basculent, durée d'interruption mesurée | **Conforme** : six zones sur FW2, 3,12 s à l'arrêt et 4,78 s au retour de FW1 (section 15) |

## 17. Limites et améliorations

| Limite | Conséquence | Amélioration prévue |
|---|---|---|
| Sortie vers Internet autorisée sans restriction | Une machine compromise peut contacter n'importe quel serveur | N'autoriser que les ports nécessaires à chaque zone |
| Le SOC accède à toutes les zones | Un poste du SOC compromis ouvre tout le lab | Limiter cet accès à un poste d'administration, puis au bastion |
| Blocage testé depuis la DMZ seulement, avec des pings | Le filtrage des autres zones n'est pas démontré | Refaire le test depuis chaque zone, et avec un service TCP |
| Isolement du SOC vérifié par les réglages seulement | L'absence d'accès depuis le Mac n'est pas démontrée | Tenter l'accès depuis le Mac et constater l'échec |
| Interruption mesurée une seule fois, sur un arrêt propre | Une panne brutale pourrait durer plus longtemps | Répéter la mesure, couper l'alimentation de FW1 ou débrancher une carte |
| Retour automatique de FW1 | Une seconde interruption, plus longue que la première | Planifier le retour avec le mode maintenance de CARP |
| DHCP fourni par FW1 seul | FW1 éteint, un nouveau poste n'obtient pas d'adresse | Étudier la redondance du DHCP |
| Pas d'adresse virtuelle côté WAN | Les connexions vers Internet seraient probablement coupées lors d'un basculement, malgré pfsync | Créer une adresse virtuelle WAN et y faire sortir le trafic traduit, puis tester une vraie session |
| XMLRPC utilise `root`, sans vérifier le certificat de FW2 | Un équipement qui se ferait passer pour FW2 sur SYNC pourrait recevoir ce mot de passe | Créer un compte dédié aux droits limités et un certificat vérifiable |
| Suricata limité à une liste et à une interface | Les autres attaques et les autres zones ne sont pas surveillées | Ajouter des listes selon la mémoire disponible, puis surveiller les nouvelles zones |
| Suricata ne lit pas le contenu chiffré | Une attaque transportée en HTTPS peut lui échapper | Compléter par une surveillance sur les postes |
| Alertes consultées à la main sur chaque pare-feu | Une alerte peut passer inaperçue | Les centraliser dans un outil de supervision |
| IPv6 actif sur le WAN mais absent du plan | Un trafic non prévu pourrait échapper aux règles IPv4 | Le désactiver ou le filtrer explicitement |
| Aucune sauvegarde de la configuration | Une erreur oblige à tout refaire | Exporter la configuration, sans la publier car elle contient des secrets |
| Image communautaire | L'empreinte prouve un téléchargement intact, pas la fiabilité de l'auteur | Réserver cette image au lab |

## 18. Suite du projet

1. Renforcer la protection du compte d'administration.
2. Contrôler la recopie du NAT.
3. Régénérer le certificat web de FW2.
4. Suivre une vraie session pendant une panne, après ajout d'une adresse virtuelle côté WAN.
5. Tester le blocage depuis les autres zones.
6. Installer le bastion JumpServer.

Trois mécanismes assurent la haute disponibilité :

- **CARP** partage une adresse IP virtuelle entre les deux pare-feu ;
- **pfsync** copie l'état des connexions en cours vers le second ;
- **XMLRPC** recopie la configuration du premier vers le second.

---

*Les titres, encadrés et notes ont été ajoutés autour de captures réelles, parfois recadrées. Les résultats affichés ne sont pas modifiés. Le nom de la machine hôte, tout ou partie des adresses MAC, les valeurs IPv6 locales et les empreintes de certificat sont masqués.*
