# TP 33 : Déploiement d'une application Spring Boot sur Kubernetes

## 📋 Description du Projet

Ce projet démontre le déploiement d'une application Spring Boot sur Kubernetes. Il s'agit d'une application REST simple qui illustre les meilleures pratiques de containerisation avec Docker et d'orchestration avec Kubernetes.

L'application expose une API REST qui retourne un message configurable via Kubernetes ConfigMap, permettant ainsi de démontrer la gestion de configuration dans un environnement cloud-native.

## 🛠 Technologies Utilisées

- **Java 17** - Langage de programmation
- **Spring Boot 4.0.1** - Framework d'application
- **Maven** - Gestionnaire de dépendances et build
- **Docker** - Containerisation
- **Kubernetes** - Orchestration de conteneurs
- **Eclipse Temurin JDK** - Distribution OpenJDK pour l'image Docker

## 📁 Structure du Projet

```
TP-33-Deploiement-application-Spring-Boot-sur-Kubernetes/
├── src/
│   ├── main/
│   │   ├── java/com/example/demok8s/
│   │   │   ├── DemoK8sApplication.java      # Classe principale Spring Boot
│   │   │   └── api/
│   │   │       └── HelloController.java     # Contrôleur REST API
│   │   └── resources/
│   │       └── application.properties       # Configuration Spring Boot
│   └── test/
│       └── java/com/example/demok8s/
│           └── DemoK8sApplicationTests.java # Tests unitaires
├── Dockerfile                                # Configuration Docker
├── k8s-deployment.yaml                       # Déploiement Kubernetes
├── k8s-service.yaml                          # Service Kubernetes (NodePort)
├── k8s-configmap.yaml                        # ConfigMap pour la configuration
├── pom.xml                                   # Configuration Maven
└── README.md                                 # Documentation
```

## 🚀 Fonctionnalités

### API REST

**Endpoint:** `GET /api/hello`

**Réponse:**
```json
{
  "message": "Hello from ConfigMap in Kubernetes",
  "status": "OK"
}
```

Le message est injecté depuis le ConfigMap Kubernetes, démontrant la configuration externe de l'application.

### Configuration Kubernetes

- **Namespace:** `lab-k8s`
- **Replicas:** 2 instances pour la haute disponibilité
- **Service Type:** NodePort (port 30080)
- **Health Checks:** 
  - Readiness Probe sur `/api/hello`
  - Liveness Probe sur `/actuator/health`
- **ConfigMap:** Injection de variables d'environnement

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- ✅ **Java 17** ou supérieur
- ✅ **Maven 3.6+**
- ✅ **Docker** (pour la containerisation)
- ✅ **Kubernetes** (Minikube, Docker Desktop, ou un cluster K8s)
- ✅ **kubectl** (CLI Kubernetes)

## 🔧 Instructions de Build et Déploiement

### 1. Compiler l'application

```bash
# Compiler et packager l'application avec Maven
mvn clean package

# Ou sur Windows
.\mvnw.cmd clean package
```

Cela génère le fichier JAR : `target/demo-k8s-0.0.1-SNAPSHOT.jar`

### 2. Créer l'image Docker

```bash
# Builder l'image Docker
docker build -t demo-k8s:1.0.0 .

# Vérifier que l'image est créée
docker images | grep demo-k8s
```

### 3. Tester localement avec Docker (optionnel)

```bash
# Lancer le conteneur Docker localement
docker run -p 8080:8080 demo-k8s:1.0.0

# Tester l'API
curl http://localhost:8080/api/hello
```

### 4. Déployer sur Kubernetes

#### a) Créer le namespace

```bash
kubectl create namespace lab-k8s
```

#### b) Appliquer les configurations Kubernetes

```bash
# Créer le ConfigMap
kubectl apply -f k8s-configmap.yaml

# Déployer l'application
kubectl apply -f k8s-deployment.yaml

# Exposer le service
kubectl apply -f k8s-service.yaml
```

#### c) Vérifier le déploiement

```bash
# Vérifier les pods
kubectl get pods -n lab-k8s

# Vérifier le service
kubectl get svc -n lab-k8s

# Vérifier le déploiement
kubectl get deployment -n lab-k8s

# Voir les logs d'un pod
kubectl logs -n lab-k8s <pod-name>
```

### 5. Accéder à l'application

#### Accès externe (NodePort)

Si vous utilisez Minikube :
```bash
minikube service demo-k8s-service -n lab-k8s
```

