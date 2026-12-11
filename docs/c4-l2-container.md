# Immich AS-IS · Containers and Services

This C4 Level 2 view shows application components and the Kubernetes Services that route traffic in namespace `immich`. The 10 December 2026 snapshot showed ready endpoints for each Service. The diagram describes configured routes based on the [public manifests](../k8s/) and the lab comparison.

```mermaid
flowchart LR
    person["Person · Immich user"]

    subgraph immich["Immich system · Namespace immich"]
        web["Service · immich-web-service-v2<br/>NodePort 30082 to TCP 3001"]
        server["Container · Immich Server"]
        dbsvc["Service · database-v2<br/>ClusterIP TCP 5432"]
        db["Container · PostgreSQL"]
        redsvc["Service · redis-v2<br/>ClusterIP TCP 6379"]
        redis["Container · Redis"]
        mlsvc["Service · immich-machine-learning-v2<br/>ClusterIP TCP 3003"]
        ml["Container · Machine Learning"]
        expsvc["Service · immich-redis-exporter-v2<br/>ClusterIP TCP 9121"]
        exporter["Container · Redis Exporter"]

        web --> server
        server -->|PostgreSQL| dbsvc
        dbsvc --> db
        server -->|Redis| redsvc
        redsvc --> redis
        server -->|HTTP| mlsvc
        mlsvc --> ml
        expsvc -->|Named target metrics| exporter
        exporter -->|Redis| redsvc
    end

    subgraph backing["Storage dependencies"]
        appdata["Local SSD · Application PV and PVC"]
        dbdata["Same local SSD · PostgreSQL PV and PVC"]
        originals["NFS-backed host mount · Original media"]
        pilot["Local SSD host mount · Pilot library"]
    end

    person -->|Configured web entry| web
    server -->|Reads and writes| appdata
    db -->|Persists database data| dbdata
    server -->|Read-only| originals
    server -->|Read-only| pilot
```

The server and exporter use the same-namespace Service names shown above. The database inputs reference a separately provisioned Kubernetes Secret. The snapshot did not test pod DNS, authenticated PostgreSQL, Redis operations, ML inference or a Prometheus scrape. The exporter Service is shown without a confirmed scraper.

[System context](c4-l1-system-context.md) · [Deployment diagram](deployment-diagram.md)
