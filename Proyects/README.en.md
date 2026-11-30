# Rust Security, Machine Learning & Game Development Roadmap

A practical learning repository with **25 Rust projects**, organized by
experience level. It combines software engineering, cybersecurity,
Machine Learning, blockchain, and game development. Every project
includes goals and security requirements inspired by OWASP and
complementary frameworks.

> **Responsible use:** run security projects only against systems,
> networks, and data you own or are explicitly authorized to test.
> Educational projects are not a substitute for a professional security
> assessment.

## Goals

-   Build strong Rust skills: ownership, borrowing, concurrency, and
    systems design.
-   Develop APIs, CLI tools, distributed services, and high-performance
    applications.
-   Apply secure-by-design, threat modeling, testing, and dependency
    analysis.
-   Incorporate secure ML, model evaluation, and traceability.
-   Create demonstrable projects for a technical portfolio.

## Trainee

### 01. Gestor de tareas CLI

-   **Repositorio sugerido:** `01-terminal-task-manager`
-   **Description:** CLI, archivos, JSON, errores y pruebas.
-   **Security and OWASP scope:** Validar entradas, evitar rutas
    arbitrarias, manejar permisos y no exponer datos sensibles.
-   **OWASP / frameworks:** OWASP Top 10, especialmente validación de
    entradas y manejo seguro de errores.
-   **Suggested stack:** Rust, clap, serde, anyhow, tempfile

### 02. Analizador de logs

-   **Repositorio sugerido:** `02-log-analyzer`
-   **Description:** Leer logs, filtrar eventos, resumir errores y
    exportar reportes.
-   **Security and OWASP scope:** Tratar los logs como datos no
    confiables; neutralizar CR/LF, ocultar secretos y limitar tamaños.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet y ASVS: logging y
    manejo de datos.
-   **Suggested stack:** Rust, regex, chrono, serde

### 03. Evaluador local de contraseñas

-   **Repositorio sugerido:** `03-password-strength-checker`
-   **Description:** Evaluar fortaleza y detectar contraseñas débiles
    sin transmitirlas.
-   **Security and OWASP scope:** No almacenar ni registrar contraseñas;
    evitar telemetría; usar listas locales protegidas.
-   **OWASP / frameworks:** OWASP Authentication Cheat Sheet y Password
    Storage Cheat Sheet.
-   **Suggested stack:** Rust, zxcvbn, zeroize

### 04. Videojuego roguelike de terminal

-   **Repositorio sugerido:** `04-terminal-roguelike`
-   **Description:** Crear un juego por turnos con mapa, inventario,
    enemigos y guardado.
-   **Security and OWASP scope:** Validar partidas guardadas, limitar
    tamaños y evitar deserialización insegura.
-   **OWASP / frameworks:** OWASP Secure Coding Practices aplicadas al
    manejo de archivos y entradas.
-   **Suggested stack:** Rust, ratatui, crossterm, serde

### 05. Verificador de integridad de archivos

-   **Repositorio sugerido:** `05-secure-file-integrity-checker`
-   **Description:** Calcular hashes, comparar directorios y detectar
    modificaciones.
-   **Security and OWASP scope:** No seguir enlaces simbólicos sin
    control, validar rutas y usar algoritmos hash adecuados.
-   **OWASP / frameworks:** OWASP Cryptographic Storage Cheat Sheet.
-   **Suggested stack:** Rust, sha2, walkdir, clap

## Junior

### 06. API de notas segura

-   **Repositorio sugerido:** `06-secure-notes-api`
-   **Description:** CRUD con autenticación, autorización y
    persistencia.
-   **Security and OWASP scope:** Control de acceso por propietario,
    validación, rate limiting, secretos por entorno y consultas
    parametrizadas.
-   **OWASP / frameworks:** OWASP API Security Top 10, ASVS nivel 1--2.
-   **Suggested stack:** Rust, Axum, SQLx, SQLite/PostgreSQL, Argon2

### 07. Inventario de puertos y servicios

-   **Repositorio sugerido:** `07-network-port-inventory`
-   **Description:** Escaneo autorizado de hosts propios y generación de
    inventario.
-   **Security and OWASP scope:** Limitar alcance, concurrencia y tasa;
    exigir autorización; no incluir explotación.
-   **OWASP / frameworks:** OWASP Secure Coding Practices; principios de
    uso seguro de herramientas.
-   **Suggested stack:** Rust, Tokio, socket2, clap

### 08. Analizador de datos de mercado cripto

