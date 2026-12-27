# ci-template

Workflow réutilisable des microservices GoodFood : tests, build de l'image,
scan de vulnérabilités, publication sur `registry.c-mbk.fr` avec un tag
`vX.X.X` incrémenté, puis mise à jour de l'image dans `k3s-gitops`.

## Utilisation

```yaml
name: CI Docker

on:
  push:
    branches: [develop]

jobs:
  build:
    uses: GoodFoodCorp/ci-template/.github/workflows/build-deploy.yml@v1
    with:
      app_name: "order-service"
      test_image: "golang:1.26"
      test_command: "go vet ./... && go test ./..."
    secrets: inherit
```

## Entrées

| Entrée | Défaut | Rôle |
|---|---|---|
| `app_name` | — | Nom de l'image et du dossier `apps/back/<app_name>` du GitOps |
| `dockerfile_path` | `./Dockerfile` | Dockerfile à construire |
| `build_args` | `""` | Valeurs de build, une `CLÉ=valeur` par ligne (valeurs publiques uniquement : elles finissent dans l'image) |
| `test_image` | `""` | Image dans laquelle les tests tournent |
| `test_command` | `""` | Commande de tests ; vide = pas de job de tests |
| `integration_command` | `""` | Tests d'intégration, lancés dans `test_image` avec de vrais PostgreSQL, RabbitMQ, MongoDB et Redis (`TEST_DATABASE_URL`, `TEST_AMQP_URL`, `MONGO_TEST_URI`, `REDIS_TEST_URL`) ; vide = pas de job |
| `lint_command` | `""` | Linter / analyse statique, lancé dans `test_image` ; vide = pas de job. Bloque le build |
| `sonar` | `false` | Analyse SonarQube Cloud à la fin du job `test` (nécessite le secret `SONAR_TOKEN`) ; la quality gate bloque le build |
| `sonar_args` | `""` | Propriétés du scanner en plus, notamment le chemin des rapports de couverture (`-Dsonar.go.coverage.reportPaths=coverage.out`, `-Dsonar.javascript.lcov.reportPaths=coverage/lcov.info`, `-Dsonar.python.coverage.reportPaths=coverage.xml`) |
| `fail_on_vulnerabilities` | `true` | Bloque la publication si Trivy trouve une faille CRITICAL corrigeable (image, dépendances) ou un secret committé |
| `publish` | `true` | `false` = vérification seule (pull request) : pas de tag, de push ni de mise à jour GitOps |
| `environment` | `dev` | `dev` = `apps/` de k3s-gitops, déployé par Argo CD (et tag `latest`). `recette` / `prod` = seul le tag d'image de `envs/<env>/kustomization.yaml` est mis à jour (rendu Kustomize validé), **rien n'est déployé**. `prod` attend l'approbation de l'environnement GitHub `production` du dépôt appelant |
| `verify_deploy` | `false` | `true` = après le commit GitOps, attend que le cluster ait pris la nouvelle image et que le rollout soit prêt (secret `KUBE_CONFIG_B64` requis) |

Exemples de `test_command` :

| Service | `test_image` | `test_command` |
|---|---|---|
| Go | `golang:1.26` | `go vet ./... && go test ./...` |
| NestJS / React | `node:20` | `npm ci && npm test` |
| .NET | `mcr.microsoft.com/dotnet/sdk:10.0` | `dotnet test` |
| Python | `python:3.12` | `pip install -r requirements.txt && pytest` |

## Déroulé

1. **scan-code** : Trivy sur le code (dépendances vulnérables, secrets committés).
2. **test** : tests du service (sauté si `test_command` est vide).
   **integration-test** (en parallèle, sauté si `integration_command` est vide) : même image, avec des conteneurs PostgreSQL 16, RabbitMQ 3, MongoDB 7 et Redis 7. Il bloque le build comme `test`.
3. **build-and-push** : uniquement si les deux jobs précédents passent. L'image
   est construite localement, scannée par Trivy, puis poussée avec le nouveau
   tag `vX.X.X` et `latest`.
4. **update-gitops** : remplace l'image dans
   `apps/back/<app_name>/deployment.yaml` par le tag immuable `vX.X.X`
   (`environment: recette` ou `prod` : dans `envs/<env>/kustomization.yaml`, après
   validation du rendu ; en prod, après le job **approve-prod**).
5. **verify-deploy** (si `verify_deploy: true`, `environment: dev` seulement) : `kubectl rollout status` sur
   le Deployment une fois la nouvelle image en place.

Avec `publish: false`, seuls les jobs 1 à 3 tournent, sans tag ni push.

## Pull requests

Chaque service a un second workflow `pr.yml` qui appelle ce template avec
`publish: false` sur `pull_request`. Combiné à une règle de protection de
branche (check requis), il empêche de merger du code qui ne passe pas les
tests ou les scans.

## Versions du template

Les services doivent référencer un tag (`@v1`) plutôt que `@main`. Les
correctifs compatibles déplacent `v1` ; une rupture crée `v2`.

```
git tag -f v1 && git push -f origin v1
```

## Qualité

- **lint** : job parallèle aux tests, commande libre (`golangci-lint run`, `npm run lint`, `dotnet format --verify-no-changes`, `ruff check .`).
- **Couverture** : produite par `test_command` (par exemple `go test -coverprofile=coverage.out ./...`) et lue par Sonar via `sonar_args`.
- **Sonar** : projet `<organisation>_<dépôt>` dans l'organisation SonarQube Cloud du même nom que l'organisation GitHub. Sans `SONAR_TOKEN` (fork), l'étape est sautée.
- **CodeQL** : activé par dépôt (Settings → Code security → Code scanning, configuration par défaut), hors de ce template.
