# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :MAPA KOLLA ANELKA**
**Groupe :RS3**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche? 3. Quel est le rôle de chacun ?
   > k3d-lab-server-0 (role: controle-plane, le chef)
   >k3d-lab-agent-0 (worker fait tourner mes applis)
   > k3d-lab-agent-1(worker qui fait tourner mes applis)
   
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >docker ps montre un conteneur Docker par nœud (+ un conteneur serverlb, le load balancer)

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Deployement
   >replicaset
   >pod(service web)
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >le pod a été recréé automatiquement, avec un nouveau nom
   >Pourquoi ? Le Deployment demande 1 pod en permanence: quand on en supprime un, Kubernetes voit qu'il en manque un et en relance un nouveau.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non. Le nouveau pod repart de l'image nginx d'origine, donc ma modification a été perdue. Les changements faits dans un conteneur ne sont pas gardés.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward était relié à l'ancien pod. Quand ce pod a été supprimé, le tunnel s'est coupé. Il faut le relancer pour qu'il se connecte au nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée un objet une seule fois. S'il existe déjà, ça donne une erreur. kubectl apply lit un fichier YAML : il crée l'objet s'il n'existe pas, et le met à jour s'il existe déjà.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector sert à dire au Service vers quels pods envoyer le trafic, grâce à leur label (ici app: site). S'il ne trouve aucun pod, le Service n'envoie le trafic nulle part et le site ne répond pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   >'NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-5cc664db9c-cscql   1/1     Running   0          67s   10.42.2.8   k3d-lab-agent-0    <none>           <none>
site-5cc664db9c-ncqm2   1/1     Running   0          42s   10.42.1.6   k3d-lab-server-0   <none>           <none>
site-5cc664db9c-rkdmk   1/1     Running   0          49s   10.42.0.8   k3d-lab-agent-1    <none>           <none>'


10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod était en ErrImagePull puis ImagePullBackOff. C'est la commande kubectl describe pod  qui montre la cause : l'image nginx:9.99 n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >oui, le site restait accessible. Pendant une mise à jour, Kubernetes ne supprime pas les anciens pods tant que les nouveaux ne sont pas prêts. Les nouveaux ne démarrant jamais, les anciens pods en nginx:1.28 ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://studious-pancake-q7wwjv5xwqx9cxrqv-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >J'ai retrouvé le Deployment mario avec la commande kubectl get deploy mario -o yaml, alors que je l'avais créé avec Portainer. Oui, Portainer et kubectl parlent au même composant : l'API Server du cluster, qui tourne sur le nœud control-plane.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
