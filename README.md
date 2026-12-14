### Hola, soy Álvaro 👋

Estudiante de **2.º de ASIR** (Administración de Sistemas Informáticos en Red).
Me interesa la administración de sistemas Linux, las redes, la seguridad
perimetral y automatizar lo que se repite con Python y contenedores.

- 🔭 Ahora mismo: desplegando servicios en **Kubernetes** con k3d y pipelines de CI.
- 🌱 Aprendiendo: Helm, observabilidad con Prometheus y hardening de Linux.
- 📫 Cómo contactarme: [GitHub](https://github.com/HolaSoyAlvaro54)

---

### Proyectos destacados

#### [mini-nortelog-k8s](https://github.com/HolaSoyAlvaro54/mini-nortelog-k8s) 🚚

NorteLog (empresa ficticia) desplegada en un clúster local de Kubernetes con
**k3d**: 1 servidor y 2 agentes.

- Web con nginx, seguimiento de envíos con `traefik/whoami`, PostgreSQL con PVC
  de 1 GiB y Adminer, todo tras un Ingress de Traefik.
- Clúster como código (`k3d/cluster.yaml`), Kustomize, Makefile de ciclo de vida
  y secretos fuera de Git.
- Pipeline en GitHub Actions que valida los manifiestos y **despliega en un k3d
  limpio** en cada PR.
- Siete pruebas documentadas con capturas reales: autorreparación, reparto de
  carga, escalado, rollout y vuelta atrás, caída de un nodo, persistencia y
  reconstrucción desde cero en 214 s.

[![CI](https://github.com/HolaSoyAlvaro54/mini-nortelog-k8s/actions/workflows/ci.yml/badge.svg)](https://github.com/HolaSoyAlvaro54/mini-nortelog-k8s/actions/workflows/ci.yml)

#### [k8s-labs](https://github.com/HolaSoyAlvaro54/k8s-labs) 📚

Laboratorio de Kubernetes con una biblioteca municipal: Kustomize, ConfigMaps,
volúmenes y un Makefile para levantar y destruir el entorno.

---

### Herramientas con las que trabajo

![Linux](https://img.shields.io/badge/Linux-333?logo=linux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![k3s](https://img.shields.io/badge/K3s-FFC61C?logo=k3s&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

---

<sub>Los proyectos de este perfil son trabajos de clase y laboratorios
personales; las empresas y los datos que aparecen en ellos son ficticios.</sub>