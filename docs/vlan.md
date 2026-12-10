# VLAN

**Statut : prévu.** La phase VLAN nécessite un switch manageable (802.1Q) et un routeur ou pare-feu capable de faire du routage inter-VLAN.

## Tableau des VLAN cibles

| ID | Nom | Réseau | Politique de filtrage |
|---|---|---|---|
| 10 | MANAGEMENT | 10.10.10.0/24 | Accessible uniquement depuis le poste d'administration |
| 20 | SERVEURS | 10.10.20.0/24 | Accès contrôlé depuis les clients et le management |
| 30 | LAB-OFFENSIF | 10.10.30.0/24 | Aucun accès vers le réseau domestique ni vers Internet par défaut |
| 40 | CLIENTS | 10.10.40.0/24 | Accès aux serveurs, pas d'accès au management |

## Matrice de flux (cible)

À compléter lors de la configuration du pare-feu.

## Prérequis

- [ ] Switch manageable identifié ou acquis.
- [ ] Interfaces Proxmox configurées en bridge compatible VLAN.
- [ ] Pare-feu virtuel déployé.

Documentation technique associée : [../networking/vlan/](../networking/vlan/README.md)