-   **Repositorio sugerido:** `08-crypto-market-data-analyzer`
-   **Description:** Ingerir precios de APIs públicas, calcular
    indicadores y visualizar tendencias.
-   **Security and OWASP scope:** Validar respuestas externas, proteger
    claves, controlar límites y evitar decisiones automáticas de
    trading.
-   **OWASP / frameworks:** OWASP API Security Top 10 y Secrets
    Management Cheat Sheet.
-   **Suggested stack:** Rust, reqwest, Polars, plotters

### 09. Videojuego 2D de puzles y aventura

-   **Repositorio sugerido:** `09-2d-puzzle-adventure`
-   **Description:** Juego con niveles, colisiones, inventario y
    guardado local.
-   **Security and OWASP scope:** Validar archivos de nivel y partidas;
    limitar recursos y proteger descargas de contenido.
-   **OWASP / frameworks:** OWASP Secure Coding Practices para datos
    externos y archivos.
-   **Suggested stack:** Rust, Bevy o macroquad, serde

### 10. Clasificador de URLs sospechosas

-   **Repositorio sugerido:** `10-phishing-url-classifier`
-   **Description:** Extraer características de URLs y entrenar un
    clasificador supervisado.
-   **Security and OWASP scope:** No visitar URLs automáticamente;
    neutralizar contenido; evitar fuga de datos y medir falsos
    positivos.
-   **OWASP / frameworks:** OWASP Top 10:2025; principios de validación
    y manejo seguro de datos.
-   **Suggested stack:** Rust, Linfa, Polars, url

### 11. Recolector de eventos SIEM

-   **Repositorio sugerido:** `11-mini-siem-event-collector`
-   **Description:** Recibir, normalizar y almacenar eventos de
    sistemas.
-   **Security and OWASP scope:** Autenticación de agentes, TLS, control
    de tamaño, retención y protección contra inyección en logs.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet, ASVS y API
    Security Top 10.
-   **Suggested stack:** Rust, Tokio, Axum, PostgreSQL

### 12. Panel de riesgo de dependencias

-   **Repositorio sugerido:** `12-dependency-risk-dashboard`
-   **Description:** Analizar Cargo.lock, licencias, vulnerabilidades y
    generar reportes.
-   **Security and OWASP scope:** Verificar fuentes, evitar ejecución de
    scripts de terceros y mantener trazabilidad de hallazgos.
-   **OWASP / frameworks:** OWASP Software Component Verification
    Standard (SCVS) y SAMM.
-   **Suggested stack:** Rust, cargo metadata, cargo-audit, Tauri

## Semi-Senior

### 13. Explorador de blockchain

-   **Repositorio sugerido:** `13-blockchain-explorer`
-   **Description:** Indexar bloques y transacciones, ofrecer API y
    búsquedas.
-   **Security and OWASP scope:** Validar RPC, gestionar reorgs,
    proteger endpoints, aplicar límites y verificar datos.
-   **OWASP / frameworks:** OWASP API Security Top 10 y SCVS.
-   **Suggested stack:** Rust, Alloy, Tokio, Axum, PostgreSQL

### 14. Analizador de seguridad de smart contracts

-   **Repositorio sugerido:** `14-smart-contract-security-analyzer`
-   **Description:** Detectar patrones riesgosos en contratos y producir
    hallazgos explicables.
-   **Security and OWASP scope:** Evitar afirmar que el análisis
    garantiza seguridad; aislar parsers y validar entradas.
-   **OWASP / frameworks:** OWASP Smart Contract Top 10 y SCSVS.
-   **Suggested stack:** Rust, Alloy, revm, tree-sitter

### 15. IDS basado en host

-   **Repositorio sugerido:** `15-host-intrusion-detection-system`
-   **Description:** Monitorear eventos del sistema y detectar
    comportamientos anómalos.
-   **Security and OWASP scope:** Mínimo privilegio, integridad de
    reglas, protección de telemetría y control de falsos positivos.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet; MITRE ATT&CK como
    marco de mapeo.
-   **Suggested stack:** Rust, Tokio, eBPF (opcional), SQLite

### 16. Pipeline de detección de anomalías

-   **Repositorio sugerido:** `16-ml-anomaly-detection-pipeline`
-   **Description:** Construir pipeline de ingesta, features,
    entrenamiento, inferencia y monitoreo.
-   **Security and OWASP scope:** Validación de esquemas, control de
    acceso a modelos, trazabilidad y protección ante poisoning.
