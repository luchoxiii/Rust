
# Rust Security, Machine Learning & Game Development Roadmap

Repositorio de aprendizaje práctico con **25 proyectos en Rust**,
organizados por nivel. Integra desarrollo de software, ciberseguridad,
Machine Learning, blockchain y videojuegos. Cada proyecto incluye
objetivos y requisitos de seguridad inspirados en OWASP y marcos
complementarios.

> **Uso responsable:** los proyectos de seguridad deben ejecutarse
> únicamente sobre sistemas, redes y datos propios o con autorización
> explícita. Los proyectos educativos no sustituyen una auditoría
> profesional.

## Objetivos

-   Fortalecer Rust, ownership, borrowing, concurrencia y diseño de
    sistemas.
-   Construir APIs, herramientas CLI, servicios distribuidos y
    aplicaciones de alto rendimiento.
-   Aplicar secure-by-design, threat modeling, pruebas y análisis de
    dependencias.
-   Incorporar ML seguro, evaluación de modelos y trazabilidad.
-   Desarrollar proyectos demostrables para un portfolio técnico.

## Trainee

### 01. Gestor de tareas CLI

-   **Repositorio sugerido:** `01-terminal-task-manager`
-   **Descripción:** CLI, archivos, JSON, errores y pruebas.
-   **Seguridad y alcance OWASP:** Validar entradas, evitar rutas
    arbitrarias, manejar permisos y no exponer datos sensibles.
-   **OWASP / frameworks:** OWASP Top 10, especialmente validación de
    entradas y manejo seguro de errores.
-   **Stack sugerido:** Rust, clap, serde, anyhow, tempfile

### 02. Analizador de logs

-   **Repositorio sugerido:** `02-log-analyzer`
-   **Descripción:** Leer logs, filtrar eventos, resumir errores y
    exportar reportes.
-   **Seguridad y alcance OWASP:** Tratar los logs como datos no
    confiables; neutralizar CR/LF, ocultar secretos y limitar tamaños.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet y ASVS: logging y
    manejo de datos.
-   **Stack sugerido:** Rust, regex, chrono, serde

### 03. Evaluador local de contraseñas

-   **Repositorio sugerido:** `03-password-strength-checker`
-   **Descripción:** Evaluar fortaleza y detectar contraseñas débiles
    sin transmitirlas.
-   **Seguridad y alcance OWASP:** No almacenar ni registrar
    contraseñas; evitar telemetría; usar listas locales protegidas.
-   **OWASP / frameworks:** OWASP Authentication Cheat Sheet y Password
    Storage Cheat Sheet.
-   **Stack sugerido:** Rust, zxcvbn, zeroize

### 04. Videojuego roguelike de terminal

-   **Repositorio sugerido:** `04-terminal-roguelike`
-   **Descripción:** Crear un juego por turnos con mapa, inventario,
    enemigos y guardado.
-   **Seguridad y alcance OWASP:** Validar partidas guardadas, limitar
    tamaños y evitar deserialización insegura.
-   **OWASP / frameworks:** OWASP Secure Coding Practices aplicadas al
    manejo de archivos y entradas.
-   **Stack sugerido:** Rust, ratatui, crossterm, serde

### 05. Verificador de integridad de archivos

-   **Repositorio sugerido:** `05-secure-file-integrity-checker`
-   **Descripción:** Calcular hashes, comparar directorios y detectar
    modificaciones.
-   **Seguridad y alcance OWASP:** No seguir enlaces simbólicos sin
    control, validar rutas y usar algoritmos hash adecuados.
-   **OWASP / frameworks:** OWASP Cryptographic Storage Cheat Sheet.
-   **Stack sugerido:** Rust, sha2, walkdir, clap

## Junior

### 06. API de notas segura

-   **Repositorio sugerido:** `06-secure-notes-api`
-   **Descripción:** CRUD con autenticación, autorización y
    persistencia.
-   **Seguridad y alcance OWASP:** Control de acceso por propietario,
    validación, rate limiting, secretos por entorno y consultas
    parametrizadas.
-   **OWASP / frameworks:** OWASP API Security Top 10, ASVS nivel 1--2.
-   **Stack sugerido:** Rust, Axum, SQLx, SQLite/PostgreSQL, Argon2

### 07. Inventario de puertos y servicios

-   **Repositorio sugerido:** `07-network-port-inventory`
-   **Descripción:** Escaneo autorizado de hosts propios y generación de
    inventario.
-   **Seguridad y alcance OWASP:** Limitar alcance, concurrencia y tasa;
    exigir autorización; no incluir explotación.
-   **OWASP / frameworks:** OWASP Secure Coding Practices; principios de
    uso seguro de herramientas.
