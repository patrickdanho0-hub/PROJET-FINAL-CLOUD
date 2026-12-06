# TP 3 · Séance 4 — Application multi-services avec Docker Compose

**API (Flask) + PostgreSQL + stockage objet MinIO**


|               |                                                                                 |
| ------------- | ------------------------------------------------------------------------------- |
| Cours         | Introduction au Cloud Computing · L3 SI — RIST & BDGL                           |
| Etudiant      | DANHO AKRE PRINCE PATRICK-JUNIOR                                                |
| Environnement | Windows (PowerShell) + VM `ubuntu-srv` sous VirtualBox, Docker + Docker Compose |




## Partie 0 — Préparer la VM

**Objectif :** donner 3 Go de RAM à la VM, ouvrir les redirections de ports (console MinIO 9001, API 5000), se connecter en SSH, nettoyer les conteneurs du TP 2 et récupérer les images. `[00:00 – 02:35]`

### 0.1 Configuration de la VM (PowerShell, hôte) `[00:05 – 01:25]`

```powershell
PS C:\Windows\system32> $env:Path += ";C:\Program Files\Oracle\VirtualBox"
PS C:\Windows\system32> VBoxManage start ubuntu-srv
VBoxManage.exe: error: Invalid command 'start'          # suivi de l'aide de VBoxManage : la bonne commande est startvm

PS C:\Windows\system32> VBoxManage startvm ubuntu-srv
Waiting for VM "ubuntu-srv" to power on...
VM "ubuntu-srv" has been successfully started.

PS C:\Windows\system32> VBoxManage controlvm ubuntu-srv acpipowerbutton    # arrêt propre avant de changer la RAM
PS C:\Windows\system32> VBoxManage modifyvm ubuntu-srv --memory 3072
PS C:\Windows\system32> VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
PS C:\Windows\system32> VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage.exe: error: A NAT rule of this name already exists
VBoxManage.exe: error: Details: code E_INVALIDARG (0x80070057), component NATEngineWrap, interface INATEngine, callee IUnknown
```

- La première commande échoue par une faute de frappe sur le sous-commande (`start` au lieu de `startvm`) : VBoxManage affiche toute son aide.
- L'erreur sur la règle `api` est **attendue** : la redirection du port 5000 existe déjà depuis le TP 2 (le sujet dit de l'ignorer). La règle `minio` (9001) a bien été ajoutée.



### 0.2 Démarrage et connexion SSH `[01:00 – 01:30]`

```powershell
PS C:\Windows\system32> VBoxManage startvm ubuntu-srv --type headless
Waiting for VM "ubuntu-srv" to power on...
VM "ubuntu-srv" has been successfully started.

PS C:\Windows\system32> ssh -p 2222 etudiant@127.0.0.1
kex_exchange_identification: read: Connection reset
Connection reset by 127.0.0.1 port 2222
```

Le premier essai est refusé : la VM démarre encore et le service SSH n'est pas prêt. Au second essai, la connexion fonctionne et la bannière Ubuntu s'affiche (usage disque 64,4 %, mémoire 18 %, adresse `10.0.2.15` sur `enp0s3`).

### 0.3 Nettoyage et récupération des images (VM) `[01:30 – 02:40]`

```bash
etudiant@ubuntu-srv:~$ docker rm -f $(docker ps -aq) 2>/dev/null
bde264b87ea0
2b9f4e1a28c7
…                       # 12 identifiants affichés : les conteneurs du TP 2 sont supprimés

etudiant@ubuntu-srv:~$ mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3

etudiant@ubuntu-srv:~/tp3$ docker pull postgres:17
17: Pulling from library/postgres
…: Pull complete            # une douzaine de couches
Digest: sha256:223efeb1…
Status: Downloaded newer image for postgres:17
docker.io/library/postgres:17

etudiant@ubuntu-srv:~/tp3$ docker pull cgr.dev/chainguard/minio:latest
latest: Pulling from chainguard/minio
…: Pull complete            # 11 couches
Digest: sha256:548147b5…
Status: Downloaded newer image for cgr.dev/chainguard/minio:latest
cgr.dev/chainguard/minio:latest
```

**Résultat :** VM à 3 Go de RAM, ports 5000 et 9001 redirigés, dossier `~/tp3` prêt, deux images locales (PostgreSQL 17 et MinIO de Chainguard).

---



## Partie 1 — Décrire et lancer l'application

**Objectif :** écrire le fichier Compose des trois services, le valider, lancer l'application et observer réseau et résolution de noms. `[02:40 – 05:40]`

### 1.1 Le fichier Compose