-   **OWASP / frameworks:** OWASP Machine Learning Security Top 10 y
    NIST AI RMF.
-   **Suggested stack:** Rust, Polars, Burn/Candle, ONNX

### 17. Enriquecimiento de threat intelligence

-   **Repositorio sugerido:** `17-threat-intelligence-enrichment`
-   **Description:** Correlacionar indicadores con fuentes y producir
    contexto de amenazas.
-   **Security and OWASP scope:** Validar feeds, respetar licencias,
    evitar SSRF y conservar procedencia de indicadores.
-   **OWASP / frameworks:** OWASP API Security Top 10; MITRE ATT&CK;
    STIX/TAXII.
-   **Suggested stack:** Rust, reqwest, Axum, PostgreSQL

### 18. Servicio seguro de transferencia de archivos

-   **Repositorio sugerido:** `18-secure-file-transfer-service`
-   **Description:** Transferencia autenticada, reanudable y auditable
    de archivos.
-   **Security and OWASP scope:** TLS, autorización por objeto, límites,
    escaneo, almacenamiento aislado y expiración.
-   **OWASP / frameworks:** OWASP ASVS, File Upload Cheat Sheet y API
    Security Top 10.
-   **Suggested stack:** Rust, Axum, Tokio, S3-compatible storage

### 19. Laboratorio de evaluación adversarial de ML

-   **Repositorio sugerido:** `19-adversarial-ml-evaluation-lab`
-   **Description:** Evaluar robustez ante perturbaciones, evasión y
    cambios de distribución.
-   **Security and OWASP scope:** Dataset governance, aislamiento de
    experimentos y evitar publicar payloads operativos dañinos.
-   **OWASP / frameworks:** OWASP ML Security Top 10 y NIST AI RMF.
-   **Suggested stack:** Rust, Burn/Candle, ndarray, Polars

## Senior

### 20. Coordinador de aprendizaje federado

-   **Repositorio sugerido:** `20-federated-learning-coordinator`
-   **Description:** Orquestar entrenamiento distribuido sin centralizar
    datos crudos.
-   **Security and OWASP scope:** Autenticación de nodos, agregación
    robusta, privacidad, auditoría y defensa ante clientes maliciosos.
-   **OWASP / frameworks:** OWASP ML Security Top 10, NIST AI RMF y
    privacidad diferencial.
-   **Suggested stack:** Rust, Tokio, gRPC, Burn/Candle

### 21. Plano de control Zero Trust

-   **Repositorio sugerido:** `21-zero-trust-security-control-plane`
-   **Description:** Gestionar identidades de workload, políticas,
    postura y autorización contextual.
-   **Security and OWASP scope:** Autenticación mutua, políticas
    fail-closed, rotación de credenciales y auditoría inmutable.
-   **OWASP / frameworks:** OWASP ASVS, API Security Top 10 y NIST SP
    800-207.
-   **Suggested stack:** Rust, Axum, tonic, OPA/Rego

### 22. Copiloto de IA para un SOC

-   **Repositorio sugerido:** `22-ai-powered-soc-copilot`
-   **Description:** Priorizar alertas, resumir incidentes y asistir
    investigaciones con aprobación humana.
-   **Security and OWASP scope:** Mitigar prompt injection, controlar
    herramientas, limitar datos, registrar acciones y exigir aprobación
    humana.
-   **OWASP / frameworks:** OWASP Top 10 for LLM Applications, OWASP ML
    Security Top 10 y NIST AI RMF.
-   **Suggested stack:** Rust, Axum, Tokio, vector DB, modelos vía API

### 23. Plataforma de seguridad de supply chain

-   **Repositorio sugerido:** `23-secure-software-supply-chain-platform`
-   **Description:** Construir SBOM, firmar artefactos, verificar
    procedencia y aplicar políticas CI/CD.
-   **Security and OWASP scope:** Builds reproducibles, firma,
    attestations, secretos efímeros y verificación independiente.
-   **OWASP / frameworks:** OWASP SCVS, SLSA, NIST SSDF.
-   **Suggested stack:** Rust, Syft, Cosign, in-toto, GitHub Actions

### 24. Motor de analítica de seguridad de alto rendimiento

-   **Repositorio sugerido:**
    `24-high-performance-security-analytics-engine`
-   **Description:** Procesar telemetría masiva con reglas, correlación
    y consultas en streaming.
-   **Security and OWASP scope:** Backpressure, aislamiento
    multi-tenant, límites de recursos, control de acceso y protección de
    datos.
