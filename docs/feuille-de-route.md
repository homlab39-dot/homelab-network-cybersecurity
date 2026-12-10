# Feuille de route

Chaque étape a un résultat vérifiable. Les durées sont indicatives et dépendent du matériel disponible.

| Phase | Contenu | Résultat vérifiable |
|---|---|---|
| 0. Préparation | Dépôt GitHub, inventaire, plan d'adressage provisoire | Dépôt publié, inventaire à jour |
| 1. Banc d'essai | VM Debian sous KVM ou VirtualBox, SSH, utilisateurs, pare-feu local | Connexion SSH par clé testée, procédure documentée |
| 2. Inventaire matériel | Test du HP EliteDesk, switch, box | Fiche d'inventaire complétée, décision Proxmox |
| 3. Réseau de base | Switch, relevé du réseau existant, tests de connectivité | Schéma réel validé par `ping`, `traceroute` |
| 4. Proxmox | Installation, stockage, réseau, première VM | VM accessible par SSH depuis le portable |
| 5. Services | DHCP, DNS, serveur web, Docker | Chaque service testé depuis un client |
| 6. Windows Server | Active Directory, DNS, DHCP, GPO, client joint au domaine | Connexion d'un utilisateur du domaine |
| 7. Labs offensifs | Kali et machines vulnérables en réseau isolé | Scan `nmap` documenté, isolation prouvée |
| 8. VLAN | Switch manageable, trunk, routage inter-VLAN, pare-feu | Matrice de flux validée par tests |
| 9. Supervision | Uptime Kuma, Grafana, Prometheus, Wazuh | Alerte déclenchée volontairement et reçue |
| 10. CTF en continu | Root-Me, TryHackMe, Hack The Box | Compte rendu par challenge dans `cybersecurity/` |

## Règle

Une phase est terminée quand ses tests sont réussis **et** que la documentation est publiée.