Le fichier a été préparé sur Windows puis envoyé dans la VM par `scp` (variante du `cat <<EOF` du sujet) `[02:45 – 03:05]` :

```powershell
PS C:\Windows\system32> scp -P 2222 -r C:\Users\DELL\tp3 etudiant@127.0.0.1:~/tp3/
.dockerignore        100%    29    …
app.py               100%  3366    …
Dockerfile           100%   156    …
requirements.txt     100%    51    …
docker-compose.yml   100%  1036    …
```

Contenu vérifié dans la VM avec `cat` `[03:20]`  

```bash
etudiant@ubuntu-srv:~/tp3$ cat docker-compose.yml
services:
  api:
    build: ./api
    ports: ["5000:5000"]
    environment:
      BINOME: "DANHO PATRICK"
      DATABASE_URL: postgresql://app:app_mdp@db:5432/app
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: tp3admin
      S3_SECRET_KEY: tp3-secret-123
      S3_BUCKET: fichiers
    depends_on:
      db:
        condition: service_healthy
      minio:
        condition: service_started

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app_mdp
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  minio:
    image: cgr.dev/chainguard/minio:latest
    user: "0:0"
    command: ["server", "/data", "--console-address", ":9001"]
    environment:
      MINIO_ROOT_USER: tp3admin
      MINIO_ROOT_PASSWORD: tp3-secret-123
    ports: ["9001:9001"]
    volumes:
      - minio-data:/data

volumes:
  db-data:
  minio-data:
```



### 1.2 Validation, construction et démarrage `[03:30 – 04:55]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose config -q
etudiant@ubuntu-srv:~/tp3$                      # aucun message : fichier valide

etudiant@ubuntu-srv:~/tp3$ docker compose up -d --build
[+] Building 58.3s (13/13) FINISHED
 => [internal] load metadata for docker.io/library/python:3.12-slim
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt     # flask, psycopg, boto3 installés
 …
[+] Running 6/6
 ✔ Network tp3_default       Created
 ✔ Volume tp3_db-data        Created
 ✔ Volume tp3_minio-data     Created
 ✔ Container tp3-minio-1     Started
 ✔ Container tp3-db-1        Healthy
 ✔ Container tp3-api-1       Started
```

*(sortie condensée : pendant la construction, Compose affiche les lignes « Creating » puis « Started »)*

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose ps
NAME          IMAGE                             COMMAND                  SERVICE   CREATED          STATUS                    PORTS
tp3-api-1     tp3-api                           "python app.py"          api       28 seconds ago   Up 14 seconds             0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp
tp3-db-1      postgres:17                       "docker-entrypoint.s…"   db        29 seconds ago   Up 27 seconds (healthy)   5432/tcp
tp3-minio-1   cgr.dev/chainguard/minio:latest   "/usr/bin/minio serv…"   minio     29 seconds ago   Up 27 seconds             0.0.0.0:9001->9001/tcp, [::]:9001->9001/tcp

etudiant@ubuntu-srv:~/tp3$ docker compose logs --tail 5 minio
API: http://172.18.0.3:9000  http://127.0.0.1:9000
WebUI: http://172.18.0.3:9001 http://127.0.0.1:9001
Docs: https://docs.min.io

etudiant@ubuntu-srv:~/tp3$ curl -s http://localhost:5000
{"binome":"DANHO PATRICK","message":"API fil rouge","version":"2.0"}
```