-   **Stack sugerido:** Rust, Tokio, socket2, clap

### 08. Analizador de datos de mercado cripto

-   **Repositorio sugerido:** `08-crypto-market-data-analyzer`
-   **Descripción:** Ingerir precios de APIs públicas, calcular
    indicadores y visualizar tendencias.
-   **Seguridad y alcance OWASP:** Validar respuestas externas, proteger
    claves, controlar límites y evitar decisiones automáticas de
    trading.
-   **OWASP / frameworks:** OWASP API Security Top 10 y Secrets
    Management Cheat Sheet.
-   **Stack sugerido:** Rust, reqwest, Polars, plotters

### 09. Videojuego 2D de puzles y aventura

-   **Repositorio sugerido:** `09-2d-puzzle-adventure`
-   **Descripción:** Juego con niveles, colisiones, inventario y
    guardado local.
-   **Seguridad y alcance OWASP:** Validar archivos de nivel y partidas;
    limitar recursos y proteger descargas de contenido.
-   **OWASP / frameworks:** OWASP Secure Coding Practices para datos
    externos y archivos.
-   **Stack sugerido:** Rust, Bevy o macroquad, serde

### 10. Clasificador de URLs sospechosas

-   **Repositorio sugerido:** `10-phishing-url-classifier`
-   **Descripción:** Extraer características de URLs y entrenar un
    clasificador supervisado.
-   **Seguridad y alcance OWASP:** No visitar URLs automáticamente;
    neutralizar contenido; evitar fuga de datos y medir falsos
    positivos.
-   **OWASP / frameworks:** OWASP Top 10:2025; principios de validación
    y manejo seguro de datos.
-   **Stack sugerido:** Rust, Linfa, Polars, url

### 11. Recolector de eventos SIEM

-   **Repositorio sugerido:** `11-mini-siem-event-collector`
-   **Descripción:** Recibir, normalizar y almacenar eventos de
    sistemas.
-   **Seguridad y alcance OWASP:** Autenticación de agentes, TLS,
    control de tamaño, retención y protección contra inyección en logs.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet, ASVS y API
    Security Top 10.
-   **Stack sugerido:** Rust, Tokio, Axum, PostgreSQL

### 12. Panel de riesgo de dependencias

-   **Repositorio sugerido:** `12-dependency-risk-dashboard`
-   **Descripción:** Analizar Cargo.lock, licencias, vulnerabilidades y
    generar reportes.
-   **Seguridad y alcance OWASP:** Verificar fuentes, evitar ejecución
    de scripts de terceros y mantener trazabilidad de hallazgos.
-   **OWASP / frameworks:** OWASP Software Component Verification
    Standard (SCVS) y SAMM.
-   **Stack sugerido:** Rust, cargo metadata, cargo-audit, Tauri

## Semi-Senior

### 13. Explorador de blockchain

-   **Repositorio sugerido:** `13-blockchain-explorer`
-   **Descripción:** Indexar bloques y transacciones, ofrecer API y
    búsquedas.
-   **Seguridad y alcance OWASP:** Validar RPC, gestionar reorgs,
    proteger endpoints, aplicar límites y verificar datos.
-   **OWASP / frameworks:** OWASP API Security Top 10 y SCVS.
-   **Stack sugerido:** Rust, Alloy, Tokio, Axum, PostgreSQL

### 14. Analizador de seguridad de smart contracts

-   **Repositorio sugerido:** `14-smart-contract-security-analyzer`
-   **Descripción:** Detectar patrones riesgosos en contratos y producir
    hallazgos explicables.
-   **Seguridad y alcance OWASP:** Evitar afirmar que el análisis
    garantiza seguridad; aislar parsers y validar entradas.
-   **OWASP / frameworks:** OWASP Smart Contract Top 10 y SCSVS.
-   **Stack sugerido:** Rust, Alloy, revm, tree-sitter

### 15. IDS basado en host

-   **Repositorio sugerido:** `15-host-intrusion-detection-system`
-   **Descripción:** Monitorear eventos del sistema y detectar
    comportamientos anómalos.
-   **Seguridad y alcance OWASP:** Mínimo privilegio, integridad de
    reglas, protección de telemetría y control de falsos positivos.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet; MITRE ATT&CK como
    marco de mapeo.
-   **Stack sugerido:** Rust, Tokio, eBPF (opcional), SQLite

### 16. Pipeline de detección de anomalías

-   **Repositorio sugerido:** `16-ml-anomaly-detection-pipeline`
-   **Descripción:** Construir pipeline de ingesta, features,
    entrenamiento, inferencia y monitoreo.
-   **Seguridad y alcance OWASP:** Validación de esquemas, control de
    acceso a modelos, trazabilidad y protección ante poisoning.
