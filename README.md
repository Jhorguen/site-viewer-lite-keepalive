# site-viewer-lite-keepalive

Visita cada 5 minutos la demo de [Site Viewer Lite](https://site-viewer-lite.onrender.com) para que el plan gratuito de Render no la duerma tras 15 minutos sin tráfico.

Apagar y encender:

```bash
gh workflow disable keep-awake.yml -R Jhorguen/site-viewer-lite-keepalive
gh workflow enable keep-awake.yml -R Jhorguen/site-viewer-lite-keepalive
```