**Constat :** les trois services tournent ; seul `db` affiche `(healthy)` (c'est le seul à avoir un healthcheck) ; la base n'a aucun port publié côté hôte, l'API (5000) et la console MinIO (9001) oui.

### 1.3 Réseau créé par Compose et résolution de noms `[04:50 – 05:30]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker network ls | grep tp3
1cd9d7729735   tp3_default   bridge   local

etudiant@ubuntu-srv:~/tp3$ docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
tp3-db-1 172.18.0.2/16
tp3-api-1 172.18.0.4/16
tp3-minio-1 172.18.0.3/16

etudiant@ubuntu-srv:~/tp3$ docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
172.18.0.2 172.18.0.3

etudiant@ubuntu-srv:~/tp3$ nc -zv localhost 5432
nc: connect to localhost (127.0.0.1) port 5432 (tcp) failed: Connection refused
```



### 1.4 Connexion à la base `[05:25 – 05:30]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT version();"
                                                    version
----------------------------------------------------------------------------------------------------------
 PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
(1 row)
```



### Réponses aux questions de la partie 1

**Q1. Noms des conteneurs et origine du préfixe** `tp3`**.**
Les conteneurs sont `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Le nom suit le modèle `<projet>-<service>-<numéro>`. Le préfixe `tp3` est le **nom du projet Compose**, qui est par défaut le nom du dossier où se trouve le `docker-compose.yml` (`~/tp3`). Il peut être changé avec `-p`, la variable `COMPOSE_PROJECT_NAME` ou la clé `name:`. Le réseau (`tp3_default`) et les volumes (`tp3_db-data`, `tp3_minio-data`) portent le même préfixe.

**Q2. Adresses IP et résolution de** `db`**.**
Sur le réseau `tp3_default` (`172.18.0.0/16`) : `db` = 172.18.0.2, `minio` = 172.18.0.3, `api` = 172.18.0.4. Depuis l'API, le nom `db` se résout en **172.18.0.2** : Docker fournit un DNS interne qui associe chaque nom de service à l'IP de son conteneur. C'est pourquoi les URL de l'application utilisent `@db:5432` et `http://minio:9000` plutôt que des adresses IP, qui changent à chaque recréation.

**Q3. Le port 5432 est-il joignable depuis la VM ?**
Non : `Connection refused`. Le service `db` n'a **pas de section** `ports:` ; le 5432 reste interne au réseau Compose et n'est pas publié sur la VM. C'est un bon choix de sécurité : une base de données ne doit pas être exposée, seuls les services qui en ont besoin (ici l'API) peuvent l'atteindre. Dans le cloud, c'est l'équivalent d'un **sous-réseau privé** : la base n'a pas d'adresse publique et n'est joignable que depuis le sous-réseau applicatif (règles de groupes de sécurité), tandis que seul le point d'entrée (API, ici sur le 5000) est dans la zone publique.

**Q4. Rôle du healthcheck et de** `service_healthy`**.**
Le healthcheck lance `pg_isready` toutes les 5 s pour savoir si PostgreSQL **accepte réellement des connexions**. Avec `condition: service_healthy`, Compose ne démarre l'API qu'une fois la base déclarée saine. Sans cela, « conteneur démarré » ne signifie pas « base prête » : l'API pourrait tenter de se connecter trop tôt, échouer (connexion refusée) et s'arrêter ou planter au démarrage — c'est une condition de course. Pour MinIO, la condition n'est que `service_started` (pas de healthcheck) : c'est pour cela que l'API a en plus sa boucle d'attente `initialiser()` (voir partie 3, Q4).

---



## Partie 2 — Vérifier la persistance

**Objectif :** montrer que les données survivent à `docker compose down` (volumes conservés) mais pas à `down -v`. `[05:30 – 08:00]`

### 2.1 Créer et lire une table de test `[05:30 – 06:35]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
CREATE TABLE
INSERT 0 1

etudiant@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
     msg
-------------
 bonjour TP3
(1 row)
```



### 2.2 `docker compose down` (sans `-v`) puis relance `[06:35 – 07:20]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose down
[+] Running 4/4
 ✔ Container tp3-api-1     Removed
 ✔ Container tp3-db-1      Removed
 ✔ Container tp3-minio-1   Removed
 ✔ Network tp3_default     Removed

etudiant@ubuntu-srv:~/tp3$ docker compose ps -a
NAME   IMAGE   COMMAND   SERVICE   CREATED   STATUS   PORTS            # vide : plus aucun conteneur

etudiant@ubuntu-srv:~/tp3$ docker compose volume ls | grep tp3
unknown docker command: "compose volume"                              # faute de frappe : c'est « docker volume ls »

etudiant@ubuntu-srv:~/tp3$ docker volume ls | grep tp3
local     tp3_db-data
local     tp3_minio-data

etudiant@ubuntu-srv:~/tp3$ docker compose up -d
[+] Running 4/4
 ✔ Network tp3_default     Created
 ✔ Container tp3-db-1      Healthy
 ✔ Container tp3-minio-1   Started
 ✔ Container tp3-api-1     Started

etudiant@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
     msg
-------------
 bonjour TP3
(1 row)
```



### 2.3 Où est rangé le volume et quelle place il occupe `[07:20 – 07:35]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
/var/lib/docker/volumes/tp3_db-data/_data

etudiant@ubuntu-srv:~/tp3$ sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
[sudo] password for etudiant:
47M     /var/lib/docker/volumes/tp3_db-data/_data

