# Pipeline CI/CD — Projet DevOps (4SSA1)

Dépôt : `https://github.com/M0rw0n/4SSA1_MarwanAzaiez`
Jenkins : VM Vagrant Ubuntu 22.04 — **http://192.168.33.10:8080**

---

## 1. Ce qui a été mis en place

| Étape du sujet | Stage Jenkins | Commande Maven |
|---|---|---|
| Récupération du code (Git) | `Checkout Git` | `checkout scm` + `git log` |
| Nettoyage du projet | `Nettoyage` | `./mvnw clean` |
| Compilation du projet | `Compilation` | `./mvnw compile` |
| Tests unitaires | `Tests unitaires` | `./mvnw test` |
| Génération du JAR | `Package JAR` | `./mvnw package -DskipTests` |

Le pipeline est décrit dans le fichier **`Jenkinsfile`** (à la racine du dépôt).
Les commandes sont exécutées dans le sous-dossier `backend/` (projet Spring Boot / Maven).

À la fin du build :
- le JAR `backend/target/backend-1.0.0.jar` est **archivé** dans Jenkins ;
- le rapport de tests Surefire est publié dans l'onglet **Tests** du build.

> **Pourquoi `./mvnw` et pas `mvn` ?**
> Le dépôt contient le **Maven Wrapper** (`backend/mvnw`) qui télécharge Maven 3.9.x.
> C'est la version attendue par Spring Boot 4.1, alors que la VM n'a que Maven 3.6.3.
> Le pipeline fonctionne donc sans configuration supplémentaire des outils Jenkins.

### Tests unitaires sans MySQL

Le test `BackendApplicationTests` est un `@SpringBootTest` : il démarre tout le contexte
Spring, y compris la connexion MySQL. Pour que la CI ne dépende pas d'une base de données,
on ajoute :
- la dépendance **H2 (scope test)** dans `backend/pom.xml` ;
- `backend/src/test/resources/application.properties` qui remplace MySQL par H2 en mémoire.

Ces fichiers sont déjà ajoutés dans le dépôt local : il suffit de les *commit* et *push*.

---

## 2. Préparer la VM

```powershell
cd C:\Users\marwan\Vagrant\ubuntu
vagrant up          # démarre la VM (ou "vagrant reload" si déjà démarrée)
vagrant ssh         # connexion : utilisateur vagrant / mot de passe vagrant
```

Dans la VM :

```bash
sudo systemctl status jenkins     # doit afficher "active (running)"
sudo systemctl restart jenkins    # seulement si besoin
```

Outils déjà présents : Java 21, Maven 3.6.3, Git, Jenkins 2.580.
Jenkins écoute sur le port **8080** → depuis Windows : **http://192.168.33.10:8080**

---

## 3. Pousser le Jenkinsfile sur GitHub

Depuis `C:\Users\marwan\Projets\devops\4SSA1_MarwanAzaiez` :

```bash
git add Jenkinsfile backend/pom.xml backend/src/test/resources/application.properties
git update-index --chmod=+x backend/mvnw
git commit -m "CI: ajout du Jenkinsfile (clean, compile, test, package) + H2 pour les tests"
git push origin main
```

> `git update-index --chmod=+x backend/mvnw` rend le wrapper exécutable sous Linux.
> Sans cela, Jenkins échouerait avec `Permission denied` sur `./mvnw`.

---

## 4. Configurer les credentials Git dans Jenkins

Déjà fait pour le job existant, mais voici la procédure si besoin de la refaire :

1. GitHub → **Settings → Developer settings → Personal access tokens** → créer un token
   avec le scope `repo` (classic) ou `Contents: Read` (fine-grained).
2. Jenkins → **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**
   - Kind : **Username with password**
   - Username : `M0rw0n`
   - Password : le **token** GitHub (pas le mot de passe du compte)
   - ID : `github-marwan`
   - Description : `GitHub – Marwan`

---

## 5. Créer / vérifier le job Jenkins

Le job **`4SSA1_MarwanAzaiez`** (Multibranch Pipeline) existe déjà et pointe vers :

```
https://github.com/M0rw0n/4SSA1_MarwanAzaiez.git
```

Vérifications :

- **Branch Sources** : Git → URL du dépôt + credentials `github-marwan`
- **Build Configuration** : par `Jenkinsfile` (chemin : `Jenkinsfile`)
- **Scan Multibranch Pipeline Triggers** : périodique (ex. toutes les 5 min) si vous voulez
  que Jenkins détecte automatiquement les nouveaux commits.

Puis : **Scan Multibranch Pipeline Now**, ouvrir la branche `main`, cliquer sur
**Build Now** (ou **Open Blue Ocean** pour la vue graphique).

---

## 6. Vérifier le résultat

| Où | Quoi |
|---|---|
| Console du build | logs de chaque stage, `BUILD SUCCESS` |
| Onglet **Tests** | rapport Surefire (`BackendApplicationTests`) |
| **Build Artifacts** | `backend/target/backend-1.0.0.jar` |
| Blue Ocean | vue visuelle des 5 étapes |

---

## 7. Dépannage rapide

| Erreur | Cause / solution |
|---|---|
| `Permission denied: ./mvnw` | `git update-index --chmod=+x backend/mvnw` puis commit |
| `release version 17 not supported` | Java trop ancien sur l'agent : `java -version` doit être ≥ 17 |
| `Communications link failure` / MySQL | tests lancés sans H2 : vérifier `backend/src/test/resources/application.properties` et la dépendance H2 |
| `Could not resolve dependencies` | pas d'accès Internet dans la VM : `ping repo.maven.apache.org` |
| `Authentication failed` au checkout | credentials Jenkins invalides / token GitHub expiré |
| Jenkins inaccessible depuis Windows | `vagrant reload`, vérifier `http://192.168.33.10:8080`, pare-feu Windows |

---

## 8. Étape suivante (CD)

Une fois la CI validée, on pourra ajouter au `Jenkinsfile` :
- un stage **`Docker Build`** (`docker build -t backend:${BUILD_NUMBER} backend/`) ;
- la publication de l'image vers un registre (Docker Hub / Nexus) ;
- un stage **`Deploy`** via Docker Compose ou Kubernetes (Minikube déjà installé dans la VM).
