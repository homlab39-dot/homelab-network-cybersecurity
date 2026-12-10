# Diagrammes

Les schémas sont écrits en [Mermaid](https://mermaid.js.org/). Vert : existant. Jaune : à vérifier. Pointillés gris : prévu.

## architecture-physique

```mermaid
flowchart TB
    internet((Internet))
    box["Box Internet<br/>(existant)"]
    prise["Prise RJ45 murale<br/>(existant, destination à vérifier)"]
    switch["Switch<br/>(à confirmer)"]
    pcfixe["PC fixe Windows 11<br/>(existant)"]
    hp["HP EliteDesk 800 G1 Mini<br/>(existant, non testé)"]
    portable["PC portable<br/>(existant)"]
    pchp["PC HP Debian 13<br/>(existant)"]

    internet --- box
    box -.- prise
    prise --- pcfixe
    prise -.-> switch
    switch -.- pcfixe
    switch -.- hp
    switch -.- portable
    portable -. Wi-Fi .- box

    classDef existe fill:#d4edda,stroke:#28a745,color:#000
    classDef verif fill:#fff3cd,stroke:#ffc107,color:#000
    class box,prise,pcfixe,portable,pchp existe
    class switch,hp verif
```

## architecture-logique

```mermaid
flowchart LR
    internet((Internet)) --- box["Box Internet<br/>réseau domestique"]
    box --- admin["PC portable<br/>administration"]
    box --- pcfixe["PC fixe Windows 11<br/>hyperviseur de bureau"]
    box -.- proxmox["HP EliteDesk<br/>Proxmox VE (prévu)"]

    subgraph LAB["Lab isolé (réseau interne, prévu)"]
        kali["VM Kali Linux"]
        vuln["VM machines vulnérables"]
    end
    pcfixe -.- LAB

    subgraph SRV["VM permanentes (prévues)"]
        deb["Debian Server"]
        docker["Docker"]
        sup["Supervision"]
    end
    proxmox -.- SRV

    admin -. SSH / HTTPS .-> proxmox

    classDef futur fill:#f8f9fa,stroke:#6c757d,stroke-dasharray: 5 5,color:#000
    class proxmox,kali,vuln,deb,docker,sup futur
```

## architecture-virtualisation

```mermaid
flowchart TB
    subgraph HP["HP EliteDesk — Proxmox VE (prévu, sous réserve de test)"]
        direction TB
        pve["Proxmox VE"]
        vm1["VM Debian Server"]
        vm2["VM Ubuntu Server"]
        vm3["VM Windows Server (AD)"]
        vm4["VM Supervision"]
        vm5["VM pare-feu (OPNsense / pfSense)"]
        pve --- vm1 & vm2 & vm3 & vm4 & vm5
    end
    subgraph PC["PC fixe — Windows 11 (existant)"]
        direction TB
        hv["Hyperviseur de bureau<br/>(VirtualBox / VMware / Hyper-V à choisir)"]
        lab1["VM Kali Linux (prévue)"]
        lab2["VM machines vulnérables (prévues)"]
        hv --- lab1 & lab2
    end
    classDef futur fill:#f8f9fa,stroke:#6c757d,stroke-dasharray: 5 5,color:#000
    class pve,vm1,vm2,vm3,vm4,vm5,lab1,lab2 futur
```

## topologie-reseau

```mermaid
flowchart TB
    internet((Internet)) --- box["Box Internet — réseau domestique (à relever)"]
    box --- pcfixe["PC fixe — Windows 11"]
    box -.- sw["Switch (à confirmer)"]
    sw -.- hp["HP EliteDesk — Proxmox (prévu)"]
    sw -.- pt["PC portable"]
    pcfixe --- vnet["Réseau interne de l'hyperviseur<br/>(isolé, prévu)"]
    vnet -.- vms["VM de laboratoire"]

    classDef futur fill:#f8f9fa,stroke:#6c757d,stroke-dasharray: 5 5,color:#000
    class sw,hp,vnet,vms futur
```

## segmentation-vlan

```mermaid
flowchart TB
    %% Schéma CIBLE — aucun élément n'est déployé à ce jour
    box["Box Internet"] --- fw["Pare-feu virtuel (prévu)"]
    fw --- sw["Switch manageable (prévu)<br/>trunk 802.1Q"]
    sw --- v10["VLAN 10 — MANAGEMENT<br/>10.10.10.0/24"]
    sw --- v20["VLAN 20 — SERVEURS<br/>10.10.20.0/24"]
    sw --- v30["VLAN 30 — LAB-OFFENSIF<br/>10.10.30.0/24"]
    sw --- v40["VLAN 40 — CLIENTS<br/>10.10.40.0/24"]

    classDef futur fill:#f8f9fa,stroke:#6c757d,stroke-dasharray: 5 5,color:#000
    class fw,sw,v10,v20,v30,v40 futur
```