etudiant@ubuntu-srv:~/tp3$ docker system df -v | grep tp3
tp3-api   latest   …   17 minutes ago   272MB   …                       # image de l'API
…  tp3-api-1 / tp3-db-1 / tp3-minio-1   (conteneurs, ~28 kB chacun)
minio-data   1   23.82kB
db-data      1   48.49MB
```



### 2.4 `docker compose down -v` : les données disparaissent `[07:35 – 08:00]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose down -v
[+] Running 6/6
 ✔ Container tp3-api-1       Removed
 ✔ Container tp3-minio-1     Removed
 ✔ Container tp3-db-1        Removed
 ✔ Volume tp3_db-data        Removed
 ✔ Volume tp3_minio-data     Removed
 ✔ Network tp3_default       Removed

etudiant@ubuntu-srv:~/tp3$ docker compose up -d
[+] Running 6/6   # réseau, 2 volumes recréés, 3 conteneurs démarrés

etudiant@ubuntu-srv:~/tp3$ docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
ERROR:  relation "test" does not exist
LINE 1: SELECT * FROM test;
                      ^
```



### Réponses aux questions de la partie 2

**Q1. Tableau récapitulatif.**


| Commande                 | Conteneurs | Réseau `tp3_default` | Volumes                                         | Ligne « bonjour TP3 »                         |
| ------------------------ | ---------- | -------------------- | ----------------------------------------------- | --------------------------------------------- |
| `docker compose down`    | supprimés  | supprimé             | **conservés** (`tp3_db-data`, `tp3_minio-data`) | **conservée** (relue après `up -d`)           |
| `docker compose down -v` | supprimés  | supprimé             | **supprimés**                                   | **perdue** (`relation "test" does not exist`) |


Les conteneurs sont jetables ; ce sont les volumes qui portent l'état.

**Q2. Où sont les données de PostgreSQL ? Équivalent cloud ?**
Physiquement dans le dossier `/var/lib/docker/volumes/tp3_db-data/_data` **sur le disque de la VM** (environ 47 Mo). Dans le conteneur, ce dossier est monté sur `/var/lib/postgresql/data`. L'équivalent cloud d'un volume attaché à un serveur est le **stockage bloc** : Amazon EBS, Azure Managed Disk, Google Persistent Disk — un disque indépendant de l'instance, que l'on attache à une machine.

**Q3. Pourquoi ne jamais lancer** `down -v` **en production sans sauvegarde ?**
Parce que la suppression des volumes est **définitive et immédiate** : toutes les données (base, objets MinIO) sont détruites, et comme le volume est l'unique copie, rien ne permet de les récupérer. Une seule option oubliée dans la commande suffit à causer une perte irréversible ; en production il faut une sauvegarde testée (snapshot, dump) avant toute opération destructrice.

---



## Partie 3 — Brancher l'API sur la base et le stockage

**Objectif :** une API v2.0 qui garde le **fichier** dans le bucket MinIO et sa **description** dans PostgreSQL. `[08:00 – 10:05]` puis démonstration dans le navigateur `[12:45 – 14:35]`

### 3.1 Dépendances et code `[08:00 – 08:20]`

Le contenu de `api/requirements.txt` et `api/app.py` est affiché avec `cat` (conforme au sujet) :

```bash
etudiant@ubuntu-srv:~/tp3/api$ cat requirements.txt
flask>=3,<4
psycopg[binary]>=3.2,<4
boto3>=1.34,<2
```

`app.py` expose `GET /`, `GET /sante`, `POST /fichiers`, `GET /fichiers`, `GET /fichiers/<id>` et contient la fonction `initialiser()` (création de la table `fichiers` et du bucket).

### 3.2 Reconstruction de l'API seule `[08:25 – 09:20]`

Une première tentative lancée **depuis le mauvais dossier** échoue (deux fois) :

```bash
etudiant@ubuntu-srv:~/tp3/api$ docker compose up -d --build api
no configuration file provided: not found
```

Correction : remonter dans le dossier qui contient `docker-compose.yml`.

```bash
etudiant@ubuntu-srv:~$ cd tp3/ && ls
api  docker-compose.yml

etudiant@ubuntu-srv:~/tp3$ docker compose up -d --build api
[+] Building 10.5s (13/13) FINISHED
[+] Running 4/4
 ✔ Container tp3-db-1      Running
 ✔ Container tp3-minio-1   Running
 ✔ Container tp3-api-1     Started
```

*(*`Recreate` *puis* `Started` *pour l'API : seul ce service est reconstruit)*

### 3.3 Vérifier que l'API voit la base et le stockage `[09:20 – 09:40]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose logs api | head -n 5
api-1  | Base et stockage prêts
api-1  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
api-1  |  * Running on all addresses (0.0.0.0)
api-1  |  * Running on http://127.0.0.1:5000
api-1  |  * Running on http://172.18.0.4:5000

