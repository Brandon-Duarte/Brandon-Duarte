## Hola, soy Brandon Duarte 👋

**Desarrollador de software** · Ingeniería de Ejecución en Computación e Informática, Universidad de Santiago de Chile (USACH) · Santiago, Chile

Trabajo en **full-stack e IA aplicada**: asistentes conversacionales con arquitectura RAG, APIs REST en Java, Go y Python, y optimización multiobjetivo con algoritmos evolutivos. Actualmente curso mi Seminario de Título sobre reforzamiento de la red de salud pública frente al ACV isquémico.

---

### 🚀 Proyecto destacado

#### [Guía Digital Adulto Mayor](https://github.com/HIN0/Guia_Digital_AdultoMayor) — Asistente de salud con arquitectura RAG
> Plataforma educativa de uso seguro de IA para personas mayores · USACH – Hospital de Urgencia Asistencia Pública (HUAP) · Equipo de 3 desarrolladores

Asistente conversacional de salud construido desde cero con un **pipeline híbrido de tres niveles** —whitelist semántica con FAISS, recuperación sobre base de conocimiento y guardrail de fuera de alcance— que resuelve las consultas frecuentes sin invocar el LLM.

- **IA:** LangChain · FAISS · embeddings locales en español con `sentence-transformers` · LLM vía Groq (Llama 3) con modelo de respaldo · calibración de umbrales de distancia L2² para reducir falsos positivos
- **Backend:** Python 3.12 · FastAPI · PostgreSQL · SQLAlchemy · Alembic · OAuth + JWT
- **Frontend:** Next.js 16 · React 19 · TypeScript · TailwindCSS · panel de administración y accesibilidad para adultos mayores
- **Infraestructura:** Docker Compose · Nginx con TLS · despliegue en servidor propio · CI en GitHub Actions

Detección de crisis de salud mental, corrección de 7 vulnerabilidades de auditoría y documentación de traspaso técnico al hospital.

**Mi aporte:** stack de IA completo (RAG, embeddings, guardrails), backend FastAPI y parte del frontend — [48 commits en `main`](https://github.com/HIN0/Guia_Digital_AdultoMayor/commits/main?author=Brandon-Duarte).

---

### 🧩 Otros repositorios

#### [iv-pkgo](https://github.com/ClMacher/iv-pkgo) — Calculadora de IVs para Pokémon GO
Aplicación web que precalcula y rankea combinaciones de IVs por liga. Interfaz de selección con teclado y escala, filtros de ranking, búsqueda con historial y sprites/íconos de tipos servidos localmente.
**React 19 · TypeScript · Vite · Oxlint** · scripts Node para ingesta del *game master* y precómputo de rankings.

---

### 🎓 Trabajo académico y profesional

Proyectos desarrollados en contexto universitario y laboral cuyo código no es público:

| Proyecto | Descripción | Stack |
|---|---|---|
| **Seminario de Título** *(en curso)* | Optimización binaria de 3 objetivos en conflicto —cobertura por riesgo, tiempo de traslado y costo— con NSGA-II sobre 2.371 zonas censales y 287 centros de atención primaria. Evaluación con hipervolumen, ε aditivo e IGD⁺ frente a 4 métodos de referencia. | Python · pymoo · Pyomo/HiGHS · GeoPandas · OpenRouteService |
| **Plataforma SDT** — CITIAPS USACH | Módulo de buzón de requerimientos sobre API heredada, asignación automática por mínima carga, endurecimiento de seguridad (roles, ClamAV, auditoría) y panel administrativo. | Go (Gin) · MongoDB · Redis · Nuxt 3 · Vuetify · Docker |
| **Gestión histórica de vulnerabilidades** | Ingesta desde SIEM Wazuh como serie histórica con streaming y escritura por lotes a memoria constante: **3.557 registros/s sobre 6,4 M de filas**. | Java 21 · Spring Boot · PostgreSQL 16 · React 19 · Jenkins · SonarQube |
| **ToolRent** | API REST sobre 9 entidades: préstamos con validación de elegibilidad, multas por mora, kardex de inventario y reportes. Autorización por roles con Keycloak. | Java 17 · Spring Boot 3.5 · PostgreSQL · Keycloak · JUnit 5 |

---

### 🛠️ Stack

**Lenguajes**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**IA y datos**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
`RAG` · `embeddings` · `sentence-transformers` · `NSGA-II / pymoo` · `optimización multiobjetivo` · `GeoPandas`

**Backend**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat&logo=gin&logoColor=white)
`API REST` · `JPA/Hibernate` · `SQLAlchemy` · `JWT` · `OAuth2` · `Keycloak`

**Frontend**
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt_3-00DC82?style=flat&logo=nuxtdotjs&logoColor=white)
![Tailwind](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

**Datos, DevOps y seguridad**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat&logo=sonarqubeserver&logoColor=white)
`pytest` · `JUnit 5` · `Mockito` · `Linux / WSL2` · `Wazuh (SIEM)`

---

### 📫 Contacto

[![Email](https://img.shields.io/badge/brandon.duarte@usach.cl-D14836?style=flat&logo=gmail&logoColor=white)](mailto:brandon.duarte@usach.cl)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/AJUSTA)