-   **OWASP / frameworks:** OWASP Machine Learning Security Top 10 y
    NIST AI RMF.
-   **Stack sugerido:** Rust, Polars, Burn/Candle, ONNX

### 17. Enriquecimiento de threat intelligence

-   **Repositorio sugerido:** `17-threat-intelligence-enrichment`
-   **Descripción:** Correlacionar indicadores con fuentes y producir
    contexto de amenazas.
-   **Seguridad y alcance OWASP:** Validar feeds, respetar licencias,
    evitar SSRF y conservar procedencia de indicadores.
-   **OWASP / frameworks:** OWASP API Security Top 10; MITRE ATT&CK;
    STIX/TAXII.
-   **Stack sugerido:** Rust, reqwest, Axum, PostgreSQL

### 18. Servicio seguro de transferencia de archivos

-   **Repositorio sugerido:** `18-secure-file-transfer-service`
-   **Descripción:** Transferencia autenticada, reanudable y auditable
    de archivos.
-   **Seguridad y alcance OWASP:** TLS, autorización por objeto,
    límites, escaneo, almacenamiento aislado y expiración.
-   **OWASP / frameworks:** OWASP ASVS, File Upload Cheat Sheet y API
    Security Top 10.
-   **Stack sugerido:** Rust, Axum, Tokio, S3-compatible storage

### 19. Laboratorio de evaluación adversarial de ML

-   **Repositorio sugerido:** `19-adversarial-ml-evaluation-lab`
-   **Descripción:** Evaluar robustez ante perturbaciones, evasión y
    cambios de distribución.
-   **Seguridad y alcance OWASP:** Dataset governance, aislamiento de
    experimentos y evitar publicar payloads operativos dañinos.
-   **OWASP / frameworks:** OWASP ML Security Top 10 y NIST AI RMF.
-   **Stack sugerido:** Rust, Burn/Candle, ndarray, Polars

## Senior

### 20. Coordinador de aprendizaje federado

-   **Repositorio sugerido:** `20-federated-learning-coordinator`
-   **Descripción:** Orquestar entrenamiento distribuido sin centralizar
    datos crudos.
-   **Seguridad y alcance OWASP:** Autenticación de nodos, agregación
    robusta, privacidad, auditoría y defensa ante clientes maliciosos.
-   **OWASP / frameworks:** OWASP ML Security Top 10, NIST AI RMF y
    privacidad diferencial.
-   **Stack sugerido:** Rust, Tokio, gRPC, Burn/Candle

### 21. Plano de control Zero Trust

-   **Repositorio sugerido:** `21-zero-trust-security-control-plane`
-   **Descripción:** Gestionar identidades de workload, políticas,
    postura y autorización contextual.
-   **Seguridad y alcance OWASP:** Autenticación mutua, políticas
    fail-closed, rotación de credenciales y auditoría inmutable.
-   **OWASP / frameworks:** OWASP ASVS, API Security Top 10 y NIST SP
    800-207.
-   **Stack sugerido:** Rust, Axum, tonic, OPA/Rego

### 22. Copiloto de IA para un SOC

-   **Repositorio sugerido:** `22-ai-powered-soc-copilot`
-   **Descripción:** Priorizar alertas, resumir incidentes y asistir
    investigaciones con aprobación humana.
-   **Seguridad y alcance OWASP:** Mitigar prompt injection, controlar
    herramientas, limitar datos, registrar acciones y exigir aprobación
    humana.
-   **OWASP / frameworks:** OWASP Top 10 for LLM Applications, OWASP ML
    Security Top 10 y NIST AI RMF.
-   **Stack sugerido:** Rust, Axum, Tokio, vector DB, modelos vía API

### 23. Plataforma de seguridad de supply chain

-   **Repositorio sugerido:** `23-secure-software-supply-chain-platform`
-   **Descripción:** Construir SBOM, firmar artefactos, verificar
    procedencia y aplicar políticas CI/CD.
-   **Seguridad y alcance OWASP:** Builds reproducibles, firma,
    attestations, secretos efímeros y verificación independiente.
-   **OWASP / frameworks:** OWASP SCVS, SLSA, NIST SSDF.
-   **Stack sugerido:** Rust, Syft, Cosign, in-toto, GitHub Actions

### 24. Motor de analítica de seguridad de alto rendimiento

-   **Repositorio sugerido:**
    `24-high-performance-security-analytics-engine`
-   **Descripción:** Procesar telemetría masiva con reglas, correlación
    y consultas en streaming.
-   **Seguridad y alcance OWASP:** Backpressure, aislamiento
    multi-tenant, límites de recursos, control de acceso y protección de
    datos.
