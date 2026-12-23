# Decisiones de arquitectura

## 001: App Service en lugar de una máquina virtual

**Contexto:** la aplicación de inventario necesita estar disponible y la administra un equipo pequeño.

**Decisión:** usar Azure App Service.

**Razones:** Azure administra el sistema operativo y sus parches, ofrece HTTPS y permite escalar.

**Sacrificio:** menos control sobre el servidor que con una VM.
