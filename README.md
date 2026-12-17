# Storingsmelder van Joran Van der Jeught

Storingsmelder draait op een Kubernetes-cluster, samen met een PostgreSQL-database. Alle manifests staan in de map `k8s`.

## Vooraf: Traefik

De applicatie is bereikbaar via een Ingress op de hostnaam `storingen.localhost`. Daarvoor moet Traefik op de cluster staan:
``` bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace --wait
```

1. Stap 1: Clone git repo en ga in de map
``` bash
git clone https://github.com/JoranVanderJeught/cloud-computing.git
cd cloud-computing
```

2. Stap 2: Het Secret aanmaken

Het wachtwoord staat niet in de repo. Kopieer het voorbeeldbestand en vul zelf een wachtwoord in bij `POSTGRES_PASSWORD` (alleen letters en cijfers):
``` bash
cp k8s/secret.example.yaml k8s/secret.yaml
```
`k8s/secret.yaml` staat in `.gitignore` en komt nooit in Git.

3. Stap 3: Een namespace aanmaken
``` bash
kubectl create namespace proef
```

4. Stap 4: Alles opzetten
``` bash
kubectl apply -f k8s/ -n proef
```

5. Stap 5: Controleren of alles draait
``` bash
kubectl get pods -n proef
kubectl get pvc -n proef
```
Wacht tot alle pods op `Running` staan en de claim `db-data` op `Bound`. Staan de pods van de applicatie even op `Error` of `CrashLoopBackOff`, dan was de database nog niet klaar. Kubernetes herstart ze vanzelf.

6. Stap 6: De applicatie openen

Surf naar http://storingen.localhost. Op http://storingen.localhost/health moet `"opslag":"PostgreSQL"` staan.

7. Stap 7: Opruimen
``` bash
kubectl delete namespace proef
```

## Wat ik gedaan heb

- **k8s/deployment.yaml**: een Deployment met 2 replicas van mijn applicatie. Het image komt van `ghcr.io/joranvanderjeught/storingsmelder:1.1` (publiek, met versienummer).
- **k8s/service.yaml**: een Service `storingsmelder` op poort 80, die het verkeer verdeelt over de pods op poort 8000.
- **k8s/db-deployment.yaml**: een Deployment met PostgreSQL 18, met `strategy: Recreate` zodat er nooit twee databaseservers tegelijk op dezelfde data draaien.
- **k8s/db-service.yaml**: een Service `db` op poort 5432. Via die naam vindt de applicatie de database.
- **k8s/configmap.yaml**: alles wat niet geheim is: de titel, de naam en gebruiker van de database en de hostnaam `db`.
- **k8s/secret.example.yaml**: het voorbeeld van het Secret, met een lege waarde. Het echte `k8s/secret.yaml` bevat alleen het wachtwoord.
- **DATABASE_URL** wordt in `deployment.yaml` opgebouwd uit de losse stukken. Zo komt alleen het wachtwoord uit het Secret en staat de rest leesbaar in de ConfigMap.
- **k8s/db-pvc.yaml**: een PersistentVolumeClaim `db-data` van 1Gi, gemount op `/var/lib/postgresql` (het pad voor PostgreSQL 18). Zo overleven de meldingen het verwijderen van de database-pod.
- **k8s/ingress.yaml**: een Ingress op de hostnaam `storingen.localhost`, via Traefik, naar de Service `storingsmelder` op poort 80.
- **bewijs/**: screenshots van de applicatie via de hostnaam, en van de meldingen voor en na het verwijderen van de database-pod.