etudiant@ubuntu-srv:~/tp3$ curl -s http://localhost:5000
{"binome":"DANHO PATRICK","message":"API fil rouge","version":"2.0"}

etudiant@ubuntu-srv:~/tp3$ curl -s http://localhost:5000/sante
{"base":"ok","stockage":"ok"}
```



### 3.4 Dépôt, liste et lecture de fichiers `[09:35 – 10:05]`

```bash
etudiant@ubuntu-srv:~/tp3$ echo "Relevé de notes fictif" > releve.txt

etudiant@ubuntu-srv:~/tp3$ curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
{"cle":"58d09dae…-releve.txt","id":3,"nom":"releve.txt","taille":24}

etudiant@ubuntu-srv:~/tp3$ curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
{"cle":"cb6ff7fa…-hostname","id":4,"nom":"hostname","taille":11}

etudiant@ubuntu-srv:~/tp3$ curl -s http://localhost:5000/fichiers
[{"cle":"6a360545…-releve.txt","depose_le":"2026-11-23T00:11:58.331113","id":1,"nom":"releve.txt","taille":24},
 {"cle":"22491754…-hostname","depose_le":"2026-11-23T00:12:12.077279","id":2,"nom":"hostname","taille":11},
 {"cle":"58d09dae…-releve.txt","depose_le":"2026-11-23T00:36:43.490013","id":3,"nom":"releve.txt","taille":24},
 {"cle":"cb6ff7fa…-hostname","depose_le":"2026-11-23T00:36:56.961367","id":4,"nom":"hostname","taille":11}]

etudiant@ubuntu-srv:~/tp3$ curl -s http://localhost:5000/fichiers/1
Relevé de notes fictif

etudiant@ubuntu-srv:~/tp3$ curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers      # erreur volontaire
{"erreur":"champ 'fichier' manquant"}
```

> **Remarque.** Les premiers dépôts reçoivent les `id` 3 et 4 (et non 1 et 2) parce que la table contenait déjà deux lignes issues d'un essai précédent (déposées le 23/11 à 00:11 et 00:12). Cela ne change rien au fonctionnement ; l'`id` est un compteur `SERIAL`.



### 3.5 Démonstration dans le navigateur de l'hôte (Chrome) `[12:45 – 14:00]`

Le navigateur de l'hôte (grâce à la redirection de port 5000) affiche :

- `http://localhost:5000/` → `{"binome":"DANHO PATRICK","message":"API fil rouge","version":"2.0"}`
- `http://localhost:5000/sante` → `{"base":"ok","stockage":"ok"}`
- `http://localhost:5000/fichiers` → la liste JSON des fichiers (6 entrées après les nouveaux dépôts ci-dessous).

Dans le terminal, deux nouveaux dépôts `[13:45 – 14:20]` :

```bash
etudiant@ubuntu-srv:~/tp3/api$ curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
{"cle":"b00dcb33…-releve.txt","id":5,"nom":"releve.txt","taille":24}
etudiant@ubuntu-srv:~/tp3/api$ curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
{"cle":"47435a12…-hostname","id":6,"nom":"hostname","taille":11}
```



### 3.6 Contrôle côté PostgreSQL `[14:20 – 14:40]`

```bash
etudiant@ubuntu-srv:~/tp3/api$ docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
 id |    nom     |                  cle                  | taille
----+------------+---------------------------------------+--------
  1 | releve.txt | 6a360545…-releve.txt                  |     24
  2 | hostname   | 22491754…-hostname                    |     11
  3 | releve.txt | 58d09dae…-releve.txt                  |     24
  4 | hostname   | cb6ff7fa…-hostname                    |     11
  5 | releve.txt | b00dcb33…-releve.txt                  |     24
  6 | hostname   | 47435a12…-hostname                    |     11
(6 rows)
```

> **Non filmés :** (a) la vérification des objets dans la console MinIO (bucket `fichiers`) ; (b) le dépôt d'une photo depuis Windows avec `curl.exe -F "fichier=@C:\Users\$env:USERNAME\Pictures\photo.jpg" http://127.0.0.1:5000/fichiers`, puis l'affichage de `http://127.0.0.1:5000/fichiers/<id>` dans le navigateur. Le barème attend la preuve de ces deux étapes si elles sont réalisées : ajoutez les captures.



### Réponses aux questions de la partie 3

