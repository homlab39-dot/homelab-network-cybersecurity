# Inventaire matériel

*Dernière mise à jour : 2026-12-10*

Légende : ✅ confirmé · ❓ à vérifier · 🕓 prévu (non possédé)

## Machines

| Équipement | État | Caractéristiques | Rôle prévu |
|---|---|---|---|
| PC fixe | ✅ | Intel Core i5-10400F, NVIDIA RTX 3060 Ti, 16 Go DDR4, SSD + HDD (~600 Go libres), Windows 11 (conservé) | Poste principal + VM de laboratoire (hyperviseur de bureau) |
| HP EliteDesk 800 G1 Mini | ❓ non testé | CPU, RAM, stockage inconnus | Serveur Proxmox VE, si les tests sont concluants |
| PC portable (Région Île-de-France, 2022) | ✅ possédé, specs ❓ | Windows 11 | Poste d'administration (SSH, Wireshark, interfaces web) |
| PC HP sous Debian 13 | ✅ | Modèle à préciser | Poste de travail Linux, banc d'essai (KVM, Git) |

## Réseau

| Équipement | État | Remarque |
|---|---|---|
| Box Internet personnelle | ✅ | Modèle et nombre de ports LAN à relever |
| Prise RJ45 murale (chambre) | ✅ | Unique prise de la chambre, destination du câble à vérifier |
| Switch | ❓ | Possiblement possédé, à confirmer : modèle, ports, vitesse, manageable ou non |
| Pare-feu dédié | 🕓 | Prévu en VM (pfSense / OPNsense) |
| Switch manageable (VLAN) | 🕓 | Nécessaire pour la phase VLAN |

## Informations à relever

- [ ] Modèle exact du switch, nombre de ports, vitesse (10/100 ou Gigabit), manageable ou non.
- [ ] HP EliteDesk : processeur, RAM (quantité et slots libres), stockage, virtualisation (VT-x / VT-d) dans le BIOS.
- [ ] Caractéristiques du PC portable.
- [ ] Ports LAN libres sur la box.
- [ ] Parcours du câble RJ45 mural jusqu'à la box.
- [ ] Édition de Windows 11 du PC fixe (Famille ou Pro).

## Inventaire logiciel

| Logiciel | État |
|---|---|
| Debian 13 (PC HP) | ✅ installé |
| Windows 11 (PC fixe, portable) | ✅ installé |
| VirtualBox / VMware / Hyper-V | 🕓 à choisir selon l'édition de Windows |
| Proxmox VE | 🕓 dépend du test du HP EliteDesk |
