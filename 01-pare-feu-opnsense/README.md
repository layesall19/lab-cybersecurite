# Lab pare-feu OPNsense sur Mac Apple Silicon

Pare-feu OPNsense installé dans VMware Fusion sur un Mac M1, entre Internet et un réseau interne isolé. Le lab reproduit un réseau d'entreprise segmenté en zones, avec deux pare-feu en haute disponibilité, du filtrage et de la détection d'intrusion.

> **État au 2 janvier 2027 : tous les tests prévus sont faits.** Deux pare-feu fonctionnent côte à côte et un poste client du réseau interne accède à Internet. Ils partagent une adresse virtuelle CARP : quand FW1 est arrêté, FW2 prend le relais, puis FW1 reprend son rôle à son retour. L'état des connexions est copié d'un pare-feu à l'autre avec pfsync, et la configuration de FW1 vers FW2 avec XMLRPC. Suricata surveille le réseau SOC sur les deux pare-feu, en détection seule. Cinq autres zones sont en place : une machine de la DMZ accède à Internet, mais le pare-feu lui interdit le réseau SOC. Lors du test final, les six zones ont basculé : 3,12 s d'interruption à l'arrêt de FW1, 4,78 s à son retour. Les améliorations encore à faire sont listées comme telles.

**Technologies :** OPNsense 26.7 (FreeBSD, ARM64), Suricata, VMware Fusion, QEMU, réseau IPv4.

## Architecture actuelle

```mermaid
flowchart TB
    NET([Internet]) --- NAT["VMware Fusion : vmnet3, NAT<br/>192.168.100.0/24"]
    NAT --- FW1["<b>FW1</b> : OPNsense 26.7<br/>WAN em0 : 192.168.100.128/24<br/>LAN em3 : 192.168.10.1/26<br/>SYNC em5 : 172.16.1.2/24"]
    NAT --- FW2["<b>FW2</b> : OPNsense 26.7<br/>WAN em0 : 192.168.100.129/24<br/>LAN em3 : 192.168.10.2/26<br/>SYNC em5 : 172.16.1.3/24"]
    FW1 <-->|"SYNC : vmnet10, isolé"| FW2
    FW1 --- SOC["Réseau SOC : vmnet2, isolé<br/>192.168.10.0/26"]
    FW2 --- SOC
    FW1 --- Z["Cinq autres zones isolées<br/>LANDOCKER, DMZ, AD, USERS, HONEYPOT"]
    FW2 --- Z
    SOC --- CLI["Poste client Ubuntu<br/>192.168.10.21/26 (DHCP)"]
```

![Tableau de bord de FW1](captures/13-interface-web-tableau-de-bord.png)

## Avancement

| Étape | État |
|---|---|
| Réseau SOC isolé et réseau WAN en NAT | Fait |
| Pare-feu FW1 : installation, interfaces, adresses, accès Internet | Fait |
| Poste client du SOC : adresse par DHCP, accès Internet à travers FW1 | Fait |
| Interface web d'administration | Fait |
| Second pare-feu FW2 : clone, nom et adresses propres, fonctionne avec FW1 | Fait |
| Adresse virtuelle CARP : FW1 maître, FW2 en secours | Fait |
| Basculement vers FW2 et retour sur FW1 | Fait |
| Lien SYNC réservé aux deux pare-feu | Fait |
| Synchronisation des connexions avec pfsync | Fait |
| Recopie de la configuration avec XMLRPC | Fait, vérifié avec un alias, des règles et des adresses virtuelles |
| Détection d'intrusion avec Suricata | Fait sur le SOC, sur FW1 et FW2, y compris pendant une panne |
| Cinq autres zones : adresses et passerelles virtuelles | Fait |
| Règles de filtrage par zone, avec un blocage prouvé | Fait, blocage testé depuis la DMZ |
| Test final de panne sur toutes les zones | Fait, interruption mesurée à l'arrêt et au retour |

## Problèmes résolus

