<div align="center">
  <h1>Facundo Martín Girardi</h1>
  <p>
    <strong>Tech Lead · Backend en Go & Python · Cloud (GCP / AWS) · IA aplicada</strong><br/>
    15 años construyendo y operando sistemas financieros críticos.<br/>
    Hoy me enfoco en llevar plataformas mainframe a la nube con Go, Python e Inteligencia Artificial.
  </p>

  <p>
    <a href="https://linkedin.com/in/facundo-girardi" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:facundogirardi@gmail.com" target="_blank">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://storage.googleapis.com/cv-facundo-2026/CV-Facundo-Girardi.pdf?v=20270101-4" target="_blank">
      <img src="https://img.shields.io/badge/CV-PDF-2E7D32?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNCAySDZhMiAyIDAgMCAwLTIgMnYxNmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJWOHoiLz48cGF0aCBkPSJNMTQgMnY2aDYiLz48cGF0aCBkPSJNOCAxM2g4TTggMTdoNSIvPjwvc3ZnPg==" alt="CV" />
    </a>
  </p>
</div>

---

### 👨‍💻 Sobre mí

- 🏦 **Tech Lead en Banco de la Nación Argentina.** Antes trabajé en Prisma Medios de Pago y Groupe PSA: equipos, operación 24x7 y sistemas de misión crítica.
- 🐹 **Go** para servicios backend, APIs REST y procesos batch de alto volumen; **Python** para automatización, APIs con FastAPI y tooling de IA; **Rust** para herramientas de alto rendimiento.
- ☁️ **Cloud (GCP):** Cloud Run, Eventarc, BigQuery, Cloud Storage, Cloud SQL, Kubernetes e infraestructura como código con **Terraform**; CI/CD con despliegues sin claves (Workload Identity Federation).
- 🔄 **Modernización de sistemas:** migraciones incrementales (Strangler Fig, shadow traffic, canary) de batch y online mainframe a servicios Go en la nube, sin big bang, con datos comparados en producción y pruebas de regresión automáticas antes de cada pase.
- 🤖 **IA aplicada:** LLMs (Claude), agentes y servidores **MCP** para acelerar la modernización de código legacy (Natural/ADABAS, COBOL, JCL).
- 🎓 Licenciado en Gestión de Tecnología de la Información (UADE) · Machine Learning (Stanford) · Scrum Master & Product Owner.

---

### 🚀 Proyectos destacados

> Todos con CI en GitHub Actions; los que tienen demo corren en **Cloud Run** con escala a cero y despliegue sin claves (Workload Identity Federation), dentro de la capa gratuita de GCP.

**🔄 Modernización de sistemas**

