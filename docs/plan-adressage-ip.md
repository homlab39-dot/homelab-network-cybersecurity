# Plan d'adressage IP

**Statut : provisoire.** Le réseau domestique actuel doit être relevé avant toute décision.

## Réseau existant

| Élément | Valeur |
|---|---|
| Réseau de la box | à relever (`ip a` sous Linux, `ipconfig` sous Windows) |
| Passerelle | à relever |
| Plage DHCP de la box | à relever |

## Plan cible (VLAN, non déployé)

Choix : un `/24` par VLAN dans `10.10.0.0/16`, avec l'ID de VLAN dans le troisième octet.

| VLAN | Nom | Réseau | Usage |
|---|---|---|---|
| 10 | MANAGEMENT | 10.10.10.0/24 | Administration (Proxmox, switch, pare-feu) |
| 20 | SERVEURS | 10.10.20.0/24 | Serveurs permanents |
| 30 | LAB-OFFENSIF | 10.10.30.0/24 | Kali, machines vulnérables, isolé |
| 40 | CLIENTS | 10.10.40.0/24 | Postes clients, domaine Active Directory |

Conventions : passerelle en `.1`, serveurs fixes de `.2` à `.49`, plage DHCP de `.100` à `.199`.

## Adresses réservées (à compléter au déploiement)

| Hôte | VLAN | Adresse | Rôle |
|---|---|---|---|
| — | — | — | — |
