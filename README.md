# homelab-network-cybersecurity

Homelab personnel d'administration systèmes, réseau et cybersécurité, conçu pour reproduire à petite échelle une infrastructure d'entreprise. Projet mené en parallèle d'un BTS CIEL (option Informatique et Réseaux).

> **Statut :** phase de conception. Le matériel est en cours d'inventaire, rien n'est encore déployé. Ce dépôt distingue toujours ce qui **existe**, ce qui est **à vérifier** et ce qui est **prévu**.

## Objectifs

- Administrer des serveurs Linux et Windows (Debian, Ubuntu Server, Windows Server, Active Directory).
- Construire un réseau segmenté : plan d'adressage, VLAN, trunk 802.1Q, routage inter-VLAN, DHCP, DNS, filtrage.
- Virtualiser avec Proxmox VE (si le matériel le permet) et un hyperviseur de bureau.
- Monter des laboratoires de cybersécurité isolés (reconnaissance, durcissement, détection d'intrusion).
- Superviser l'infrastructure et analyser les journaux.
- Documenter chaque réalisation de façon reproductible.

Détail : [docs/objectifs.md](docs/objectifs.md)

## État d'avancement

| Domaine | État |
|---|---|
| Inventaire matériel | En cours — [docs/inventaire-materiel.md](docs/inventaire-materiel.md) |
| Architecture cible | Conçue, non déployée — [docs/architecture.md](docs/architecture.md) |
| Plan d'adressage | Provisoire — [docs/plan-adressage-ip.md](docs/plan-adressage-ip.md) |
| Proxmox VE | Prévu, dépend du test du serveur — [proxmox/](proxmox/) |
| VLAN | Prévu, nécessite un switch manageable — [docs/vlan.md](docs/vlan.md) |
| Labs cybersécurité | Prévu — [cybersecurity/](cybersecurity/) |
| Supervision | Prévu — [monitoring/](monitoring/) |

Feuille de route : [docs/feuille-de-route.md](docs/feuille-de-route.md)

## Architecture (vue d'ensemble)

Schémas Mermaid dans [diagrams/](diagrams/) :

1. Architecture physique
2. Architecture logique
3. Architecture de virtualisation
4. Topologie réseau
5. Segmentation VLAN (cible)

## Organisation du dépôt

```
docs/             documentation générale (objectifs, inventaire, architecture, sécurité)
diagrams/         schémas Mermaid (.mmd)
proxmox/          installation et configuration de l'hyperviseur
servers/          serveurs Debian, Ubuntu, Windows Server
networking/       VLAN, routage, pare-feu, DNS, DHCP
cybersecurity/    CTF, plateformes d'entraînement, machines vulnérables
monitoring/       supervision et journaux
projects/         projets complets documentés
reports/          comptes rendus et journal de bord
```

## Règles du projet

- Toute action offensive se fait uniquement sur mes propres machines ou sur des plateformes autorisées (voir [docs/securite.md](docs/securite.md)).
- Aucun secret (mot de passe, clé privée, IP publique) n'est publié dans ce dépôt.
- Chaque installation est validée par des tests documentés avant d'être considérée comme terminée.

## Licence

Documentation publiée à titre personnel et pédagogique.
