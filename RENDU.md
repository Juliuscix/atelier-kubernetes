# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >  3 nœuds, tous `Ready` :
   > - `k3d-lab-server-0` (172.18.0.2) : **control-plane**, le « cerveau » du cluster (API Server, scheduler, stockage de l'état du cluster).
   > - `k3d-lab-agent-0` (172.18.0.3) et `k3d-lab-agent-1` (172.18.0.4) : **workers** (rôle `<none>`), ils exécutent les pods des applications.
   > Sur le cluster « vide », des pods tournent déjà dans le namespace `kube-system` : coredns (DNS), traefik et svclb-traefik (Ingress, un svclb par nœud), metrics-server, local-path-provisioner (stockage) et helm-install-traefik (job terminé, `Completed`).

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > 4 conteneurs : `k3d-lab-server-0`, `k3d-lab-agent-0` et `k3d-lab-agent-1` (image `rancher/k3s:v1.35.5-k3s1`), plus `k3d-lab-serverlb` (image `k3d-proxy`), le load balancer qui fait entrer le trafic du port 8081.
   > Dans k3d, **un nœud Kubernetes est un conteneur Docker** qui exécute k3s : chaque nœud de `kubectl get nodes` correspond à un conteneur du même nom, et leurs IP 172.18.0.x sont celles du réseau Docker. Le serverlb n'est pas un nœud.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment` a créé 3 objets en cascade : un **Deployment** (`deployment.apps/web`), qui crée un **ReplicaSet** (`replicaset.apps/web-68d995574f`), qui crée à son tour un **Pod** (`web-68d995574f-shd27`) exécutant nginx. Le **Service** `service/web` (ClusterIP 10.43.138.88, port 80) a été créé séparément par `kubectl expose` : il donne une adresse stable pour joindre le pod. (`service/kubernetes` existe par défaut, c'est l'API du cluster.)

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod `web-68d995574f-shd27` est passé en `Terminating`/`Completed`, et un nouveau pod `web-68d995574f-4vxgg` a été créé immédiatement (Pending → ContainerCreating → Running en ~5 s). C'est l'**auto-réparation** de Kubernetes : le Deployment demande 1 replica, et le **ReplicaSet** surveille en permanence l'état réel. Dès qu'il voit 0 pod au lieu de 1, il en recrée un. Le nouveau pod a un **nom différent** : ce n'est pas l'ancien qui redémarre, c'est un pod neuf (les pods sont jetables et remplaçables).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
      > Non, le message « Bienvenue sur mon site Web » a disparu et la page « Welcome to nginx! » est revenue. La modification avait été faite directement dans le système de fichiers du conteneur du pod `web-68d995574f-4vxgg`. Quand ce pod a été supprimé, son conteneur a disparu avec lui. Le ReplicaSet a recréé un pod neuf à partir de l'image `nginx` d'origine, qui contient la page par défaut. Les conteneurs sont **éphémères** : toute modification faite à la main avec `exec` est perdue au redémarrage. Pour une modification durable, il faut la mettre dans l'image ou dans la configuration déclarative (ConfigMap, volume).
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
      > Même si on écrit `port-forward svc/web`, kubectl choisit au lancement **un pod précis** derrière le Service et ouvre le tunnel directement vers ce pod (il ne passe pas par le load-balancing du Service). Quand ce pod est supprimé, la connexion est perdue (`/tmp/web.log` affiche une erreur de type « lost connection to pod ») et le tunnel ne se reconnecte pas automatiquement au nouveau pod. Il faut donc le relancer (`pkill`, `rollout status`, puis `port-forward`).

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
      > `create` est impératif : on donne un ordre, et si l'objet existe déjà, ça plante (`AlreadyExists`). `apply` est déclaratif : on décrit l'état voulu dans un YAML, et Kubernetes crée ou met à jour seulement ce qui a changé. On peut le relancer sans erreur.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
      > Le selector dit au Service vers quels pods envoyer le trafic (ceux avec le label `app: site`). S'il ne correspond à aucun pod, le Service n'a pas d'endpoints et le site est inaccessible.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE
   site-844d67ccbf-89kc6   1/1     Running   0          3m42s   10.42.2.9   k3d-lab-agent-0
   site-844d67ccbf-h7dkg   1/1     Running   0          3m28s   10.42.1.7   k3d-lab-server-0
   site-844d67ccbf-wlxvh   1/1     Running   0          3m36s   10.42.0.7   k3d-lab-agent-1
   ```
   > Les 3 pods sont répartis sur les 3 nœuds, c'est Kubernetes qui a choisi.

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
   > Le pod était en `ErrImagePull` puis `ImagePullBackOff`. C'est `kubectl describe pod` (section Events) qui a donné la cause : `nginx:9.99: not found`, l'image n'existe pas.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
   > Oui, le site restait accessible : Kubernetes garde les anciens pods tant que le nouveau n'est pas prêt (rolling update). Les 3 pods en 1.28 continuaient donc de servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
   > https://cautious-space-meme-q7456wwqpvvpf66pv-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
   > Non, c'est un Deployment Kubernetes classique (même structure : replicas, selector, template, RollingUpdate). La seule différence : Portainer ajoute ses propres labels, comme `io.portainer.kubernetes.application.owner: admin` et `io.portainer.kubernetes.application.stack: mario`. Portainer passe par la même API que kubectl.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
