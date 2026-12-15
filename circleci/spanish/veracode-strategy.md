# Pipeline de Seguridad Veracode para CircleCI

Archivo del pipeline: [`config.yml`](./config.yml). Copialo a `.circleci/config.yml` en tu repositorio.

**Tecnologias soportadas**: todo lo que soporte el [autopackager de Veracode CLI](https://docs.veracode.com/r/About_auto_packaging). La imagen por defecto es `cimg/openjdk:17.0` (Java, Maven, Gradle); cambiala si tu proyecto necesita otro toolchain.

---

## Estrategia de Escaneo

| Trigger | Workflow | Producto Veracode | Gate |
|---------|----------|-------------------|------|
| Push a la rama por defecto (merge) | `veracode-default-branch` | Policy Scan | Politica de la plataforma |
| Push a cualquier otra rama | `veracode-branch` | Pipeline Scan | Falla con cualquier hallazgo |
| Pull request a la rama por defecto | `veracode-pull-request` | Pipeline Scan | Politica `Veracode Recommended Very High` |
| Todos los anteriores | (mismo workflow) | Escaneo IaC (Veracode CLI) | No bloqueante |
| Todos los anteriores | (mismo workflow) | SCA Basado en Agente | No bloqueante |

Los Policy Scans solo corren en push a la rama por defecto, que es lo que produce un merge, asi la plataforma solo registra lo que llego a esa rama. Los escaneos de rama y de pull request usan Pipeline Scan, que no se guarda en la plataforma.

Codigos de salida de Pipeline Scan ([docs](https://docs.veracode.com/r/Pipeline_Scan_Status_Codes)): `0` sin hallazgos, `1-200` cantidad de hallazgos que cumplieron el criterio, `253-255` timeout o error. Cualquier codigo distinto de cero falla el job.

### Soporte por integracion de CircleCI

La forma en que esta conectado el proyecto decide que eventos pueden iniciar un pipeline. Revisa el slug de la organizacion en **Org > Overview**: `circleci/<UUID>` es GitHub App, `github/<org>` o `bitbucket/<org>` es OAuth.

| Integracion | Push a rama por defecto | Push a otra rama | Pull request a rama por defecto |
|-------------|-------------------------|------------------|---------------------------------|
| GitHub App, GitHub Enterprise Server | Policy Scan | Pipeline Scan, falla con cualquier hallazgo | Pipeline aparte con el gate de politica, despues de [agregar el trigger](#trigger-de-pull-request-github-app) |
| GitHub OAuth, Bitbucket Cloud | Policy Scan | Pipeline Scan, falla con cualquier hallazgo; **gate de politica si la rama tiene un pull request abierto** | Sin pipeline aparte (ver abajo) |
| GitLab | Policy Scan | Pipeline Scan, falla con cualquier hallazgo | No se detecta |

Los proyectos GitHub OAuth y Bitbucket Cloud solo inician pipelines en push, asi que no hay pipeline de pull request. En su lugar, el pipeline de rama usa el gate de politica cuando CircleCI reporta un pull request abierto para la rama (`CIRCLE_PULL_REQUEST`). Dos diferencias con las otras plataformas: no se valida la rama destino del pull request, y un pull request abierto despues del ultimo push recibe el gate en el siguiente push.

---

## Estructura del Pipeline

```text
pipeline.git.branch.is_default y no es un evento de pull request
  veracode-default-branch:  package (IaC + autopackager) -> policy-scan
                            sca

no es la rama por defecto y no es un evento de pull request
  veracode-branch:          package (IaC + autopackager) -> pipeline-scan (gate: branch)
                            sca

no es la rama por defecto y es un evento de pull request de GitHub App
  veracode-pull-request:    package-pr (IaC + autopackager) -> pipeline-scan-pr (gate: pull-request)
                            sca-pr
```

Cada pipeline ejecuta exactamente un workflow. `pipeline.git.branch.is_default` es un [valor de pipeline](https://circleci.com/docs/reference/variables/#pipeline-values) que define CircleCI, asi que el config no necesita nombres de rama. Cada workflow tiene su propio [workspace](https://circleci.com/docs/guides/orchestrate/workspaces/), por eso cada uno ejecuta `package`. Los jobs sin filtros de tags [nunca corren para tags](https://circleci.com/docs/guides/orchestrate/workflows/#executing-workflows-for-a-git-tag), asi que los push de tags no escanean nada.

Las condiciones revisan `pipeline.integration_source` antes que `pipeline.event.name`. `and`/`or` cortocircuitan, asi que las integraciones que no definen `pipeline.event.name` (GitLab, CircleCI Server) nunca lo leen.

---

## Trigger de Pull Request (GitHub App)

Un proyecto GitHub App nuevo tiene un trigger, **All pushes**. Mantenlo: ejecuta los workflows de rama por defecto y de rama. Agrega un segundo trigger que inicie un pipeline cuando un pull request a la rama por defecto se abre, se reabre o recibe commits nuevos, los mismos eventos que el trigger `pull_request` de GitHub Actions.

Los presets de la UI de CircleCI no pueden filtrar por rama destino, asi que crea el trigger con una [regla personalizada](https://circleci.com/docs/guides/orchestrate/custom-trigger-rules/) mediante la API, una vez por proyecto:

1. Crea un personal API token con acceso **Write**: **User Settings > Personal API Tokens > Create New Token**. Exportalo como `CIRCLE_TOKEN`.
2. Copia el ID de la definicion del pipeline: **Project Settings > Project Setup**, junto al pipeline ([como encontrar IDs](https://circleci.com/docs/guides/toolkit/how-to-find-ids/#find-a-pipeline-definition-id)).
3. Obten el ID del repositorio: `gh api /repos/<org>/<repo> --jq .id`.
4. Crea el trigger (para GitHub Enterprise Server, usa `"provider": "github_server"`):

```bash
curl --request POST https://circleci.com/api/v3/triggers \
  --header "Authorization: Bearer $CIRCLE_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "data": {
      "attributes": {
        "is_disabled": false,
        "event": {
          "type": "vcs",
          "vcs": {
            "provider": "github_app",
            "repo_id": "<repository-id>",
            "repo_full_name": "<org>/<repo>"
          },
          "filter": {
            "rules": [
              {
                "event_type": "pull_request",
                "event_ref": "pr_head_ref",
                "rule": "(event.action == \"opened\" or event.action == \"synchronize\" or event.action == \"reopened\") and event.pull_request.base.ref == event.repository.default_branch"
              }
            ]
          }
        }
      },
      "references": {
        "pipeline": {"id": "<pipeline-definition-id>"}
      }
    }
  }'
```

Una respuesta `201` devuelve el trigger y su `id`. Verificalo con `GET https://circleci.com/api/v3/triggers/<trigger-id>`.

- `event.repository.default_branch` viene del evento, asi que ningun nombre de rama queda fijo.
- `pr_head_ref` ejecuta el pipeline sobre la rama del pull request, que es lo que el Pipeline Scan debe probar.
- Los merges los cubre **All pushes**: el merge hace push a la rama por defecto e inicia el Policy Scan. La regla excluye `closed`, asi un merge no inicia un segundo pipeline.
- Sin este trigger, los proyectos GitHub App igual tienen los escaneos de rama por defecto y de rama, pero sin gate de politica en los pull requests.

---

## Variables de Entorno

**Project Settings > Environment Variables**

| Variable | Requerida | Descripcion |
|----------|-----------|-------------|
| `VERACODE_API_ID` | Si | Veracode API ID |
| `VERACODE_API_KEY` | Si | Veracode API Key |
| `SRCCLR_API_TOKEN` | Para SCA | Token de SCA basado en agente. SCA se omite si no esta |
| `VERACODE_APP_NAME` | No | Nombre del perfil de aplicacion. Por defecto `$CIRCLE_PROJECT_USERNAME/$CIRCLE_PROJECT_REPONAME` (`org/repo`) |
| `VERACODE_BUSINESS_CRITICALITY` | No | `VeryHigh`, `High`, `Medium`, `Low`, `VeryLow`. Solo se usa al crear el perfil. Por defecto `VeryHigh` |

CircleCI enmascara las variables de entorno del proyecto en la salida de los jobs. Para compartir las credenciales entre proyectos, ponlas en un [context](https://circleci.com/docs/guides/security/contexts/) y agrega `context: <nombre>` a cada job en `workflows:`.

Credenciales de API: [Generar credenciales de API](https://docs.veracode.com/r/t_create_api_creds). Token de SCA: [Crear un agente de SCA](https://docs.veracode.com/r/t_sc_cli_agent).

---

## Detalle de Jobs

### package

1. Hace checkout del codigo.
2. Instala Veracode CLI en `~/veracode-cli`, fuera del checkout, asi el binario del CLI no se escanea.
3. Ejecuta el escaneo IaC (abajo).
4. Ejecuta `veracode package --source . --output verascan --trust`.
5. Escribe cada `.war`, `.jar`, `.ear`, `.zip`, `.apk`, `.ipa` (los [tipos de salida del autopackager](https://docs.veracode.com/r/About_auto_packaging)) en `artifact_list.txt` y falla si no hay ninguno.
6. Guarda `verascan/` y `artifact_list.txt` en el workspace.

### Escaneo IaC

Corre dentro de `package`, justo despues de instalar el CLI, asi escanea los archivos del checkout y no una salida de build:

```bash
veracode scan --source . --type directory --format table
```

Es el [escaneo de contenedores, IaC y secretos](https://docs.veracode.com/r/veracode_scan) del Veracode CLI apuntando al directorio de trabajo. Se autentica con `VERACODE_API_KEY_ID` y `VERACODE_API_KEY_SECRET`, derivadas de las variables existentes. Un codigo de salida distinto de cero se reporta en el log y no falla el job. Quita la linea `|| echo ...` para hacerlo bloqueante.

### sca

Ejecuta `sca-downloads.veracode.com/ci.sh scan --recursive --update-advisor`. Se omite con un mensaje si `SRCCLR_API_TOKEN` no esta definido. CircleCI no tiene un estado de job "permitido fallar", asi que un codigo distinto de cero se reporta en el log y el job queda en verde. Quita la linea `|| echo ...` para aplicar la politica de SCA.

### pipeline-scan

1. **Verificar Credenciales de Veracode**: falla si faltan las credenciales, salvo en un pull request desde un fork (`CIRCLE_PR_NUMBER` definido), donde termina el job con exito usando `circleci-agent step halt`, porque CircleCI no pasa secretos a los builds de forks.
2. Descarga `pipeline-scan.jar`.
3. Escanea cada artefacto de `artifact_list.txt` por separado, continua despues de un fallo y al final falla el job si algun artefacto fallo.

El parametro `gate` del job elige el criterio de fallo:

| Workflow | `gate` | Condicion | Resultado |
|----------|--------|-----------|-----------|
| `veracode-pull-request` | `pull-request` | Siempre | `--policy_name "$PR_GATE_POLICY"`: solo fallan los hallazgos que violan la politica |
| `veracode-branch` | `branch` | GitHub App, o sin pull request abierto | Sin criterio: cualquier hallazgo falla el job |
| `veracode-branch` | `branch` | GitHub OAuth o Bitbucket Cloud con `CIRCLE_PULL_REQUEST` definido | `--policy_name "$PR_GATE_POLICY"` |

`no_output_timeout: 60m` evita que el limite por defecto de 10 minutos sin salida de CircleCI corte un escaneo largo. Los resultados se guardan como artefactos del job en `pipeline-scan-results/` (`<n>_<artefacto>_results.json`, mas `filtered_results.json` para el gate de politica), aunque el escaneo falle.

### policy-scan

Descarga el ultimo jar del [Veracode Java API Wrapper](https://docs.veracode.com/r/c_about_wrappers) desde Maven Central y ejecuta `UploadAndScan` sobre toda la carpeta `verascan/`, asi todos los modulos quedan en un solo build.

| Parametro | Valor |
|-----------|-------|
| `-appname` | `VERACODE_APP_NAME` o `org/repo` |
| `-createprofile` | `true` |
| `-criticality` | `VERACODE_BUSINESS_CRITICALITY` o `VeryHigh`. [Requerido con `-createprofile`](https://docs.veracode.com/r/r_uploadandscan) |
| `-filepath` | `verascan` |
| `-version` | `<rama>-<numero de pipeline>-<numero de job>` (unico al reintentar) |

El job termina cuando se acepta la carga. Los resultados aparecen en la Plataforma Veracode cuando termina el escaneo.

---

## Notas de Comportamiento

- **Ejecuciones duplicadas (GitHub App)**: un push a una rama con un pull request abierto inicia dos pipelines, uno de rama (falla con cualquier hallazgo) y uno de pull request (gate de politica), igual que el ejemplo de GitHub Actions. Los jobs de pull request se llaman `package-pr`, `sca-pr` y `pipeline-scan-pr` para que sus estados de commit no sobrescriban los del pipeline de rama.
- **Gate de merge**: CircleCI reporta un [estado de commit por job](https://circleci.com/docs/guides/integration/status-updates/). En la proteccion de ramas de GitHub, exige `ci/circleci: pipeline-scan-pr` (GitHub App) o `ci/circleci: pipeline-scan` (GitHub OAuth). El check de merge de builds exitosos de Bitbucket Cloud cuenta todos los builds del commit.
- **Rama por defecto**: la detecta CircleCI. CircleCI Server necesita 4.7 o superior para `pipeline.git.branch.is_default`.
- **Ejecuciones manuales y programadas**: **Trigger Pipeline** en la web, llamadas a la API y schedules siguen la rama donde corren: Policy Scan en la rama por defecto, Pipeline Scan de rama en las demas.
- **Otros triggers de pull request**: los pipelines de pull request que corren sobre la rama por defecto (por ejemplo el preset **PR merged or closed**, que corre en la rama base) no inician ningun workflow, asi un merge nunca ejecuta dos Policy Scans.
- **Pull requests desde forks**: nunca inician pipelines de GitHub App. GitHub OAuth y Bitbucket Cloud solo los construyen con **Project Settings > Advanced > Build forked pull requests** activado, y no les pasan secretos salvo que **Pass secrets to builds from forked pull requests** este activado. Dejalo desactivado: entregaria tus credenciales de Veracode al codigo de cualquier fork. Los forks quedan sin Pipeline Scan.
- **Ejecuciones redundantes**: con **Project Settings > Advanced > Auto-cancel redundant workflows** activado, un push nuevo cancela las ejecuciones anteriores de la misma rama. CircleCI nunca cancela automaticamente en la rama por defecto, asi que las cargas de politica no se cancelan.
- **Only build pull requests** (GitHub OAuth, Bitbucket Cloud): con este ajuste activado (**Project Settings > Advanced**), las ramas que no son la por defecto solo corren mientras tienen un pull request abierto, asi que todo Pipeline Scan usa el gate de politica.

---

## Personalizacion

**Cambiar la politica del gate de PR**: edita `PR_GATE_POLICY` en el `environment:` del job `pipeline-scan`. Para una politica personalizada, descargala con `--request_policy` y usa `--policy_file` ([parametros](https://docs.veracode.com/r/r_pipeline_scan_commands)).

**Relajar el gate de rama**: agrega argumentos en la rama `else` del bloque del gate, por ejemplo:

```bash
GATE_ARGS=(--fail_on_severity "Very High, High")
```

**Omitir pull requests en borrador (GitHub App)**: agrega `and event.pull_request.draft == false` a la regla del trigger.

**Escanear solo pull requests, no cada push de rama (GitHub App)**: reemplaza el trigger **All pushes** por el preset **Pushes to default branch**. Los push de rama ya no ejecutan nada y los pull requests mantienen el gate de politica.

**Limitar que ramas se escanean**: agrega una condicion al workflow `veracode-branch`, por ejemplo `and pipeline.git.branch starts-with "feature/"` ([expresiones](https://circleci.com/docs/reference/expressions-reference/)).

**Cambiar el toolchain**: reemplaza `cimg/openjdk:17.0` en `executors:` por una imagen con tus herramientas de build (por ejemplo `cimg/openjdk:17.0-node` para Java mas Node.js), o compila en `package` antes del autopackager y escribe las rutas de tus artefactos en `artifact_list.txt`.

---

## Solucion de Problemas

| Sintoma | Revisar |
|---------|---------|
| `No se encontraron artefactos empaquetados` | La imagen no tiene tu toolchain de build. Ejecuta `veracode package --source . --output verascan --trust` localmente, cambia `image:` o agrega un paso de build. |
| `Configura VERACODE_API_ID y VERACODE_API_KEY` | Variables faltantes o mal escritas en **Project Settings > Environment Variables**, o definidas en un context que el job no usa. |
| `error validating API credentials` en el paso IaC | Credenciales invalidas. El paso no es bloqueante, asi que queda en verde; revisa el log. |
| GitHub App: no hay pipeline al abrir un pull request | Falta el trigger de pull request o esta desactivado. Lista los triggers con `GET /api/v3/triggers?filter[project_id]=<project-id>`. |
| GitHub App: el pipeline de pull request corre pero sin workflow | El trigger usa `pr_base_ref`. Usa `pr_head_ref`. |
| La API de triggers responde `400` | Una regla `pull_request` debe referenciar `event.action`, y cada `"` dentro de la regla debe escaparse como `\"` en el cuerpo JSON. |
| GitHub OAuth / Bitbucket: rama con pull request abierto escaneada con "falla con cualquier hallazgo" | El pull request se abrio despues del ultimo push. Haz push de un commit nuevo. |
| Pipeline Scan sale con `255` | Credenciales invalidas, red bloqueada hacia `api.veracode.com`, o artefacto no soportado. |
| Pipeline Scan sale con `254` | El escaneo supero el limite por defecto de 60 minutos (el maximo). Divide el artefacto o excluye modulos. |
| Pipeline Scan sale con `253` | El escaneo supero tu valor de `--timeout`. Aumentalo (maximo 60). |
| `Too long with no output` | Aumenta `no_output_timeout` en el step que se corto. |
| `UploadAndScan` rechazado | Puede haber un escaneo previo en curso para el perfil. Esperalo o cancelalo en la Plataforma. Verifica que el usuario de API pueda crear perfiles y subir archivos. |
| No hay pipeline en un push de tag | Esperado: los jobs no tienen filtros de tags. |

---

## Recursos

- [CircleCI: valores de pipeline y variables de entorno](https://circleci.com/docs/reference/variables/)
- [CircleCI: opciones de trigger de GitHub](https://circleci.com/docs/guides/orchestrate/github-trigger-event-options/)
- [CircleCI: reglas de trigger personalizadas](https://circleci.com/docs/guides/orchestrate/custom-trigger-rules/)
- [CircleCI: workflows](https://circleci.com/docs/guides/orchestrate/workflows/)
- [CircleCI: ajustes de build de pull requests](https://circleci.com/docs/guides/integration/pull-request-build-settings/)
- [Parametros de Pipeline Scan](https://docs.veracode.com/r/r_pipeline_scan_commands)
- [Codigos de estado de Pipeline Scan](https://docs.veracode.com/r/Pipeline_Scan_Status_Codes)
- [Veracode CLI](https://docs.veracode.com/r/Install_the_Veracode_CLI)
- [Java API Wrapper](https://docs.veracode.com/r/c_about_wrappers)
- [Script CI de SCA](https://docs.veracode.com/r/c_sc_ci_script)
