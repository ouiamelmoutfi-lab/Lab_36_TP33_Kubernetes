# TP 33 — Publier et vérifier une API Spring Boot sur Kubernetes

[Énoncé du TP sur MLIAEdu](https://mliaedu.toubkalit.com/student/courses/7/labs/280)

## De Maven au cluster

Avec Java 17, Maven construit le JAR `demo-k8s`. Podman utilise le Dockerfile pour fabriquer l’image `demo-k8s:1.0.0`.

![JAR et image construits dans le terminal](captures/01-image-podman.png)

L’image est chargée dans le cluster kind `tp33`, lancé avec Podman pendant la démonstration. Les manifests disposent deux réplicas dans `lab-k8s` et exposent l’application avec un Service NodePort sur `30080`. Les sondes vérifient `/api/hello`.

![Déploiement, réplicas, service et journaux du cluster](captures/02-deploiement.png)

## Confirmer la réponse puis nettoyer le cluster

Une fois les deux pods prêts, l’URL `localhost:30080/api/hello` répond depuis l’hôte avec `status=OK`. Dans les journaux, Spring Boot écoute sur 8080 à l’intérieur du pod.

![Réponse JSON obtenue depuis la machine hôte](captures/03-reponse-api.png)

Le terminal montre ensuite la suppression du Service, du Deployment, du namespace et du cluster de test.

![Nettoyage des ressources Kubernetes](captures/04-nettoyage.png)
