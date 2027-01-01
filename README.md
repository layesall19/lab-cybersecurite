# Labs de cybersécurité

Des projets pratiques, documentés au fur et à mesure : ce que j'ai construit, les tests réalisés, les pannes rencontrées et les limites qui restent.

| Projet | Sujet | État |
|---|---|---|
| [01 · Pare-feu OPNsense redondants](01-pare-feu-opnsense/) | Segmentation réseau, haute disponibilité avec CARP, détection d'intrusion avec Suricata | En cours |
| 02 · Accès d'administration | Bastion JumpServer | À venir |
| 03 · Active Directory | Gestion des identités et des accès | À venir |

## Le projet en cours

Deux pare-feu se relaient en cas de panne : les postes gardent la même passerelle, portée par le pare-feu actif.

![L'adresse virtuelle passe de FW1 à FW2](01-pare-feu-opnsense/captures/00-schema-basculement.png)

**Résultat mesuré :** 363 réponses sur 366 pendant l'arrêt du pare-feu principal, sans rien changer sur le poste client.

**Leçon principale :** le ping passait, mais les noms de domaine ne se résolvaient plus. Il a fallu tester comme un utilisateur pour trouver ce défaut et le corriger.

[Voir le projet](01-pare-feu-opnsense/) · [Lire le rapport complet](01-pare-feu-opnsense/RAPPORT.md)

## Compétences mises en pratique

| Compétence | Où la voir |
|---|---|
| Segmenter un réseau et construire un plan d'adressage | [Plan d'adressage](01-pare-feu-opnsense/RAPPORT.md#2-plan-dadressage) |
| Installer et administrer un pare-feu OPNsense | [Adressage de FW1](01-pare-feu-opnsense/RAPPORT.md#7-adressage-final-de-fw1) |
| Mettre en place une haute disponibilité et la tester en éteignant le pare-feu principal | [Adresse virtuelle CARP](01-pare-feu-opnsense/RAPPORT.md#11-adresse-virtuelle-carp) |
| Filtrer le trafic entre zones et prouver le blocage par les journaux | [Cinq zones et filtrage](01-pare-feu-opnsense/RAPPORT.md#14-cinq-zones-et-filtrage) |
| Détecter une intrusion avec Suricata et vérifier que l'alerte se déclenche | [Détection d'intrusion](01-pare-feu-opnsense/RAPPORT.md#13-détection-dintrusion-avec-suricata) |
| Diagnostiquer un incident : symptôme, cause, correction | [Incidents](01-pare-feu-opnsense/RAPPORT.md#6-premier-démarrage-et-incidents) |
| Documenter et reconnaître les limites d'un travail | [Limites et améliorations](01-pare-feu-opnsense/RAPPORT.md#16-limites-et-améliorations) |

## Méthode

- Une étape n'est notée « Fait » que si une capture le prouve.
- Les identifiants, adresses MAC et empreintes de certificat sont masqués.
- Tout fonctionne dans un environnement de test isolé.