**Q1. Pourquoi un** `uuid4` **devant le nom du fichier ?**
Dans un stockage objet, la **clé identifie l'objet** : écrire deux fois la même clé remplace le contenu. Avec `uuid4().hex` en préfixe, chaque dépôt obtient une clé unique (`<32 caractères aléatoires>-photo.jpg`). Si deux étudiants déposaient chacun `photo.jpg` sans préfixe, le second **écraserait** le premier. Le nom d'origine n'est pas perdu : il est conservé dans la colonne `nom` de PostgreSQL.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO pour un même fichier ?**
PostgreSQL contient les **métadonnées** : `id`, `nom`, `cle`, `taille`, `depose_le`. MinIO contient le **contenu binaire** du fichier (l'objet), retrouvé grâce à la clé. Il ne faut pas stocker le fichier dans la base : les gros objets alourdissent la base, ses sauvegardes et ses réplicas, dégradent les performances et coûtent cher (disque bloc). Le stockage objet est conçu pour cela : peu coûteux, très scalable, accessible en HTTP, avec versionnage et règles de cycle de vie.

**Q3. Que changer pour utiliser Amazon S3 au lieu de MinIO ?**
*Dans le code :* presque rien, c'est l'intérêt de l'API S3. Le client est créé avec `boto3.client("s3", endpoint_url=os.environ["S3_ENDPOINT"], aws_access_key_id=…, aws_secret_access_key=…, region_name="us-east-1")`. Pour AWS, on retire `endpoint_url` (ou on le règle sur l'endpoint régional) et on met la vraie région dans `region_name`. Les clés peuvent même disparaître au profit d'un rôle IAM. *Dans Compose :* on supprime le service `minio` (et son volume `minio-data` et la ligne `depends_on`), et on règle `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` et `S3_BUCKET` sur les valeurs AWS (le nom de bucket doit être unique mondialement). De la même manière, `DATABASE_URL` pointera vers la base managée et le service `db` disparaîtra.

**Q4. Pourquoi** `initialiser()` **attend-elle la base et le stockage, malgré** `depends_on` **?**
`depends_on` ne garantit l'ordre qu'**au démarrage** et, pour MinIO, `service_started` signifie seulement que le processus est lancé, pas que l'API S3 répond (il faut quelques secondes). De plus, une dépendance peut redémarrer ou être indisponible plus tard, et dans le cloud (ECS, Kubernetes…) l'ordre de démarrage n'est pas garanti. La boucle de 30 tentatives (une toutes les 2 s) rend l'application **robuste** : elle réessaie jusqu'à ce que base et stockage soient prêts avant de créer la table et le bucket.

---



## Partie 4 — Sortir les secrets et nettoyer

**Objectif :** retirer les mots de passe du `docker-compose.yml` (versionné) et les mettre dans un `.env` ignoré par Git. `[10:05 – 12:40]`

### 4.1 Création du `.env` et exclusion de Git `[10:05 – 11:05]`

 la première tentative a eu lieu dans le **mauvais dossier** (le dossier personnel `~`), comme le montre un `ls -la` qui affiche `.env` (61 octets) et `.gitignore` (5 octets) à côté de `.bash_history`, `.profile`, etc. Le fichier `.env` est supprimé, puis la manipulation est refaite dans `~/tp3` :

```bash
etudiant@ubuntu-srv:~$ rm .env
etudiant@ubuntu-srv:~$ cd tp3/
etudiant@ubuntu-srv:~/tp3$ cat > .env <<'EOF'
> POSTGRES_PASSWORD=app_mdp
> MINIO_ROOT_PASSWORD=tp3-secret-123
> EOF
etudiant@ubuntu-srv:~/tp3$ chmod 600 .env
etudiant@ubuntu-srv:~/tp3$ echo ".env" >> .gitignore
etudiant@ubuntu-srv:~/tp3$ ls -la
-rw------- 1 etudiant etudiant   61 Nov 23 16:22 .env
-rw-rw-r-- 1 etudiant etudiant    5 Nov 23 16:24 .gitignore
drwxrwxr-x 2 etudiant etudiant 4096 Nov 23 00:11 api
-rw-rw-r-- 1 etudiant etudiant 1030 Nov 22 23:35 docker-compose.yml
-rw-rw-r-- 1 etudiant etudiant   24 Nov 23 09:36 releve.txt
```

Les tailles (61 et 5 octets) correspondent exactement au contenu attendu, et les droits `-rw-------` montrent que `chmod 600` a bien été appliqué.

### 4.2 Remplacement des mots de passe dans `docker-compose.yml` `[11:05 – 12:10]`

L'édition se fait avec `nano docker-compose.yml`. Puis les vérifications `[12:00 – 12:10]` :

