# ms-chao

Servicio Python interno del proyecto final. No requiere paquetes externos.

| Petición | Respuesta |
| --- | --- |
| `GET /chao` | `200 chao` |
| `GET /live` | `200 ok` |
| Otra ruta GET | `404 not found` |

## Ejecutar en Windows

```powershell
$env:PORT = '8001'
python main.py
```

Desde otra terminal: `curl.exe http://localhost:8001/chao`.

## Contenedor

```powershell
docker build -t bit-ms-chao:local .
docker run --rm --name bit-ms-chao-local -p 127.0.0.1:8001:8000 bit-ms-chao:local
```

`PORT` es opcional y vale `8000` por defecto. La imagen corre sin root, no escribe archivos y admite UID arbitrario.

## Estado

Servicio probado con Python, Docker y OpenShift. Despliegue inicial disponible en el proyecto `ebchalacan-dev`, con imagen `ebchalacan/ms-chao:bootstrap` publicada en Docker Hub. Este servicio tiene un Service interno y no tiene Route.

El workflow se ejecuta con cada push a `main`. Consulta el resultado de cada ejecución en [GitHub Actions](https://github.com/ebchalacan92/ms-chao-ebchalacan92/actions/workflows/ci-cd.yml). Los cuatro secrets de Actions deben configurarse antes de habilitarlo. CI/CD reemplaza la imagen de arranque por el SHA del commit.

## CI/CD

Cada push a `main` ejecuta dos jobs: `build` construye y prueba el contenedor sin root y publica `ebchalacan/ms-chao:<SHA-del-commit>`; `deploy` aplica los manifiestos con esa misma imagen, espera el rollout y comprueba `/live`.

Configurar en Settings → Secrets and variables → Actions:

| Secret | Contenido |
| --- | --- |
| `DOCKERHUB_PAT` | Token de Docker Hub con Read & Write |
| `OPENSHIFT_SERVER` | `https://api.rm2.thpm.p1.openshiftapps.com:6443` |
| `OPENSHIFT_TOKEN` | Token de la ServiceAccount `github-deployer` |
| `OPENSHIFT_NAMESPACE` | `ebchalacan-dev` |

La configuración inicial compartida de esa ServiceAccount está en `bootstrap/github-deployer.yaml`. Solo contiene la definición del recurso, nunca el valor del token. Una vez configurado CI/CD, los siguientes despliegues se hacen mediante push.

El HPA administra entre una y tres réplicas con objetivo de CPU del 80%; el Deployment no fija `replicas`. `maxSurge: 0` limita el consumo durante actualizaciones y puede causar una interrupción breve cuando hay una sola réplica.

Si el Deployment quedó en cero réplicas, el pipeline solicita una antes de esperar el rollout. Cuando ya hay una o más, conserva el escalado del HPA. La recuperación comprueba que siga en cero al ejecutar `oc scale`, para evitar reducir un escalado concurrente.