Ou accédez directement via :
```bash
# Obtenir l'IP du nœud
kubectl get nodes -o wide

# Accéder à l'application
curl http://<NODE-IP>:30080/api/hello
```

#### Accès depuis l'intérieur du cluster

```bash
# Créer un pod temporaire pour tester
kubectl run curl --image=curlimages/curl -i --rm --restart=Never -n lab-k8s -- \
  curl http://demo-k8s-service:8080/api/hello
```

## 🧪 Tests et Vérifications

### Test d'accès à l'API via Kubernetes
![Test API](https://github.com/user-attachments/assets/9a7e57ec-7721-493c-9341-d1be13ad6c72)

### Accès depuis l'intérieur du cluster
![Accès Inside Cluster](https://github.com/user-attachments/assets/fc5243c6-d7bf-4547-8d28-a5742a7e3886)

### Variante avec ConfigMap
![ConfigMap Variant](https://github.com/user-attachments/assets/ba19aa46-e3dc-44cf-879b-d61f3a3f9c45)

### Vérifications des Health Checks

```bash
# Vérifier le Readiness Probe
curl http://<NODE-IP>:30080/api/hello

# Vérifier le Liveness Probe
curl http://<NODE-IP>:30080/actuator/health
```

### Tests de scalabilité

```bash
# Augmenter le nombre de replicas
kubectl scale deployment demo-k8s-deployment --replicas=3 -n lab-k8s

# Vérifier les pods
kubectl get pods -n lab-k8s -w
```

## 🔄 Modifier la Configuration

Pour modifier le message de l'application :

```bash
# Éditer le ConfigMap
kubectl edit configmap demo-k8s-config -n lab-k8s

# Redémarrer les pods pour appliquer les changements
kubectl rollout restart deployment demo-k8s-deployment -n lab-k8s
```

## 🗑 Nettoyage

Pour supprimer toutes les ressources déployées :

```bash
# Supprimer le déploiement, service et configmap
kubectl delete -f k8s-deployment.yaml
kubectl delete -f k8s-service.yaml
kubectl delete -f k8s-configmap.yaml

# Ou supprimer tout le namespace
kubectl delete namespace lab-k8s
```

## 📊 Configuration Détaillée

### Deployment (k8s-deployment.yaml)
- **2 replicas** pour la haute disponibilité
- **Image Pull Policy:** IfNotPresent (utilise l'image locale si disponible)
- **Readiness Probe:** Vérifie que l'app est prête (délai initial: 10s, période: 5s)
- **Liveness Probe:** Vérifie que l'app est en vie (délai initial: 20s, période: 10s)
- **Environment Variables:** Injection depuis ConfigMap

### Service (k8s-service.yaml)
- **Type:** NodePort
- **Port interne:** 8080
- **NodePort externe:** 30080
- **Sélecteur:** app=demo-k8s

### ConfigMap (k8s-configmap.yaml)
- **Variable:** `app.message`
- **Valeur:** "Hello from ConfigMap in Kubernetes"

## 📚 Concepts Kubernetes Illustrés

Ce projet démontre les concepts suivants :

1. ✅ **Containerisation** avec Docker
2. ✅ **Déploiement multi-replicas** pour la haute disponibilité
3. ✅ **Service Discovery** avec Kubernetes Services
4. ✅ **Configuration externe** avec ConfigMaps
5. ✅ **Health Checks** (Readiness & Liveness Probes)
6. ✅ **Namespace isolation** pour organiser les ressources
7. ✅ **Scalabilité horizontale** avec replicas

## 🔍 Dépannage

### Les pods ne démarrent pas

```bash
# Vérifier les événements
kubectl describe pod <pod-name> -n lab-k8s

# Vérifier les logs
kubectl logs <pod-name> -n lab-k8s
```

### L'image n'est pas trouvée

Si vous utilisez Minikube, assurez-vous que l'image Docker est disponible dans Minikube :

```bash
# Utiliser le daemon Docker de Minikube
eval $(minikube docker-env)

# Rebuilder l'image
docker build -t demo-k8s:1.0.0 .
```

### Le service n'est pas accessible

```bash
# Vérifier que le service est bien créé
kubectl get svc -n lab-k8s

# Vérifier les endpoints
kubectl get endpoints -n lab-k8s
```

## 👨‍💻 Auteur

Projet réalisé dans le cadre du **TP 33 - Déploiement d'une application Spring Boot sur Kubernetes**

## 📝 Licence

Ce projet est à but éducatif.
