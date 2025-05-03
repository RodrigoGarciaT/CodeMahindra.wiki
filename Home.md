# 🧠 CodeMahindra Wiki

¡Bienvenido al wiki oficial de **CodeMahindra**!  
Esta plataforma gamificada está diseñada para que los usuarios mejoren sus habilidades de programación mediante desafíos interactivos, rankings, recompensas y colaboración en equipo.

---

## 📌 Índice General

- [Arquitectura del Sistema](#arquitectura-del-sistema)
- [Backend](#backend)
- [Frontend](#frontend)
- [Integraciones Clave](#integraciones-clave)
- [Flujo General de la Plataforma](#flujo-general-de-la-plataforma)
- [Pantallas de la Aplicación](#pantallas-de-la-aplicación)
- [Enlaces de Diseño](#enlaces-de-diseño)

---

## 🏗️ Arquitectura del Sistema

- **Modelo:** Cliente - Servidor  
- **Tecnologías:** PostgreSQL + FastAPI + React (Vite)  
- **Patrones:** RESTful API, MVC, JWT para autenticación  

---

## 🛠️ Backend

- **Base de Datos:** PostgreSQL  
- **Endpoints principales:** `UserData`, `Stats`, `Challenge`, `Problems`, `Judge0`, `Webhooks`  
- **Seguridad:** JWT + Google Cloud Auth  
- **Despliegue:** Backend en Vercel, base de datos en servidor externo  

---

## 🎨 Frontend

- **Tecnologías:** React + Vite + TailwindCSS + TypeScript  
- **Componentes clave:** Home, Login, Dashboard, Perfil, Ranking, Tienda  
- **Despliegue:** Vercel con integración continua via GitHub  

---

## 🔗 Integraciones Clave

- **GitHub Webhooks:** Ranking por PRs  
- **Jira Webhooks:** Sincronización de tareas  
- **SonarQube:** Revisión de calidad de código  
- **Judge0:** Evaluación automática de código  

---

## 🔄 Flujo General de la Plataforma

1. Inicio de sesión
2. Visualización y resolución de tareas/desafíos
3. Evaluación automática (Judge0, SonarQube)
4. Actualización de estadísticas, puntos y ranking
5. Recompensas y feedback

---

## 🖼️ Pantallas de la Aplicación

- **Landing Page:** Introducción gamificada
- **Login:** Acceso seguro
- **Dashboard:** Progreso del usuario y del equipo
- **Lista de Problemas:** Filtros por tema/dificultad
- **Ranking y Logros:** Comparación y podio interactivo
- **Perfil de Usuario/Equipo:** Métricas detalladas
- **Pull Requests:** Estado y revisión de contribuciones
- **Tareas:** Vista Kanban integrada con Jira
- **Ambiente de Resolución:** Editor de código interactivo
- **Tienda:** Recompensas por puntos
- **Admin Dashboard:** Gestión de usuarios, problemas y tienda

---

## 🧩 Enlaces de Diseño

- 🎨 [Figma - Mockups Interactivos](https://www.figma.com/proto/aqOOS9XIbjjoElf8ghzyfE/Codemahindra?node-id=0-1)

---

> Para mayor detalle, consulta los documentos técnicos en la sección `/docs` del repositorio o en los apartados individuales del wiki.