-   **OWASP / frameworks:** OWASP ASVS, Logging Cheat Sheet y API
    Security Top 10.
-   **Stack sugerido:** Rust, Tokio, Apache Arrow, DataFusion, Kafka

### 25. Plataforma asistida de threat hunting

-   **Repositorio sugerido:** `25-autonomous-threat-hunting-platform`
-   **Descripción:** Generar hipótesis, correlacionar señales y ejecutar
    consultas de hunting aprobadas.
-   **Seguridad y alcance OWASP:** No permitir acciones ofensivas
    autónomas; sandbox, allowlists, aprobación humana y auditoría
    completa.
-   **OWASP / frameworks:** OWASP Top 10 for LLM Applications, MITRE
    ATT&CK, NIST AI RMF.
-   **Stack sugerido:** Rust, Tokio, Axum, OpenTelemetry, SIEM APIs

## Método de trabajo por proyecto

1.  Definir alcance, usuarios, activos y modelo de amenazas.
2.  Escribir requisitos funcionales y no funcionales.
3.  Diseñar arquitectura y controles de seguridad.
4.  Implementar una primera versión funcional.
5.  Agregar pruebas unitarias, integración, fuzzing cuando corresponda y
    pruebas de carga.
6.  Ejecutar análisis estático, auditoría de dependencias y revisión de
    secretos.
7.  Documentar riesgos, limitaciones, decisiones y evidencias.

## Controles de seguridad transversales

-   **OWASP ASVS:** requisitos verificables para aplicaciones y
    servicios.
-   **OWASP Top 10 / API Security Top 10:** riesgos de aplicaciones web
    y APIs.
-   **OWASP Cheat Sheet Series:** guías prácticas para autenticación,
    sesiones, criptografía, logging y carga de archivos.
-   **OWASP ML Security / LLM Top 10:** riesgos específicos de sistemas
    ML y aplicaciones con LLM.
-   **OWASP SCVS / SCSVS:** verificación de componentes y seguridad de
    smart contracts.
-   **NIST SSDF, NIST AI RMF y MITRE ATT&CK:** prácticas de desarrollo
    seguro, gestión de riesgos de IA y clasificación de técnicas
    adversarias.

## Herramientas recomendadas

  Herramienta                   Uso
  ----------------------------- ---------------------------------------------------------
  `cargo fmt`, `cargo clippy`   Formato y análisis estático idiomático
  `cargo test`                  Pruebas automatizadas
  `cargo audit`                 Vulnerabilidades conocidas en dependencias
  `cargo deny`                  Licencias, fuentes y políticas de dependencias
  `cargo fuzz`                  Fuzzing de parsers y entradas complejas
  `cargo geiger`                Identificación de bloques `unsafe`
  `Miri`                        Detección de ciertos errores de comportamiento/aliasing
  `Gitleaks`                    Detección de secretos en repositorios
  `Semgrep`                     Reglas de análisis estático
  `Trivy`                       Escaneo de imágenes y artefactos
  `Syft` + `Cosign`             SBOM y firma de artefactos

## Definition of Done

-   [ ] README con objetivo, arquitectura, instalación y uso.
-   [ ] Diagrama de arquitectura y flujo de datos.
-   [ ] Modelo de amenazas y registro de riesgos.
-   [ ] Validación de entradas y manejo seguro de errores.
-   [ ] Autenticación y autorización cuando aplique.
-   [ ] Secretos fuera del código y configuración segura por defecto.
-   [ ] Pruebas unitarias e integración en CI.
-   [ ] `cargo audit`, `cargo deny`, `cargo clippy` y escaneo de
    secretos.
-   [ ] Logs sin credenciales ni datos sensibles.
-   [ ] Limitaciones conocidas y próximos pasos documentados.

## Estructura sugerida del repositorio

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

## Referencias oficiales

-   [OWASP Foundation](https://owasp.org/)
-   [OWASP Application Security Verification Standard
    (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
-   [OWASP API Security](https://owasp.org/www-project-api-security/)
-   [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
-   [OWASP Top 10 for LLM Applications](https://genai.owasp.org/)
-   [OWASP Software Component Verification
    Standard](https://owasp.org/www-project-software-component-verification-standard/)
-   [NIST Secure Software Development
    Framework](https://csrc.nist.gov/Projects/ssdf)
-   [NIST AI Risk Management
    Framework](https://www.nist.gov/itl/ai-risk-management-framework)
-   [MITRE ATT&CK](https://attack.mitre.org/)
-   [SLSA](https://slsa.dev/)

## Licencia

Elegí una licencia explícita para el repositorio (por ejemplo, MIT o
Apache-2.0) y revisá las licencias de cada dependencia antes de
distribuir el proyecto.