| Proyecto | Descripción | Stack |
|---|---|---|
| [**modernization-radar**](https://github.com/facundogirardi/modernization-radar) | Analiza fuentes Natural, COBOL y JCL y arma el plan de migración: grafo de llamadas, linaje de datos entre jobs y programas, complejidad vs. acoplamiento, código muerto y **olas de migración** (qué migrar ya, qué envolver con API, qué rediseñar, qué retirar). [**Demo en vivo**](https://modernization-radar-copognmqpa-uc.a.run.app/#ejemplo) | Go · TypeScript · Cloud Run |
| [**strangler-proxy**](https://github.com/facundogirardi/strangler-proxy) | Proxy para migrar sistemas legacy con el patrón **Strangler Fig**: *shadow traffic* con diff semántico de respuestas JSON, canary *sticky* por cliente, fallback automático, métricas Prometheus y un dashboard que recomienda cuándo promover cada ruta. [**Demo en vivo**](https://strangler-proxy-copognmqpa-uc.a.run.app/_strangler/) | Go · Cloud Run · Prometheus |
| [**legacy2go-ai**](https://github.com/facundogirardi/legacy2go-ai) | Traduce Natural, COBOL y JCL a Go idiomático usando Claude. CLI + API HTTP, validación con `go/format`, despliegue en Cloud Run. | Go · LLM · Docker |
| [**gcp-mainframe-ingest**](https://github.com/facundogirardi/gcp-mainframe-ingest) | Pipeline serverless orientado a eventos: Cloud Storage → Eventarc → Cloud Run → BigQuery, con inserts idempotentes. Infra completa en Terraform con mínimo privilegio. | Go · Terraform · BigQuery |
| [**batch-reconcile**](https://github.com/facundogirardi/batch-reconcile) | Reconciliación *dual-run* batch (legacy vs. Go): claves, totales de control en centavos exactos (`int64`), SHA-256, tolerancias y `/metrics` Prometheus. | Go · CLI · Prometheus |
| [**mf-finops-sim**](https://github.com/facundogirardi/mf-finops-sim) | Simulador FinOps MSU/MIPS vs. GCP por ola de migración, ahorro anual estimado y mes de *break-even*. | Go · FinOps · CLI |
| [**cdc-outbox-lab**](https://github.com/facundogirardi/cdc-outbox-lab) | Laboratorio del patrón *Transactional Outbox* + consumidor idempotente, deduplicación, Dead Letter Queue (DLQ), replay y `trace_id`. | Go · Event-Driven |

**🧪 Calidad y operación mainframe**

| Proyecto | Descripción | Stack |
|---|---|---|
| [**natural-testlab**](https://github.com/facundogirardi/natural-testlab) | Pruebas de regresión para programas **Natural/Adabas**, batch y online: analiza el fuente, revisa el código, genera casos para cada validación, los ejecuta vía Zowe (con Adabas simulado), fija una **línea base** y compara campo por campo después de cada cambio. Genera documentación técnica y funcional (Word, PDF, Markdown) y muestra el impacto de un cambio en toda la aplicación. | Go · TypeScript · Zowe |
| [**batch-regression**](https://github.com/facundogirardi/batch-regression) | `batchdiff`: compara la salida de un batch **antes y después de un cambio** o de una migración a Go, campo por campo y por clave. Lee EBCDIC, zonado y COMP-3, ignora campos volátiles y devuelve códigos de salida y JSON para CI. | Go · CLI |
| [**batch-monitor**](https://github.com/facundogirardi/batch-monitor) | Tablero de corridas batch a partir de listados **JES2**: abends con causa probable, errores Natural/Adabas, duraciones, cumplimiento de **SLA** y detección de jobs que se están volviendo más lentos. [**Demo en vivo**](https://batch-monitor-copognmqpa-uc.a.run.app) | Go · TypeScript · Cloud Run |
| [**control-pases**](https://github.com/facundogirardi/control-pases) | Control de **pases a producción** mainframe (Natural, JCL, DDMs, data areas): separación de funciones, detección de conflictos, congelamientos, cálculo de riesgo, diffs, auditoría encadenada con hash, exportación CSV e integración con `natural-testlab` para exigir pruebas OK antes de enviar o aprobar. [**Demo en vivo**](https://control-pases-copognmqpa-uc.a.run.app) | Go · TypeScript · Cloud Run |
| [**matriz-conocimiento**](https://github.com/facundogirardi/matriz-conocimiento) | Matriz de conocimiento del equipo: **bus factor** por tema, personas clave, huecos por vacaciones y licencias en los próximos 90 días y plan de capacitación con mentores. [**Demo en vivo**](https://matriz-conocimiento-copognmqpa-uc.a.run.app) | Go · TypeScript · Cloud Run |

**🤖 Inteligencia Artificial**

| Proyecto | Descripción | Stack |
|---|---|---|
| [**mainframe-data-mcp**](https://github.com/facundogirardi/mainframe-data-mcp) | Servidor **MCP** remoto para agentes de IA: decodifica EBCDIC y COMP-3 con precisión decimal exacta, interpreta copybooks COBOL/Natural, decodifica registros, analiza JCL (linaje, lint, Mermaid) y genera structs Go. Los LLMs no son buenos haciendo esa aritmética: acá la hace código testeado. [**Demo en vivo**](https://mainframe-data-mcp-copognmqpa-uc.a.run.app) | Go · MCP · Cloud Run |
| [**mainframe-mcp**](https://github.com/facundogirardi/mainframe-mcp) | Servidor MCP que les da a los agentes de IA herramientas para analizar JCL: estructura, linaje de datasets, lint y documentación. | Python · MCP |
| [**legacy2go-evals**](https://github.com/facundogirardi/legacy2go-evals) | Harness determinístico de **LLM Evals** para migración legacy → Go: compilación, tests golden, exactitud campo por campo, costo y latencia (con y sin MCP). | Go · Evals · CLI |

**☁️ Cloud y productos full stack**

| Proyecto | Descripción | Stack |
|---|---|---|
| [**health-hub**](https://github.com/facundogirardi/health-hub) | Historia clínica familiar: estudios y PDFs, línea de tiempo médica y de evolución, controles (presión, peso, altura, glucemia…), 16 métricas con gráficos, importación de Google Fit (Takeout), **recetas y medicación de venta libre con alarmas de toma, stock automático de pastillas e historial de retiros/compras**, exportación CSV/JSON, usuarios con roles, auditoría y **app Android** nativa (Material 3, cámara). Seguridad: argon2id, bucket privado, IAM mínimo. [**Web**](https://health-hub-copognmqpa-uc.a.run.app) · [**Demo libre**](https://health-hub-demo-copognmqpa-uc.a.run.app) · [**App Android**](https://github.com/facundogirardi/health-hub/releases/latest/download/health-hub.apk) | Go · TypeScript · Kotlin · Firestore · GCS |
| [**gym-tracker**](https://github.com/facundogirardi/gym-tracker) | Rutinas, registro de entrenamientos con temporizador de descanso, progreso (1RM estimado, volumen, récords) y medidas corporales, para varios usuarios. **App Android que funciona sin conexión** y sincroniza al volver la señal (last-write-wins con borrados sincronizados). [**Web**](https://gym-tracker-copognmqpa-uc.a.run.app) · [**Demo libre**](https://gym-tracker-demo-copognmqpa-uc.a.run.app) · [**App Android**](https://github.com/facundogirardi/gym-tracker/releases/latest/download/gym-tracker.apk) | Go · TypeScript · Kotlin · Firestore |
| [**equipo-licencias**](https://github.com/facundogirardi/equipo-licencias) | App interna de equipo: licencias con días hábiles y feriados de Argentina, exportación **CSV**, días fijos y modalidad con fecha de vigencia, rangos de excepciones con motivo y auditoría, seguimiento **"Deben días"**, alertas de presencialidad y de **cupo de la oficina** con **configuración recomendada**, y calendario semanal/mensual. **App Android**. [**Web**](https://equipo-licencias-771709309271.southamerica-east1.run.app) · [**Demo libre**](https://equipo-licencias-demo-copognmqpa-uc.a.run.app) · [**App Android**](https://github.com/facundogirardi/equipo-licencias/releases/latest/download/equipo-licencias.apk) | Go · TypeScript · Kotlin · Firestore |
| [**fullstack-app**](https://github.com/facundogirardi/fullstack-app) | App Go + React/TypeScript + PostgreSQL con despliegue en Cloud Run, Cloud SQL y Firebase Hosting. | Go · GCP · Docker |
| [**AH**](https://github.com/facundogirardi/AH) | API FastAPI con MongoDB Replica Set en Kubernetes: alta disponibilidad, health probes y reintentos con backoff. | Python · Kubernetes |
| [**otel-banking-sandbox**](https://github.com/facundogirardi/otel-banking-sandbox) | Sandbox de observabilidad y SRE: logs JSON (`slog`), `/metrics`, `/slo` (error budget en vivo), inyección de fallas y stack Prometheus + Grafana. | Go · SRE · Docker |
| [**finanzas-ar**](https://github.com/facundogirardi/finanzas-ar) | API en Go para finanzas personales en Argentina: gastos ARS/USD en centavos exactos (`int64`), cuotas, resumen mensual y exportación CSV. | Go · API REST |
| [**go-app-template**](https://github.com/facundogirardi/go-app-template) | Template reutilizable en Go: `slog` JSON, `/healthz`, *graceful shutdown*, `Dockerfile` distroless y CI en GitHub Actions. | Go · Docker · CI |

**🛠️ Herramientas y datos**

| Proyecto | Descripción | Stack |
|---|---|---|
| [**recordlayout**](https://github.com/facundogirardi/recordlayout) | CLI que convierte diseños de registro COBOL (copybooks) y Natural (LDA/PDA, vistas) a JSON/CSV: tipo, desde/hasta, longitud, REDEFINES, OCCURS y totales. | Go · CLI |
| [**recordlayout-web**](https://github.com/facundogirardi/recordlayout-web) | Versión web: detecta el lenguaje del programa, encuentra los diseños propios e importados (COPY / USING) y exporta los que elijas. [**Demo en vivo**](https://recordlayout-web-copognmqpa-uc.a.run.app) | Go · TypeScript · Cloud Run |
| [**go-scraper**](https://github.com/facundogirardi/go-scraper) | Crawler concurrente configurable por YAML (rate limit por host, robots.txt, reintentos), con CLI y versión web que muestra los resultados en tiempo real. [**Demo en vivo**](https://go-scraper-web-copognmqpa-uc.a.run.app/#ejemplo=citas&ejecutar) | Go · TypeScript · Cloud Run |
| [**mfconv**](https://github.com/facundogirardi/mfconv) | Convierte archivos binarios de mainframe (EBCDIC, COMP-3, zoned, RDW) a CSV/JSONL. Cero dependencias. | Rust · CLI |
| [**mfconv-wasm**](https://github.com/facundogirardi/mfconv-wasm) | Decodificador COMP-3/EBCDIC en WebAssembly + UI HTML 100% client-side (ningún byte sale del navegador). | Rust · WASM · HTML |
| [**go-para-natural**](https://github.com/facundogirardi/go-para-natural) | Curso de Go para programadores Natural/ADABAS: +150 ejercicios con tests y 6 exámenes. | Go · Testing |

---

### 🛠️ Stack

**Lenguajes**  
<img src="https://skillicons.dev/icons?i=go,py,rust,java,ts,kotlin,bash" alt="Lenguajes" />

**Cloud, contenedores y DevOps**  
<img src="https://skillicons.dev/icons?i=gcp,aws,terraform,docker,kubernetes,githubactions,linux" alt="Cloud y DevOps" />

**Inteligencia Artificial**  
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-6B4FBB?style=for-the-badge)
![LLM Agents](https://img.shields.io/badge/Agentes_LLM-111827?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/Machine_Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Backend, frontend y datos**  
<img src="https://skillicons.dev/icons?i=react,fastapi,flask,postgres,mongodb,redis,firebase" alt="Backend y datos" />  
![Cloud SQL](https://img.shields.io/badge/Cloud_SQL-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)

**Mainframe (el punto de partida de las migraciones)**  
![COBOL](https://img.shields.io/badge/COBOL-005CA5?style=for-the-badge&logo=ibm&logoColor=white)
![Natural](https://img.shields.io/badge/Natural_%2F_Adabas-1F2937?style=for-the-badge)
![JCL](https://img.shields.io/badge/JCL_%2F_z%2FOS-054ADA?style=for-the-badge&logo=ibm&logoColor=white)
![DB2](https://img.shields.io/badge/DB2_%2F_VSAM-054ADA?style=for-the-badge&logo=ibm&logoColor=white)

---

### 📊 Actividad

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=facundogirardi&show_icons=true&count_private=true&theme=transparent&hide_border=true&title_color=58a6ff&icon_color=58a6ff&text_color=8b949e" alt="GitHub Stats" />
  <img height="165" src="https://streak-stats.demolab.com/?user=facundogirardi&theme=transparent&hide_border=true&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff&sideNums=8b949e&currStreakNum=8b949e&dates=8b949e&sideLabels=8b949e" alt="GitHub Streak" />
</div>

### 🏆 Trofeos

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=facundogirardi&theme=onedark&no-frame=true&no-bg=true&margin-w=4&row=1" alt="Trofeos de GitHub" />
</div>
