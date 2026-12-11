# Storingsmelder van Joran Van der Jeught

Storingsmelder draait op een Kubernetes-cluster, samen met een PostgreSQL-database. Alle manifests staan in de map `k8s`.

1. Stap 1: Clone git repo en ga in de map
``` bash
git clone https://github.com/JoranVanderJeught/cloud-computing.git
cd cloud-computing
```

2. Stap 2: Een namespace aanmaken
``` bash
kubectl create namespace proef
```

3. Stap 3: Alles opzetten
``` bash
kubectl apply -f k8s/ -n proef
```

4. Stap 4: Controleren of alles draait
``` bash
kubectl get pods -n proef
```
Wacht tot alle pods op `Running` staan. Staan de pods van de applicatie even op `Error` of `CrashLoopBackOff`, dan was de database nog niet klaar. Kubernetes herstart ze vanzelf.

5. Stap 5: De applicatie openen
``` bash
kubectl port-forward service/storingsmelder 8000:80 -n proef
```
Surf naar http://localhost:8000. Op http://localhost:8000/health moet `"opslag":"PostgreSQL"` staan.

6. Stap 6: Opruimen
``` bash
kubectl delete namespace proef
```

## Wat ik gedaan heb

- **k8s/deployment.yaml**: een Deployment met 2 replicas van mijn applicatie. Het image komt van `ghcr.io/joranvanderjeught/storingsmelder:1.1` (publiek, met versienummer). De applicatie krijgt `DATABASE_URL` mee en vindt de database op de naam `db`.
- **k8s/service.yaml**: een Service `storingsmelder` op poort 80, die het verkeer verdeelt over de pods op poort 8000.
- **k8s/db-deployment.yaml**: een Deployment met PostgreSQL 18.
- **k8s/db-service.yaml**: een Service `db` op poort 5432. Via die naam vindt de applicatie de database, net zoals in compose.
- Het wachtwoord staat voorlopig nog in de manifests. Dat mag voor deze opdracht en wordt in opdracht 3 een Secret.
- **k8s/whoami.yaml** en **k8s/whoami-service.yaml** zijn de testapplicatie uit labo 4 en 5. Die starten mee, maar zijn niet nodig voor Storingsmelder.
- De database heeft nog geen opslag: als de database-pod verdwijnt, zijn de meldingen weg.
