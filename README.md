<div align="center">

## Hola, soy Brandon Duarte

**Desarrollador de software** · IA aplicada y seguridad

Ingeniería de Ejecución en Computación e Informática · USACH · Santiago, Chile

[![Ver mi portafolio](https://img.shields.io/badge/Ver_mi_portafolio-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://brandon-duarte.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brandon-lee-duarte-miranda)

</div>

Desarrollador de software con un año de experiencia en CITIAPS (USACH), enfocado en **IA aplicada y seguridad**. Trabajo con asistentes conversacionales RAG (LangChain, FAISS, embeddings, LLM), APIs REST en Java/Spring Boot, Go y Python/FastAPI, y pipelines DevSecOps en Jenkins. Actualmente curso mi Trabajo de Título sobre reforzamiento de la red de salud pública frente al ACV isquémico. Titulación prevista: marzo de 2027.

---

###  Proyecto destacado

#### Guía Digital Adulto Mayor — Asistente de salud con arquitectura RAG
> Plataforma web educativa de uso seguro de IA para personas mayores · Equipo de 3 desarrolladores · USACH – Hospital de Urgencia Asistencia Pública (HUAP)

Construí el **stack de IA del asistente**: detección de emergencias y de crisis de salud mental antes de llamar al LLM, whitelist semántica con FAISS y recuperación sobre base de conocimiento, con LangChain, embeddings locales en español y LLM vía Groq con modelo de respaldo. Las consultas frecuentes no pasan por el LLM.

Encontré y corregí una **inyección de prompt** que lograba que el asistente indicara una dosis en 2 de cada 3 intentos: limpieza de la pregunta, regla en el prompt, control de dosis en la respuesta y pruebas automáticas.

**Stack del proyecto:**

- **IA:** LangChain · FAISS · embeddings locales en español con `sentence-transformers` · LLM vía Groq con modelo de respaldo · calibración de umbrales de distancia para reducir falsos positivos
- **Backend:** Python 3.12 · FastAPI · PostgreSQL · SQLAlchemy · Alembic · OAuth + JWT
- **Frontend:** Next.js 16 · React 19 · TypeScript · TailwindCSS · panel de administración y accesibilidad para adultos mayores
- **Infraestructura:** Docker Compose · Nginx con TLS · despliegue en servidor propio · CI en GitHub Actions

Detección de crisis de salud mental y documentación de traspaso técnico al hospital.

**Mi aporte**, en un equipo de 3: el stack de IA del asistente, su backend en Python 3.12 / FastAPI (PostgreSQL, SQLAlchemy) y parte del frontend en Next.js 16 y React 19, con accesibilidad para adultos mayores.

---

### 🔓 Proyectos con código público

| Proyecto | Descripción | Stack |
|---|---|---|
| [**VulnCheck — Gestión histórica de vulnerabilidades**](https://github.com/Brandon-Duarte/DevSecOps---Wazuh) | Ingesta de vulnerabilidades desde un SIEM Wazuh como serie histórica, que marca cada hallazgo como nuevo, persistente o remediado. Escritura por lotes a memoria constante: **3.557 registros/s, medidos con 35 mil registros**. Pipeline DevSecOps de 13 etapas en Jenkins: detectó tres vulnerabilidades críticas en el Tomcat que trae Spring Boot y, tras subir la versión, el escaneo siguiente confirmó cero críticas. | Java 17 · Spring Boot 4 · PostgreSQL 16 · React 19 · Docker · Jenkins · Gitleaks · Trivy · OWASP Dependency-Check · SonarQube · OWASP ZAP |
| [**ToolRent**](https://github.com/Brandon-Duarte/Toolrent) | API REST de 9 entidades con préstamos, multas automáticas por mora, kardex y reportes. Autorización por roles con Keycloak (JWT). | Java 17 · Spring Boot 3.5 · PostgreSQL · React 19 · Keycloak · JUnit 5 · Docker Compose |

---

### 🎓 Trabajo académico y profesional

Proyectos universitarios y laborales con código privado:

| Proyecto | Descripción | Stack |
|---|---|---|
| **Trabajo de Título** *(en curso)* | Optimización binaria de 3 objetivos en conflicto cobertura por riesgo, tiempo de traslado y costo con NSGA-II sobre 2.371 zonas censales y 193 recintos candidatos. Evaluación con hipervolumen, ε aditivo e IGD⁺ frente a 4 métodos de referencia. | Python · pymoo · Pyomo/HiGHS · GeoPandas · OpenRouteService |
| **Plataforma SDT** — CITIAPS USACH | Módulo de buzón de requerimientos sobre API heredada, asignación automática por mínima carga, endurecimiento de seguridad (roles, ClamAV, auditoría) y panel administrativo. | Go (Gin) · MongoDB · Redis · Nuxt 3 · Vuetify · Docker |

---

### 🛠️ Stack

**Lenguajes**

![Python, Java, Go, TypeScript, JavaScript, C](https://skillicons.dev/icons?i=py,java,go,ts,js,c)

**IA y datos**

`RAG` · `LangChain` · `FAISS` · `embeddings` · `sentence-transformers` · `LLM vía Groq` · `NSGA-II / pymoo` · `optimización multiobjetivo` · `NumPy` · `pandas` · `GeoPandas`

**Backend**

![FastAPI, Spring Boot, PostgreSQL, MongoDB, Redis](https://skillicons.dev/icons?i=fastapi,spring,postgres,mongodb,redis)

`API REST` · `Gin (Go)` · `JPA/Hibernate` · `SQLAlchemy` · `JWT` · `OAuth2` · `Keycloak`

**Frontend**

![React, Next.js, Nuxt 3, TailwindCSS, Vuetify](https://skillicons.dev/icons?i=react,nextjs,nuxtjs,tailwind,vuetify)

**DevOps, seguridad y herramientas**

![Docker, Nginx, Jenkins, GitHub Actions, Git, GitHub, Linux, Vercel](https://skillicons.dev/icons?i=docker,nginx,jenkins,githubactions,git,github,linux,vercel)

`Gitleaks` · `Trivy` · `OWASP Dependency-Check` · `SonarQube` · `OWASP ZAP` · `Wazuh (SIEM)` · `pytest` · `JUnit 5` · `Mockito` · `WSL2`

---

### 📫 Contacto

[![Email](https://img.shields.io/badge/brandon.duarte.dev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:brandon.duarte.dev@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brandon-lee-duarte-miranda)
[![Portafolio](https://img.shields.io/badge/Portafolio-4F46E5?style=flat-square&logo=vercel&logoColor=white)](https://brandon-duarte.vercel.app)