```bash
etudiant@ubuntu-srv:~/tp3$ grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
7:      DATABASE_URL: postgresql://app:app_mdp@db:5432/app
10:      S3_SECRET_KEY: tp3-secret-123
22:      POSTGRES_PASSWORD: POSTGRES_PASSWORD
38:      MINIO_ROOT_PASSWORD: MINIO_ROOT_PASSWORD

etudiant@ubuntu-srv:~/tp3$ docker compose config | grep -n 'PASSWORD\|SECRET'
20:      S3_SECRET_KEY: tp3-secret-123
31:      POSTGRES_PASSWORD: POSTGRES_PASSWORD
…:      MINIO_ROOT_PASSWORD: MINIO_ROOT_PASSWORD
```

**Ce que ces sorties montrent — à traiter honnêtement :** la substitution n'est pas terminée.

1. Aux lignes 22 et 38, la valeur est `POSTGRES_PASSWORD` / `MINIO_ROOT_PASSWORD` **sans** la syntaxe `${…}` : Compose ne les remplace pas par le contenu du `.env`, il prend ces textes littéralement comme mots de passe.
2. Les lignes 7 (`DATABASE_URL`) et 10 (`S3_SECRET_KEY`) contiennent **encore** `app_mdp` et `tp3-secret-123` : le sujet demande de remplacer chaque secret **à deux endroits**.



### 4.3 Relance et résultat observé `[12:15 – 12:35]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose up -d && curl -s http://localhost:5000/sante
 ✔ Container tp3-db-1      Healthy
 ✔ Container tp3-minio-1   Started
 ✔ Container tp3-api-1     Started
<!doctype html>
<html lang=en>
<title>500 Internal Server Error</title>
<h1>Internal Server Error</h1>
<p>The server encountered an internal error and was unable to complete your request. Either the server is overloaded or there is an error in the application.</p>
```

L'API répond **500** sur `/sante` : elle ne parvient plus à joindre la base et/ou le stockage. La cause la plus probable est le point 1-2 ci-dessus : MinIO a redémarré avec le mot de passe littéral `MINIO_ROOT_PASSWORD`, alors que l'API présente toujours `tp3-secret-123`. *(Hypothèse : la vidéo ne montre pas* `docker compose logs api minio` *; lancez cette commande pour la confirmer.)*

### 4.4 Correction à appliquer (non filmée)

```bash
# 1. Remplacer TOUS les secrets par une référence ${VARIABLE} (4 endroits en tout)
etudiant@ubuntu-srv:~/tp3$ sed -i 's/app_mdp/${POSTGRES_PASSWORD}/g; s/tp3-secret-123/${MINIO_ROOT_PASSWORD}/g' docker-compose.yml

# 2. Vérifier : le fichier ne doit plus contenir de secret en clair, et config doit montrer les vraies valeurs
etudiant@ubuntu-srv:~/tp3$ grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
7:      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
10:      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
22:      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
38:      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
etudiant@ubuntu-srv:~/tp3$ docker compose config | grep -n 'PASSWORD\|SECRET'      # affiche app_mdp et tp3-secret-123

# 3. Relancer et attendre quelques secondes avant de tester
etudiant@ubuntu-srv:~/tp3$ docker compose up -d && sleep 10 && curl -s http://localhost:5000/sante
{"base":"ok","stockage":"ok"}
```

Les valeurs du `.env` restent **identiques** à celles d'avant, comme le demande le sujet : PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la création du volume. *(Les lignes ci-dessus sont la sortie attendue, pas une sortie filmée.)*

### 4.5 Arrêt en gardant les volumes `[12:30 et 14:45]`

```bash
etudiant@ubuntu-srv:~/tp3$ docker compose down
[+] Running 4/4
 ✔ Container tp3-api-1     Removed
 ✔ Container tp3-db-1      Removed
 ✔ Container tp3-minio-1   Removed
 ✔ Network tp3_default     Removed

