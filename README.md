# TP 7 Kubernetes - Packaging Helm et sécurité

Compte rendu du TP 7 Kubernetes (GL ENSAH, année universitaire 2026-2027).

- **Réalisé par :** AYOUB BOUKAKAR, GI-3 option Génie Logiciel
- **Encadrante :** Dr Hayat ROUTAIB

L'application 3-tiers du TP 6 (frontend nginx, API Flask, PostgreSQL, exposée par la Gateway API / Envoy Gateway) est transformée en chart Helm paramétrable par environnement, puis sécurisée : RBAC, conteneurs non privilégiés, Pod Security Admission `restricted` et NetworkPolicies.

## Contenu du dépôt

| Chemin | Description |
|---|---|
| `rapport/rapport_tp7_kubernetes.pdf` | Compte rendu complet (PDF) |
| `rapport/rapport_tp7_kubernetes.tex` | Source LaTeX du compte rendu (XeLaTeX) |
| `ensah-app/` | Chart Helm (`Chart.yaml`, `values.yaml`, `values.schema.json`, `templates/`) |
| `values-dev.yaml`, `values-prod.yaml` | Valeurs par environnement (1 réplica / 1Gi, 3 réplicas / 5Gi) |
| `values-invalide.yaml` | Valeurs invalides servant à tester le schéma (défi) |
| `securite/rbac-lecteur.yaml` | ServiceAccount `lecteur` + Role + RoleBinding (lecture des pods et logs dans `dev`) |
| `securite/np-*.yaml` | NetworkPolicies : refus par défaut, accès à PostgreSQL, accès depuis le Gateway, egress de l'API |
| `gateway-allroutes.yaml` | Gateway `eg` partagé, qui accepte les HTTPRoutes de tous les namespaces |
| `captures/` | Captures d'écran des commandes (A = Helm, B = RBAC/PSA, C = NetworkPolicies, D = défi) |

## Environnement

Windows 11, Docker Desktop, cluster kind `tp-k8s` (1 control-plane + 2 workers), kind v0.33.0, kubectl v1.37, Helm v4.3.2, Envoy Gateway v1.8.3.

## Déploiement

```powershell
kubectl apply -f gateway-allroutes.yaml
helm lint ./ensah-app -f values-prod.yaml
helm install app-dev  ./ensah-app -f values-dev.yaml  -n dev  --create-namespace
helm install app-prod ./ensah-app -f values-prod.yaml -n prod --create-namespace
kubectl label ns prod pod-security.kubernetes.io/enforce=restricted

kubectl apply -f securite/rbac-lecteur.yaml
kubectl apply -f securite/np-default-deny.yaml -f securite/np-postgres.yaml -f securite/np-gateway.yaml
kubectl apply -f securite/np-api-egress.yaml

# accès (kind n'a pas de load balancer)
kubectl -n envoy-gateway-system port-forward svc/<service-envoy> 8888:80
curl.exe -H "Host: dev.localhost" http://localhost:8888/api/visites
```

## Note de sécurité

Les mots de passe PostgreSQL présents dans `values.yaml` et `values-prod.yaml` sont des valeurs de démonstration pour un cluster local de TP. En environnement réel, ils ne seraient pas versionnés : on les passerait au déploiement (`--set db.password=...`) ou via un gestionnaire de secrets (Sealed Secrets, External Secrets, Vault).
