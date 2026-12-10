# Architecture

*Dernière mise à jour : 2026-12-10*

Les schémas sont dans [../diagrams/](../diagrams/README.md). Les éléments non possédés ou non confirmés y sont représentés en pointillés.

## Principe

Deux environnements de virtualisation indépendants et un poste d'administration :

| Élément | Rôle |
|---|---|
| HP EliteDesk 800 G1 Mini (Proxmox VE) | VM permanentes : serveurs Linux, services réseau, Docker, supervision |
| PC fixe Windows 11 | Laboratoires de cybersécurité en VM, isolés (Kali, machines vulnérables, tests) |
| PC portable | Administration : interface Proxmox, SSH, Wireshark, documentation |
| Box Internet | Routeur de bordure, accès Internet |

## Contrainte matérielle actuelle

Une seule prise RJ45 murale dans la pièce. Un switch est donc nécessaire pour connecter plusieurs machines. Sans lui, le portable peut passer par le Wi-Fi.

## Isolation des laboratoires

- Phase 1 : réseau interne ou host-only de l'hyperviseur de bureau, sans accès au réseau domestique.
- Phase 2 : VLAN dédié au laboratoire offensif, derrière un pare-feu virtuel.
- Le mode Bridge est réservé aux VM qui doivent dialoguer avec le HP.

## Évolution prévue

1. Réseau plat : prise murale → switch → machines.
2. Pare-feu virtuel (OPNsense / pfSense) sur Proxmox.
3. Segmentation en VLAN avec switch manageable.
4. Active Directory, supervision, détection d'intrusion.