| Problème | Cause | Solution |
|---|---|---|
| pfSense ne démarre pas sur Mac M1 | pfSense CE vise les processeurs x86, Fusion sur Apple Silicon ne lance que de l'ARM | OPNsense en version ARM64, image convertie avec QEMU |
| Programme tué au premier démarrage | Mémoire de la machine virtuelle insuffisante | Mémoire portée à 2 Go |
| Interface web injoignable après l'ajout de six cartes | FreeBSD a renuméroté les cartes, le LAN a changé de réseau | Cartes identifiées par adresse MAC, interfaces réaffectées |
| WAN sans adresse | Cartes WAN et LAN inversées | Réaffectation des interfaces dans la console |
| Plages du WAN et du SOC qui se chevauchent | Le NAT par défaut de Fusion utilisait `192.168.10.0/24`, qui englobe le SOC en `192.168.10.0/26` | Réseau WAN dédié en `192.168.100.0/24` |
| Noms de domaine non résolus quand FW1 est éteint | Le client n'utilisait que le DNS de FW1 | Adresse virtuelle distribuée comme passerelle et DNS |
| Règle de blocage sans effet | Son alias était écrit, mais vide une fois chargé | Alias appliqué de nouveau, contenu vérifié dans les diagnostics |
| Règles appliquées à toutes les interfaces, WAN compris | Aucune interface choisie à la saisie | Règles limitées aux quatre zones concernées |
| Aucune alerte Suricata sur FW2 | Règles téléchargées, mais service non activé | Service activé, puis test refait : 6 alertes |

Le **[rapport complet](RAPPORT.md)** contient le récapitulatif de chaque phase, les commandes et les captures.

## Ce que j'ai appris

- **Tester comme un utilisateur.** Un ping réussi ne prouve pas que le service fonctionne : le DNS était en panne alors que 8.8.8.8 répondait.
- **Ne pas se fier aux noms des cartes réseau.** Ils peuvent changer après un ajout de matériel. L'adresse MAC, elle, identifie la carte.
- **Vérifier les plages d'adresses avant de relier deux réseaux.** Un chevauchement entre le WAN et le réseau interne rend le routage ambigu.
- **Contrôler ce qu'un clone emporte avec lui :** adresses, nom, DHCP, mais aussi certificat.
- **Copier un état ne suffit pas à garder une session.** Si l'adresse de sortie change avec le pare-feu, la connexion vers Internet risque quand même d'être coupée.
- **Zéro alerte ne prouve rien.** Une détection arrêtée ressemble à un réseau calme. Il faut la déclencher volontairement pour savoir qu'elle fonctionne.
- **Une règle affichée n'est pas une règle efficace.** Mon blocage reposait sur une liste vide, sans aucun avertissement. Je vérifie maintenant ce que le pare-feu a réellement chargé.
- **Ne pas confondre silence et blocage.** Un ping sans réponse peut venir d'une machine éteinte. C'est le journal qui prouve que la règle a agi.
- **Le retour à la normale se planifie aussi.** Rallumer FW1 a interrompu le service plus longtemps que son arrêt.
- **Ouvrir le strict nécessaire.** Le lien entre les deux pare-feu n'accepte que son propre réseau.

## Limites actuelles

- Blocage testé depuis la DMZ seulement, avec des pings. Les autres zones n'ont pas encore de machine.
- Interruption mesurée une fois dans chaque sens, sur le SOC, avec un arrêt propre de FW1. Une panne brutale n'est pas testée.
- Sortie vers Internet sans restriction de ports, et SOC autorisé vers toutes les zones.
- Maintien d'une session pendant une panne non testé. Sans adresse virtuelle côté WAN, une connexion vers Internet serait probablement coupée, malgré pfsync.
- Suricata utilise une seule liste de signatures, sur une seule interface. Il alerte sans bloquer et ne lit pas le contenu chiffré.
- DHCP fourni par FW1 seul : s'il est éteint, un nouveau poste n'obtient pas d'adresse.
- Image OPNsense ARM64 communautaire, réservée à un lab.

## Contenu du dossier

```
├── README.md      Présentation du projet
├── RAPPORT.md     Rapport détaillé, étape par étape
└── captures/      Captures d'écran numérotées dans l'ordre du rapport
```

## Auteur

[layesall19](https://github.com/layesall19), lab de cybersécurité.
