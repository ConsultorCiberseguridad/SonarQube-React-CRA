
<div align="center">

# 🛡️ Pipeline CI/CD Local: DevSecOps con SonarQube & React

[![Estado del Pipeline](https://img.shields.io/badge/Pipeline-Operativo%20%26%20Funcional-2ea44f?style=for-the-badge&logo=githubactions&logoColor=white)](../../actions)
[![Runner](https://img.shields.io/badge/Runner-Self--Hosted%20Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-requisitos-y-entorno-local)
[![SonarQube](https://img.shields.io/badge/SonarQube-Quality%20Gate%20Activo-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)](#-control-de-calidad-y-seguridad-quality-gate)
[![Node.js](https://img.shields.io/badge/Node.js-v20-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](#-requisitos-y-entorno-local)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#-arquitectura-del-flujo)
[![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](#-despliegue-y-resultados)

**Análisis estático de código (SAST) automatizado con SonarQube antes de la compilación, bloqueo preventivo mediante Quality Gate, auditoría de dependencias y despliegue continuo en GitHub Pages.**

</div>

---

## 📌 Descripción General

Este proyecto implementa un flujo **DevSecOps** de Integración Continua y Despliegue Continuo (**CI/CD**) ejecutado sobre un **runner `self-hosted` en Windows**.

El pipeline prioriza el enfoque *Shift-Left Security*: antes de compilar la aplicación React o publicar cambios en producción, el código fuente es evaluado contra una instancia local de **SonarQube**. Si el proyecto no cumple con las condiciones definidas en el **Quality Gate**, la ejecución se detiene automáticamente e impide tanto la generación del build como el despliegue en **GitHub Pages**.

> [!IMPORTANT]
> **Control Preventivo antes del Build (`-Dsonar.qualitygate.wait=true`):** El escáner de SonarQube espera el dictamen del servidor local antes de avanzar. Si el **Quality Gate** falla por vulnerabilidades, *Security Hotspots* sin revisar o incidencias críticas, el pipeline aborta la ejecución y **bloquea la compilación y el despliegue a la rama `gh-pages`**.

---

## 🔄 Arquitectura del Flujo

```mermaid
flowchart TD
    A[🚀 Push a main o Ejecución Manual] --> B[💻 Runner Self-Hosted Windows]
    B --> C[📦 Checkout + Node v20 + npm ci]
    C --> D{🔍 SonarQube Scanner<br/>Quality Gate Wait}
    
    D -- "❌ Quality Gate Failed" --> E[🛑 Pipeline Detenido<br/>Build y Deploy Bloqueados]
    D -- "✅ Quality Gate Passed" --> F[📋 Auditoría npm audit<br/>Reporte informativo]
    F --> G[⚛️ Build de Producción React<br/>npm run build]
    G --> H[🌐 Publicación en rama gh-pages<br/>peaceiris/actions-gh-pages]
    H --> I[🟢 Sitio Activo en GitHub Pages]

    style A fill:#1f6feb,stroke:#58a6ff,color:#fff
    style D fill:#9e6a03,stroke:#d29922,color:#fff
    style E fill:#b62324,stroke:#f85149,color:#fff
    style F fill:#30363d,stroke:#8b949e,color:#fff
    style I fill:#238636,stroke:#3fb950,color:#fff
```

---

## ⚙️ Etapas del Workflow (`.github/workflows/`)

1. **Obtención del código (`actions/checkout@v4`):** descarga el historial completo (`fetch-depth: 0`) necesario para que SonarQube calcule métricas sobre código nuevo y blame.
2. **Preparación del entorno (`actions/setup-node@v4` + `npm ci`):** configura **Node.js v20** e instala las dependencias exactas definidas en `package-lock.json` mediante `cmd`.
3. **Análisis SAST y Quality Gate (`SonarSource/sonarqube-scan-action@master`):** ejecuta el análisis estático conectándose al servidor local de SonarQube con `skipSignatureVerification: true` y `-Dsonar.qualitygate.wait=true`.
4. **Auditoría de dependencias (`npm audit`):** genera un reporte informativo de vulnerabilidades de severidad alta (`--audit-level=high || ver>nul`) sin interrumpir el flujo por dependencias transitivas de desarrollo de `react-scripts`.
5. **Compilación de producción (`npm run build`):** genera los artefactos optimizados de React en la carpeta `./build`.
6. **Despliegue continuo (`peaceiris/actions-gh-pages@v3`):** publica el contenido compilado de `./build` en la rama `gh-pages` (`force_orphan: true`) para su publicación en **GitHub Pages**.

---

## 🛠️ Requisitos y Entorno Local

* **Sistema Operativo y Runner:** Windows con GitHub Actions Runner configurado como `self-hosted`.
* **Servidor SonarQube Local:** instancia operativa y accesible desde el runner, con un **Quality Gate** asignado al proyecto.
* **Runtime:** Node.js **v20** y `npm` instalados en el entorno.
* **Secretos configurados en GitHub (`Settings -> Secrets and variables -> Actions`):**
  * `SONAR_TOKEN`: token de autenticación generado en SonarQube para el proyecto.
  * `SONAR_HOST_URL`: URL local de acceso al servidor SonarQube (por ejemplo, `http://localhost:9000`).

---

## 🛡️ Control de Calidad y Seguridad (Quality Gate)

Para garantizar que ningún código inseguro llegue a producción, el proyecto utiliza un **Quality Gate** en SonarQube configurado para bloquear el flujo ante hallazgos relevantes:

* **Vulnerabilities:** bloqueo si se detectan nuevas vulnerabilidades (`> 0`).
* **Security Hotspots:** revisión obligatoria antes de aprobar el paso a compilación.
* **Incidencias de severidad Alta / Crítica / Blocker:** umbral estricto que detiene el pipeline en el paso `Run SonarQube Scanner (Before Build)`.

---

## 🌐 Despliegue y Resultados

Una vez superado el **Quality Gate** y completado `npm run build`, el workflow actualiza automáticamente la rama `gh-pages` con los archivos estáticos listos para producción.

* **Rama de publicación:** `gh-pages` (`/ (root)`).
* **Configuración en `package.json`:** campo `"homepage"` apuntando a la URL pública del repositorio en GitHub Pages (`https://consultorciberseguridad.github.io/SonarQube-React-CRA`).
