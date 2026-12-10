# Procédure : inventaire du HP EliteDesk 800 G1 Mini

## Objectif

Identifier processeur, RAM, stockage et capacités de virtualisation avant toute installation.

## Méthode 1 : BIOS

1. Brancher écran, clavier, alimentation et démarrer.
2. Appuyer sur `F10` au démarrage pour entrer dans le BIOS.
3. Relever : modèle du processeur, quantité de RAM, disque détecté.
4. Vérifier que *Virtualization Technology (VT-x)* et *VT-d* sont activées.

## Méthode 2 : clé USB Debian Live

```bash
lscpu | grep -E "Model name|Virtualization"   # processeur et virtualisation
free -h                                       # mémoire vive
lsblk                                         # disques et partitions
sudo dmidecode -t memory | grep -E "Size|Type|Speed"   # barrettes et slots
```

## Résultats

| Élément | Valeur relevée |
|---|---|
| Processeur | |
| RAM installée / slots libres | |
| Stockage (type et taille) | |
| VT-x | |
| VT-d | |
| Démarrage possible | |

## Décision

Renseigner ici la conclusion : Proxmox envisageable, extension nécessaire, ou usage différent.
