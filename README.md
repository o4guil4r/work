# 🚀 Portafolio de Arquitectura Cloud, IA Aplicada & Desarrollo

Repositorio centralizado con demostraciones técnicas, arquitecturas y soluciones end-to-end construidas sobre **Google Cloud Platform (GCP)**, **Inteligencia Artificial Generativa (RAG / Agentes)** y desarrollo **Full-Stack**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar%20en%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/o4guil4r/)

---

## 🛠️ Stack & Competencias Principales

| Dominio | Tecnologías y Herramientas |
| :--- | :--- |
| **Cloud & Infraestructura** | Google Cloud Platform (Cloud Run, BigQuery, Firestore, VPC, IAM), Terraform, Docker |
| **IA Generativa & Datos** | Vertex AI, Gemini, Arquitecturas RAG, Agentes Autónomos, MCP, Python |
| **Desarrollo Full-Stack** | Next.js (React), Node.js, PostgreSQL, APIs REST |
| **DevOps & Automatización** | CI/CD, Git / GitHub, Bash / CLI, Infrastructure as Code (IaC) |

---

## 📂 Proyectos Personales (Demos Funcionales)

1. [Sistema de Administración Inmobiliaria](#1--sistema-de-administración-inmobiliaria)
2. [Registro Médico Digital](#2--registro-médico-digital)
3. [Agente Asistente Inteligente (RAG / Automatización)](#3--agente-asistente-inteligente)
4. [Sistema de Gestión para Fábrica / Producción](#4--sistema-de-gestión-para-fábrica)
5. [Plataforma de Gestión de Viajes](#5--plataforma-de-gestión-de-viajes)

---

## 1. 🏢 Sistema de Administración Inmobiliaria

Plataforma web integral diseñada para centralizar la gestión de portafolios inmobiliarios, control de contratos de arrendamiento, seguimiento de cobranza y administración de inquilinos, incorporando asistencia inteligente para consultas operativas.

### 🎥 Demostración
> https://github.com/user-attachments/assets/ab5b2142-0511-49f4-b8fb-f340e572fd6a

### 🏗️ Arquitectura y Aspectos Técnicos
* **Arquitectura Desacoplada:** Separación clara entre la interfaz de usuario, la capa de servicios API y la persistencia relacional.
* **Despliegue Serverless:** Contenedorización con **Docker** y ejecución escalable bajo demanda en **Google Cloud Run**.
* **Asistencia Operativa:** Integración de modelos generativos para consulta rápida de estatus de propiedades y contratos.

### 💻 Stack Utilizado
`Next.js` · `React` · `PostgreSQL` · `Python / Node.js` · `Docker` · `Google Cloud Run` · `Vertex AI / Gemini`

---

### 2. 🏥 Registro Médico Digital
*(Próximamente — Video demo y ficha técnica en preparación)*
* **Descripción:** Aplicación web para la gestión de expedientes clínicos, historial de consultas y seguimiento de pacientes con enfoque en integridad de datos y usabilidad médica.
* **💻 Stack:** `Next.js` · `React` · `PostgreSQL` · `Node.js`

---

### 3. 🤖 Agente Asistente Inteligente
*(Próximamente — Video demo y diagrama de flujo en preparación)*
* **Descripción:** Asistente conversacional basado en arquitectura RAG (Retrieval-Augmented Generation) para consulta documental automatizada y ejecución de tareas asistidas por IA.
* **💻 Stack:** `Python` · `Vertex AI / Gemini` · `RAG` · `Vector Search`

---

### 4. 🏭 Sistema de Gestión para Fábrica
*(Próximamente — Video demo y ficha técnica en preparación)*
* **Descripción:** Sistema orientado al control operativo, seguimiento de procesos de producción, inventarios y trazabilidad en planta.
* **💻 Stack:** `Next.js / React` · `PostgreSQL` · `Docker`

---

### 5. ✈️ Plataforma de Gestión de Viajes
*(Próximamente — Video demo y ficha técnica en preparación)*
* **Descripción:** Aplicación para planificación de itinerarios, control de reservas y organización logística de viajes.
* **💻 Stack:** `Next.js / React` · `APIs REST` · `Cloud Run`

---

## 🔒 Experiencia Enterprise & Proyectos bajo NDA

> *Nota: Por acuerdos de confidencialidad (NDA), no se publican repositorios de código, capturas ni demostraciones de los siguientes sistemas. Se detallan únicamente los retos arquitectónicos, el impacto operativo y las tecnologías implementadas.*

### 🌐 Recuperación de Gobierno de Red en GCP mediante IaC (2026)
* **Reto:** Retomar y estandarizar el control de infraestructura de **más de 20 proyectos de red en Google Cloud Platform** tras dos años sin mantenimiento en código, generando drift crítico entre lo desplegado y el estado deseado.
* **Solución & Ejecución:** Diseño e implementación de una estrategia de remediación y adopción de Infrastructure as Code (IaC) ejecutada de forma granular **por proyecto y por ambiente**. Se estructuraron módulos reutilizables de Terraform, archivos `tfvars` estandarizados y un pipeline de scripts automatizados en Python/Bash para **prerequisitos, ejecución controlada y validación post-despliegue**.
* **Impacto:** Restablecimiento total de la gobernanza de red y eliminación de bloqueos críticos, habilitando la continuidad y aceleración del proyecto estratégico de migración de **Landing Zone 1 (LZ1) a Landing Zone 2 (LZ2)**.
* **Stack:** `Terraform` · `Python` · `GCP Networking (Shared VPC, Subnets, Firewall, Routes)` · `Bash` · `IaC Modular`

### 🤖 Toolset de Automatización con Agentes IA & Analítica Cloud (2026)
* **Reto:** Reducir la carga operativa manual y los errores humanos en la generación de entregables técnicos, inventarios y configuraciones de infraestructura durante procesos complejos de migración cloud.
* **Solución & Colaboración:** Co-creación y desarrollo activo (**400+ commits personales**) de un ecosistema de herramientas internas basadas en agentes de IA y protocolos de contexto (**MCP**) conectados directamente a datos analíticos en **BigQuery**.
* **Capacidades:** Generación automatizada de registros de configuración, documentos de diseño técnico, anexos de reglas de firewall, inventarios de despliegue y archivos `terraform.tfvars`, respaldados por pruebas de regresión en CI.
* **Stack:** `Claude Code` · `MCP (Model Context Protocol)` · `BigQuery` · `Python` · `Terraform` · `CI/CD` · `Git`

### 🧭 Cloud Assessment, Mapeo de Dependencias & Migración LZ1 → LZ2 (2025 – 2026)
* **Reto:** Evaluar, planificar y ejecutar la transición de un portafolio empresarial de **más de 60 aplicaciones** (incluyendo cargas críticas de desempeño y biometría) desde una arquitectura legado (LZ1) hacia una nueva Landing Zone (LZ2).
* **Solución:** Participación clave en la fase de *Cloud Assessment* y desarrollo de pipelines de extracción de datos (Cloud Asset Inventory, VPC Flow Logs y configuraciones de firewall) hacia **BigQuery** para descubrir dependencias reales entre servicios, definir olas de migración y asegurar la gobernanza de identidad y seguridad.
* **Stack:** `Google Cloud Platform` · `BigQuery` · `Cloud Asset Inventory` · `VPC Flow Logs` · `IAM` · `Python`

### 🔐 Plataforma de Verificación de Identidad (KYC) con Biometría e IA
* **Alcance:** Diseño, despliegue y generalización multi-cliente de una solución automatizada de validación de identidad para entornos regulados, integrando análisis documental con IA generativa, validación biométrica y reglas de negocio en tiempo real.
* **Arquitectura:** Microservicios serverless altamente disponibles con persistencia NoSQL y aprovisionamiento automatizado mediante Infrastructure as Code.
* **Stack:** `Vertex AI` · `Gemini` · `Google Cloud Run` · `Firestore` · `Terraform` · `Python`

---

## 📫 Contacto

¿Te interesa profundizar en la arquitectura de alguno de estos proyectos o explorar colaboraciones?

* **LinkedIn:** [linkedin.com/in/o4guil4r](https://www.linkedin.com/in/o4guil4r/)
* **GitHub:** [@o4guil4r](https://github.com/o4guil4r)