etudiant@ubuntu-srv:~/tp3$ docker volume ls | grep tp3
local     tp3_db-data
local     tp3_minio-data
```

Les deux volumes sont conservés pour la séance 6.

### Réponses aux questions de la partie 4

**Q1. Que montre** `docker compose config` **à la place de** `${POSTGRES_PASSWORD}` **? Le secret a-t-il disparu de la machine ?**
`docker compose config` affiche le fichier **après substitution** : on y lit la valeur réelle (`app_mdp`) à la place de `${POSTGRES_PASSWORD}`. Le secret n'a pas disparu de la machine : il est toujours dans `.env`, dans les variables d'environnement des conteneurs (`docker inspect`, `env`) et dans la sortie de `config`. Il a seulement disparu du **dépôt Git**, ce qui est le but (fichier `.env` ignoré, droits 600). Ce n'est donc pas un coffre-fort, juste une séparation code / configuration.

**Q2. Deux solutions plus sûres qu'un** `.env` **dans le cloud.**
(1) Un **gestionnaire de secrets managé** : AWS Secrets Manager (ou Parameter Store), Azure Key Vault, Google Secret Manager — secrets chiffrés, accès contrôlé et audité, rotation automatique. (2) Une **identité managée / rôle IAM** attribué au service : l'application obtient des droits temporaires sur S3 ou la base sans aucun mot de passe stocké. En complément, les Docker/Kubernetes Secrets pour injecter les valeurs au démarrage.

---



## Synthèse


| Partie                    | Objectif                                | État d'après la vidéo                                                                                                   |
| ------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 0 — VM préparée           | RAM 3 Go, redirections, SSH, images     | ✅ Réalisé (une faute de commande `start`, erreur attendue sur la règle `api`)                                           |
| 1 — Application lancée    | 3 services, réseau, DNS, `psql`         | ✅ Réalisé — console MinIO non filmée                                                                                    |
| 2 — Persistance           | `down` / `down -v`, volumes             | ✅ Réalisé et démontré                                                                                                   |
| 3 — API + base + stockage | dépôt, liste, lecture, erreur 400, base | ✅ Réalisé — photo Windows et console MinIO non filmées                                                                  |
| 4 — Secrets et nettoyage  | `.env`, `.gitignore`, `down` sans `-v`  | ⚠️ `.env` et `.gitignore` corrects, mais remplacement incomplet dans le Compose (voir 4.2–4.4) ; volumes bien conservés |




## Difficultés rencontrées et enseignements


| Problème                                         | Cause                                                                                            | Solution                                   |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| `Invalid command 'start'`                        | VBoxManage utilise `startvm`                                                                     | Utiliser `VBoxManage startvm ubuntu-srv`   |
| `A NAT rule of this name already exists`         | Redirection `api` déjà créée au TP 2                                                             | Ignorer (attendu)                          |
| `kex_exchange_identification … Connection reset` | VM encore en démarrage                                                                           | Attendre quelques secondes, relancer `ssh` |
| `unknown docker command: "compose volume"`       | `volume` n'est pas une sous-commande de `compose`                                                | `docker volume ls`                         |
| `no configuration file provided: not found`      | Commande lancée hors du dossier du `docker-compose.yml`                                          | `cd ~/tp3` avant `docker compose …`        |
| `.env` créé dans `~`                             | Mauvais répertoire courant                                                                       | Supprimé puis recréé dans `~/tp3`          |
| `no such service: build`                         | Faute de frappe : `up -d build` au lieu de `up -d --build`                                       | Ajouter les deux tirets                    |
| `/sante` renvoie 500 en fin de partie 4          | Secrets remplacés de façon incomplète (pas de `${…}`, `DATABASE_URL` et `S3_SECRET_KEY` oubliés) | Voir 4.4                                   |




## Livrables à déposer sur le dépôt Git

- `TP3.md` (ce fichier) avec les captures aux repères indiqués ci-dessus
- `docker-compose.yml` (version corrigée, avec `${…}`)
- `.gitignore` (contenant `.env`)
- dossier `api/` (`Dockerfile`, `app.py`, `requirements.txt`)
- **sans** le fichier `.env`



## Captures d'écran à extraire de la vidéo


| Repère        | Contenu                                              | Partie |
| ------------- | ---------------------------------------------------- | ------ |
| 00:15 – 01:25 | Commandes VBoxManage, erreur NAT attendue            | 0      |
| 03:20         | `cat docker-compose.yml`                             | 1.1    |
| 04:25         | `docker compose ps` (trois services, `db` healthy)   | 1.2    |
| 05:10         | `network inspect`, `gethostbyname`, `nc` refusé      | 1.3    |
| 06:35 – 07:20 | `down`, volumes conservés, ligne relue               | 2      |
| 07:50         | `down -v` puis `relation "test" does not exist`      | 2      |
| 09:30         | `/sante` → `{"base":"ok","stockage":"ok"}`           | 3      |
| 10:00         | dépôts `curl -F`, liste, lecture, erreur 400         | 3      |
| 13:45 – 14:00 | pages JSON dans Chrome                               | 3      |
| 14:30         | `SELECT … FROM fichiers` (6 lignes)                  | 3      |
| 11:00         | `ls -la` : `.env` en `-rw-------`, `.gitignore`      | 4      |
| 12:05         | `grep`/`config` (montrent le remplacement incomplet) | 4      |
| 14:45         | `docker volume ls` : volumes conservés               | 4      |


