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

Implementación local probada. Los manifiestos en `k8s/` están preparados, pendientes de validación en OpenShift. La imagen `ebchalacan/ms-chao:bootstrap` del Deployment aún no está publicada: publicarla o reemplazarla por un tag existente antes de aplicar. Workflow CI/CD pendiente. No hay despliegue remoto todavía. Este servicio tiene un Service interno y no tendrá Route.
