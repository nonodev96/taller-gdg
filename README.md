# Taller GDG — Introducción a la IA con contenedores de alta eficiencia

Material del taller de [GDG Jaén](https://gdg.community.dev/) sobre **Docker**, **NVIDIA Container Toolkit** y el despliegue de entornos de IA: PyTorch, TensorFlow, RAPIDS, Ollama, Open WebUI, Dev Containers y Traefik.

Impartido por **Antonio Mudarra Machuca**, investigador en la Universidad de Jaén (grupo [SIMIDAT](https://simidat.ujaen.es/) · [DaSCI](https://dasci.es/)).

![Arquitectura de contenedores](./parte-1/assets/architecture-containers.png)

## Estructura del repositorio

El taller se imparte en dos sesiones independientes. Cada una vive en su propia carpeta y es autocontenida: diapositivas, imágenes, `docker-compose.yml`, `.devcontainer/` y `.vscode/` propios.

| Carpeta                 | Sesión  | Contenido                                                                                         |
| ------------------------ | ------- | --------------------------------------------------------------------------------------------------- |
| [`parte-1/`](./parte-1) | Parte 1 | Docker, NVIDIA CUDA/Container Toolkit, contenedores con GPU (PyTorch, TensorFlow, RAPIDS), Ollama + Open WebUI |
| [`parte-2/`](./parte-2) | Parte 2 | Dev Containers (VS Code), Traefik + ModSecurity (WAF), continuación de Ollama/Open WebUI |

## Diapositivas (Marp)

Las diapositivas de cada parte son el propio `README.md` de la carpeta, escritas en Markdown con [Marp](https://marp.app/) (front-matter `marp: true`).

- **VS Code**: instala la extensión [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) y abre `parte-1/README.md` o `parte-2/README.md` en modo presentación.
- **CLI** con [`@marp-team/marp-cli`](https://github.com/marp-team/marp-cli):

  ```bash
  npx @marp-team/marp-cli parte-1/README.md -o parte-1/README.pdf
  npx @marp-team/marp-cli parte-2/README.md -o parte-2/README.pdf
  ```

## Requisitos

- Docker Engine / Docker Desktop + Docker Compose
- GPU NVIDIA + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) (recomendado para los ejemplos con GPU)
- VS Code + extensión [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (para `.devcontainer/`)
- VS Code + extensión [Marp](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) (para ver las diapositivas)

## Puesta en marcha rápida

```bash
# Parte 1 (el .env ya incluye valores de ejemplo)
cd parte-1
docker compose up -d

# Parte 2 (plantilla de variables de entorno)
cd parte-2
cp env .env
docker compose up -d
```

Consulta el `README.md` de cada parte para el detalle paso a paso.