-   **OWASP / frameworks:** OWASP ASVS, Logging Cheat Sheet y API
    Security Top 10.
-   **Suggested stack:** Rust, Tokio, Apache Arrow, DataFusion, Kafka

### 25. Plataforma asistida de threat hunting

-   **Repositorio sugerido:** `25-autonomous-threat-hunting-platform`
-   **Description:** Generar hipótesis, correlacionar señales y ejecutar
    consultas de hunting aprobadas.
-   **Security and OWASP scope:** No permitir acciones ofensivas
    autónomas; sandbox, allowlists, aprobación humana y auditoría
    completa.
-   **OWASP / frameworks:** OWASP Top 10 for LLM Applications, MITRE
    ATT&CK, NIST AI RMF.
-   **Suggested stack:** Rust, Tokio, Axum, OpenTelemetry, SIEM APIs

## Project workflow

1.  Define scope, users, assets, and threat model.
2.  Write functional and non-functional requirements.
3.  Design architecture and security controls.
4.  Implement a working first version.
5.  Add unit, integration, fuzz, and load tests as appropriate.
6.  Run static analysis, dependency audits, and secret scanning.
7.  Document risks, limitations, decisions, and evidence.

## Cross-project security controls

-   **OWASP ASVS:** verifiable requirements for applications and
    services.
-   **OWASP Top 10 / API Security Top 10:** web application and API
    risks.
-   **OWASP Cheat Sheet Series:** practical guidance for authentication,
    sessions, cryptography, logging, and file uploads.
-   **OWASP ML Security / LLM Top 10:** risks specific to ML systems and
    LLM applications.
-   **OWASP SCVS / SCSVS:** component verification and smart contract
    security.
-   **NIST SSDF, NIST AI RMF, and MITRE ATT&CK:** secure development, AI
    risk management, and adversary technique mapping.

## Recommended tools

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  `cargo fmt`, `cargo clippy`         Formatting and idiomatic static
                                      analysis

  `cargo test`                        Automated tests

  `cargo audit`                       Known dependency vulnerabilities

  `cargo deny`                        Dependency licenses, sources, and
                                      policy

  `cargo fuzz`                        Fuzz parsers and complex inputs

  `cargo geiger`                      Identify `unsafe` blocks

  `Miri`                              Detect selected undefined-behavior
                                      and aliasing issues

  `Gitleaks`                          Secret scanning

  `Semgrep`                           Static analysis rules

  `Trivy`                             Image and artifact scanning

  `Syft` + `Cosign`                   SBOM generation and artifact
                                      signing
  -----------------------------------------------------------------------

## Definition of Done

-   [ ] README explains purpose, architecture, setup, and usage.
-   [ ] Architecture and data-flow diagrams.
-   [ ] Threat model and risk register.
-   [ ] Input validation and safe error handling.
-   [ ] Authentication and authorization where applicable.
-   [ ] No hard-coded secrets; secure defaults.
-   [ ] Unit and integration tests in CI.
-   [ ] `cargo audit`, `cargo deny`, `cargo clippy`, and secret
    scanning.
-   [ ] Logs contain no credentials or sensitive data.
-   [ ] Known limitations and next steps documented.

## Suggested repository structure

``` text
rust-security-ml-roadmap/
├── README.md
├── README.en.md
├── README.pt.md
├── projects/
│   ├── trainee/
│   ├── junior/
│   ├── semi-senior/
│   └── senior/
├── docs/
│   ├── threat-models/
│   ├── architecture/
│   └── security-reviews/
├── .github/workflows/ci.yml
└── LICENSE
```

## Official references

-   [OWASP Foundation](https://owasp.org/)
-   [OWASP
    ASVS](https://owasp.org/www-project-application-security-verification-standard/)
-   [OWASP API Security](https://owasp.org/www-project-api-security/)
-   [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
-   [OWASP Top 10 for LLM Applications](https://genai.owasp.org/)
-   [OWASP Software Component Verification
    Standard](https://owasp.org/www-project-software-component-verification-standard/)
-   [NIST SSDF](https://csrc.nist.gov/Projects/ssdf)
-   [NIST AI Risk Management
    Framework](https://www.nist.gov/itl/ai-risk-management-framework)
-   [MITRE ATT&CK](https://attack.mitre.org/)
-   [SLSA](https://slsa.dev/)

## License

Choose an explicit repository license (for example, MIT or Apache-2.0)
and review each dependency's license before distributing the project.
