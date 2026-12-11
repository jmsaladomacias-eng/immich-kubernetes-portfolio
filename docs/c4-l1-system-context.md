# Immich AS-IS · System context

This C4 Level 1 view describes a personal Immich lab. The 10 December 2026 snapshot observed one ready K3s node, five ready pods and ready Service endpoints. The public manifests represent the same architecture with example storage and placement settings. [Public manifests](../k8s/)

```mermaid
flowchart LR
    person["Person · Immich user"]
    immich["Software system · Immich photo library"]
    photos["External storage · NFSv4 original photos"]
    disk["Node-local SSD · Application data, database and pilot library"]

    subgraph platform["Hosting context"]
        direction TB
        hypervisor["Proxmox VE · Supplied hosting context"]
        guest["Ubuntu Server VM · Supplied VM placement"]
        cluster["K3s · One observed control-plane node"]
        hypervisor -.->|Hosts| guest
        guest -->|Runs| cluster
    end

    person -->|Configured NodePort TCP 30082| immich
    immich -->|Reads originals through a node mount| photos
    immich -->|Stores application and database data| disk
    immich -->|Reads pilot library| disk
    cluster -->|Hosts workloads| immich
```

The snapshot confirmed Ubuntu/K3s state and the node's SSD and NFS mounts. Proxmox and guest placement are supplied lab context. The NodePort is the configured access path. Client reachability, public exposure and TLS termination were outside the check.

[Container diagram](c4-l2-container.md) · [Deployment diagram](deployment-diagram.md)
