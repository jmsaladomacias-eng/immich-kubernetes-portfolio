# Immich AS-IS · Deployment and storage placement

The 10 December 2026 snapshot observed four Deployments and one StatefulSet, each with a single ready pod on the same K3s node. Labels identify workload roles and controllers. The Proxmox and VM hierarchy is supplied context. [Public manifests](../k8s/)

```mermaid
flowchart TB
    client["Person · Immich user"]
    nfs["External NFSv4 export · Original photos"]

    subgraph platform["Proxmox VE · Supplied hosting context"]
        subgraph guest["Ubuntu Server VM · Supplied VM placement"]
            subgraph cluster["K3s · Single control-plane node"]
                subgraph ns["Namespace immich"]
                    web["Service · immich-web-service-v2<br/>NodePort 30082 to TCP 3001"]
                    s["Deployment · immich-server-v2<br/>One Immich server pod"]
                    db["StatefulSet · immich-postgres-v2<br/>One PostgreSQL pod"]
                    ml["Deployment · immich-machine-learning-v2<br/>One ML pod"]
                    redis["Deployment · immich-redis-v2<br/>One Redis pod"]
                    exp["Deployment · immich-redis-exporter-v2<br/>One Redis exporter pod"]
                    ac["PVC · immich-data-v2-pvc"]
                    dc["PVC · immich-postgres-v2-pvc"]
                    web --> s
                    s --> ac
                    db --> dc
                end
                ap["PV · immich-data-v2-pv · 90 GiB<br/>Required hostname affinity"]
                dp["PV · immich-postgres-v2-pv · 8 GiB<br/>Required hostname affinity"]
                ac -->|Bound| ap
                dc -->|Bound| dp
            end

            subgraph backing["Node storage"]
                ssd["One ext4 SSD"]
                originalhost["Node NFS mount · Original library"]
                pilothost["Node-local pilot library directory"]
            end
            ap -->|Local application data| ssd
            dp -->|Local database data| ssd
            pilothost -->|Same device| ssd
            s -->|Read-only hostPath| originalhost
            s -->|Read-only hostPath| pilothost
        end
    end

    client -->|Configured web entry| web
    nfs -->|Mounted on node| originalhost
```

Both local PVs declare `ReadWriteOnce`, reclaim policy `Retain`, and required hostname affinity. Their claims bind separate directories on **one SSD**. The server requires its local claim and the appropriate originals and pilot mounts on the eligible node. Adding workers alone would leave these placement constraints in effect.

The lab comparison covered the declared fields of the 14 resources in the private manifest set. The public PVs and server manifest contain illustrative environment settings. The [public validation notes](../README.md#reproducibility-and-safe-adaptation) record existing-cluster dry-run rejections for the two PVs. Clean-target admission, failover and restore remain unverified.

[System context](c4-l1-system-context.md) · [Container diagram](c4-l2-container.md)
