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

El workflow CI/CD está preparado. Su primera ejecución debe hacerse después de configurar los cuatro secrets de Actions; el resultado final del pipeline aún está pendiente de comprobar.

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
