# Roadmap de Rust: Segurança, Machine Learning e Desenvolvimento de Jogos

Repositório prático de aprendizagem com **25 projetos em Rust**,
organizados por nível. Integra engenharia de software, cibersegurança,
Machine Learning, blockchain e desenvolvimento de jogos. Cada projeto
inclui objetivos e requisitos de segurança inspirados na OWASP e em
frameworks complementares.

> **Uso responsável:** execute projetos de segurança somente em
> sistemas, redes e dados próprios ou com autorização explícita.
> Projetos educacionais não substituem uma avaliação profissional de
> segurança.

## Objetivos

-   Desenvolver habilidades em Rust: ownership, borrowing, concorrência
    e design de sistemas.
-   Criar APIs, ferramentas CLI, serviços distribuídos e aplicações de
    alto desempenho.
-   Aplicar secure-by-design, modelagem de ameaças, testes e análise de
    dependências.
-   Incorporar ML seguro, avaliação de modelos e rastreabilidade.
-   Construir projetos demonstráveis para um portfólio técnico.

## Trainee

### 01. Gestor de tareas CLI

-   **Repositorio sugerido:** `01-terminal-task-manager`
-   **Descrição:** CLI, archivos, JSON, errores y pruebas.
-   **Segurança e escopo OWASP:** Validar entradas, evitar rutas
    arbitrarias, manejar permisos y no exponer datos sensibles.
-   **OWASP / frameworks:** OWASP Top 10, especialmente validación de
    entradas y manejo seguro de errores.
-   **Stack sugerida:** Rust, clap, serde, anyhow, tempfile

### 02. Analizador de logs

-   **Repositorio sugerido:** `02-log-analyzer`
-   **Descrição:** Leer logs, filtrar eventos, resumir errores y
    exportar reportes.
-   **Segurança e escopo OWASP:** Tratar los logs como datos no
    confiables; neutralizar CR/LF, ocultar secretos y limitar tamaños.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet y ASVS: logging y
    manejo de datos.
-   **Stack sugerida:** Rust, regex, chrono, serde

### 03. Evaluador local de contraseñas

-   **Repositorio sugerido:** `03-password-strength-checker`
-   **Descrição:** Evaluar fortaleza y detectar contraseñas débiles sin
    transmitirlas.
-   **Segurança e escopo OWASP:** No almacenar ni registrar contraseñas;
    evitar telemetría; usar listas locales protegidas.
-   **OWASP / frameworks:** OWASP Authentication Cheat Sheet y Password
    Storage Cheat Sheet.
-   **Stack sugerida:** Rust, zxcvbn, zeroize

### 04. Videojuego roguelike de terminal

-   **Repositorio sugerido:** `04-terminal-roguelike`
-   **Descrição:** Crear un juego por turnos con mapa, inventario,
    enemigos y guardado.
-   **Segurança e escopo OWASP:** Validar partidas guardadas, limitar
    tamaños y evitar deserialización insegura.
-   **OWASP / frameworks:** OWASP Secure Coding Practices aplicadas al
    manejo de archivos y entradas.
-   **Stack sugerida:** Rust, ratatui, crossterm, serde

### 05. Verificador de integridad de archivos

-   **Repositorio sugerido:** `05-secure-file-integrity-checker`
-   **Descrição:** Calcular hashes, comparar directorios y detectar
    modificaciones.
-   **Segurança e escopo OWASP:** No seguir enlaces simbólicos sin
    control, validar rutas y usar algoritmos hash adecuados.
-   **OWASP / frameworks:** OWASP Cryptographic Storage Cheat Sheet.
-   **Stack sugerida:** Rust, sha2, walkdir, clap

## Junior

### 06. API de notas segura

-   **Repositorio sugerido:** `06-secure-notes-api`
-   **Descrição:** CRUD con autenticación, autorización y persistencia.
-   **Segurança e escopo OWASP:** Control de acceso por propietario,
    validación, rate limiting, secretos por entorno y consultas
    parametrizadas.
-   **OWASP / frameworks:** OWASP API Security Top 10, ASVS nivel 1--2.
-   **Stack sugerida:** Rust, Axum, SQLx, SQLite/PostgreSQL, Argon2

### 07. Inventario de puertos y servicios

-   **Repositorio sugerido:** `07-network-port-inventory`
-   **Descrição:** Escaneo autorizado de hosts propios y generación de
    inventario.
-   **Segurança e escopo OWASP:** Limitar alcance, concurrencia y tasa;
    exigir autorización; no incluir explotación.
-   **OWASP / frameworks:** OWASP Secure Coding Practices; principios de
    uso seguro de herramientas.
-   **Stack sugerida:** Rust, Tokio, socket2, clap

### 08. Analizador de datos de mercado cripto

-   **Repositorio sugerido:** `08-crypto-market-data-analyzer`
-   **Descrição:** Ingerir precios de APIs públicas, calcular
    indicadores y visualizar tendencias.
-   **Segurança e escopo OWASP:** Validar respuestas externas, proteger
    claves, controlar límites y evitar decisiones automáticas de
    trading.
-   **OWASP / frameworks:** OWASP API Security Top 10 y Secrets
    Management Cheat Sheet.
-   **Stack sugerida:** Rust, reqwest, Polars, plotters

### 09. Videojuego 2D de puzles y aventura

-   **Repositorio sugerido:** `09-2d-puzzle-adventure`
-   **Descrição:** Juego con niveles, colisiones, inventario y guardado
    local.
-   **Segurança e escopo OWASP:** Validar archivos de nivel y partidas;
    limitar recursos y proteger descargas de contenido.
-   **OWASP / frameworks:** OWASP Secure Coding Practices para datos
    externos y archivos.
-   **Stack sugerida:** Rust, Bevy o macroquad, serde

### 10. Clasificador de URLs sospechosas

-   **Repositorio sugerido:** `10-phishing-url-classifier`
-   **Descrição:** Extraer características de URLs y entrenar un
    clasificador supervisado.
-   **Segurança e escopo OWASP:** No visitar URLs automáticamente;
    neutralizar contenido; evitar fuga de datos y medir falsos
    positivos.
-   **OWASP / frameworks:** OWASP Top 10:2025; principios de validación
    y manejo seguro de datos.
-   **Stack sugerida:** Rust, Linfa, Polars, url

### 11. Recolector de eventos SIEM

-   **Repositorio sugerido:** `11-mini-siem-event-collector`
-   **Descrição:** Recibir, normalizar y almacenar eventos de sistemas.
-   **Segurança e escopo OWASP:** Autenticación de agentes, TLS, control
    de tamaño, retención y protección contra inyección en logs.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet, ASVS y API
    Security Top 10.
-   **Stack sugerida:** Rust, Tokio, Axum, PostgreSQL

### 12. Panel de riesgo de dependencias

-   **Repositorio sugerido:** `12-dependency-risk-dashboard`
-   **Descrição:** Analizar Cargo.lock, licencias, vulnerabilidades y
    generar reportes.
-   **Segurança e escopo OWASP:** Verificar fuentes, evitar ejecución de
    scripts de terceros y mantener trazabilidad de hallazgos.
-   **OWASP / frameworks:** OWASP Software Component Verification
    Standard (SCVS) y SAMM.
-   **Stack sugerida:** Rust, cargo metadata, cargo-audit, Tauri

## Semi-Senior

### 13. Explorador de blockchain

-   **Repositorio sugerido:** `13-blockchain-explorer`
-   **Descrição:** Indexar bloques y transacciones, ofrecer API y
    búsquedas.
-   **Segurança e escopo OWASP:** Validar RPC, gestionar reorgs,
    proteger endpoints, aplicar límites y verificar datos.
-   **OWASP / frameworks:** OWASP API Security Top 10 y SCVS.
-   **Stack sugerida:** Rust, Alloy, Tokio, Axum, PostgreSQL

### 14. Analizador de seguridad de smart contracts

-   **Repositorio sugerido:** `14-smart-contract-security-analyzer`
-   **Descrição:** Detectar patrones riesgosos en contratos y producir
    hallazgos explicables.
-   **Segurança e escopo OWASP:** Evitar afirmar que el análisis
    garantiza seguridad; aislar parsers y validar entradas.
-   **OWASP / frameworks:** OWASP Smart Contract Top 10 y SCSVS.
-   **Stack sugerida:** Rust, Alloy, revm, tree-sitter

### 15. IDS basado en host

-   **Repositorio sugerido:** `15-host-intrusion-detection-system`
-   **Descrição:** Monitorear eventos del sistema y detectar
    comportamientos anómalos.
-   **Segurança e escopo OWASP:** Mínimo privilegio, integridad de
    reglas, protección de telemetría y control de falsos positivos.
-   **OWASP / frameworks:** OWASP Logging Cheat Sheet; MITRE ATT&CK como
    marco de mapeo.
-   **Stack sugerida:** Rust, Tokio, eBPF (opcional), SQLite

### 16. Pipeline de detección de anomalías

-   **Repositorio sugerido:** `16-ml-anomaly-detection-pipeline`
-   **Descrição:** Construir pipeline de ingesta, features,
    entrenamiento, inferencia y monitoreo.
-   **Segurança e escopo OWASP:** Validación de esquemas, control de
    acceso a modelos, trazabilidad y protección ante poisoning.
-   **OWASP / frameworks:** OWASP Machine Learning Security Top 10 y
    NIST AI RMF.
-   **Stack sugerida:** Rust, Polars, Burn/Candle, ONNX

### 17. Enriquecimiento de threat intelligence

-   **Repositorio sugerido:** `17-threat-intelligence-enrichment`
-   **Descrição:** Correlacionar indicadores con fuentes y producir
    contexto de amenazas.
-   **Segurança e escopo OWASP:** Validar feeds, respetar licencias,
    evitar SSRF y conservar procedencia de indicadores.
-   **OWASP / frameworks:** OWASP API Security Top 10; MITRE ATT&CK;
    STIX/TAXII.
-   **Stack sugerida:** Rust, reqwest, Axum, PostgreSQL

### 18. Servicio seguro de transferencia de archivos

-   **Repositorio sugerido:** `18-secure-file-transfer-service`
-   **Descrição:** Transferencia autenticada, reanudable y auditable de
    archivos.
-   **Segurança e escopo OWASP:** TLS, autorización por objeto, límites,
    escaneo, almacenamiento aislado y expiración.
-   **OWASP / frameworks:** OWASP ASVS, File Upload Cheat Sheet y API
    Security Top 10.
-   **Stack sugerida:** Rust, Axum, Tokio, S3-compatible storage

### 19. Laboratorio de evaluación adversarial de ML

-   **Repositorio sugerido:** `19-adversarial-ml-evaluation-lab`
-   **Descrição:** Evaluar robustez ante perturbaciones, evasión y
    cambios de distribución.
-   **Segurança e escopo OWASP:** Dataset governance, aislamiento de
    experimentos y evitar publicar payloads operativos dañinos.
-   **OWASP / frameworks:** OWASP ML Security Top 10 y NIST AI RMF.
-   **Stack sugerida:** Rust, Burn/Candle, ndarray, Polars

## Senior

### 20. Coordinador de aprendizaje federado

-   **Repositorio sugerido:** `20-federated-learning-coordinator`
-   **Descrição:** Orquestar entrenamiento distribuido sin centralizar
    datos crudos.
-   **Segurança e escopo OWASP:** Autenticación de nodos, agregación
    robusta, privacidad, auditoría y defensa ante clientes maliciosos.
-   **OWASP / frameworks:** OWASP ML Security Top 10, NIST AI RMF y
    privacidad diferencial.
-   **Stack sugerida:** Rust, Tokio, gRPC, Burn/Candle

### 21. Plano de control Zero Trust

-   **Repositorio sugerido:** `21-zero-trust-security-control-plane`
-   **Descrição:** Gestionar identidades de workload, políticas, postura
    y autorización contextual.
-   **Segurança e escopo OWASP:** Autenticación mutua, políticas
    fail-closed, rotación de credenciales y auditoría inmutable.
-   **OWASP / frameworks:** OWASP ASVS, API Security Top 10 y NIST SP
    800-207.
-   **Stack sugerida:** Rust, Axum, tonic, OPA/Rego

### 22. Copiloto de IA para un SOC

-   **Repositorio sugerido:** `22-ai-powered-soc-copilot`
-   **Descrição:** Priorizar alertas, resumir incidentes y asistir
    investigaciones con aprobación humana.
-   **Segurança e escopo OWASP:** Mitigar prompt injection, controlar
    herramientas, limitar datos, registrar acciones y exigir aprobación
    humana.
-   **OWASP / frameworks:** OWASP Top 10 for LLM Applications, OWASP ML
    Security Top 10 y NIST AI RMF.
-   **Stack sugerida:** Rust, Axum, Tokio, vector DB, modelos vía API

### 23. Plataforma de seguridad de supply chain

-   **Repositorio sugerido:** `23-secure-software-supply-chain-platform`
-   **Descrição:** Construir SBOM, firmar artefactos, verificar
    procedencia y aplicar políticas CI/CD.
-   **Segurança e escopo OWASP:** Builds reproducibles, firma,
    attestations, secretos efímeros y verificación independiente.
-   **OWASP / frameworks:** OWASP SCVS, SLSA, NIST SSDF.
-   **Stack sugerida:** Rust, Syft, Cosign, in-toto, GitHub Actions

### 24. Motor de analítica de seguridad de alto rendimiento

-   **Repositorio sugerido:**
    `24-high-performance-security-analytics-engine`
-   **Descrição:** Procesar telemetría masiva con reglas, correlación y
    consultas en streaming.
-   **Segurança e escopo OWASP:** Backpressure, aislamiento
    multi-tenant, límites de recursos, control de acceso y protección de
    datos.
-   **OWASP / frameworks:** OWASP ASVS, Logging Cheat Sheet y API
    Security Top 10.
-   **Stack sugerida:** Rust, Tokio, Apache Arrow, DataFusion, Kafka

### 25. Plataforma asistida de threat hunting

-   **Repositorio sugerido:** `25-autonomous-threat-hunting-platform`
-   **Descrição:** Generar hipótesis, correlacionar señales y ejecutar
    consultas de hunting aprobadas.
-   **Segurança e escopo OWASP:** No permitir acciones ofensivas
    autónomas; sandbox, allowlists, aprobación humana y auditoría
    completa.
-   **OWASP / frameworks:** OWASP Top 10 for LLM Applications, MITRE
    ATT&CK, NIST AI RMF.
-   **Stack sugerida:** Rust, Tokio, Axum, OpenTelemetry, SIEM APIs

## Fluxo de trabalho por projeto

1.  Definir escopo, usuários, ativos e modelo de ameaças.
2.  Escrever requisitos funcionais e não funcionais.
3.  Projetar arquitetura e controles de segurança.
4.  Implementar uma primeira versão funcional.
5.  Adicionar testes unitários, integração, fuzzing e carga quando
    aplicável.
6.  Executar análise estática, auditoria de dependências e busca de
    segredos.
7.  Documentar riscos, limitações, decisões e evidências.

## Controles de segurança transversais

-   **OWASP ASVS:** requisitos verificáveis para aplicações e serviços.
-   **OWASP Top 10 / API Security Top 10:** riscos de aplicações web e
    APIs.
-   **OWASP Cheat Sheet Series:** orientações práticas para
    autenticação, sessões, criptografia, logs e upload de arquivos.
-   **OWASP ML Security / LLM Top 10:** riscos específicos de sistemas
    ML e aplicações com LLM.
-   **OWASP SCVS / SCSVS:** verificação de componentes e segurança de
    smart contracts.
-   **NIST SSDF, NIST AI RMF e MITRE ATT&CK:** desenvolvimento seguro,
    gestão de riscos de IA e mapeamento de técnicas adversárias.

## Ferramentas recomendadas

  -----------------------------------------------------------------------
  Ferramenta                          Uso
  ----------------------------------- -----------------------------------
  `cargo fmt`, `cargo clippy`         Formatação e análise estática
                                      idiomática

  `cargo test`                        Testes automatizados

  `cargo audit`                       Vulnerabilidades conhecidas em
                                      dependências

  `cargo deny`                        Licenças, fontes e políticas de
                                      dependências

  `cargo fuzz`                        Fuzzing de parsers e entradas
                                      complexas

  `cargo geiger`                      Identificação de blocos `unsafe`

  `Miri`                              Detecção de determinados problemas
                                      de comportamento/aliasing

  `Gitleaks`                          Detecção de segredos

  `Semgrep`                           Regras de análise estática

  `Trivy`                             Verificação de imagens e artefatos

  `Syft` + `Cosign`                   SBOM e assinatura de artefatos
  -----------------------------------------------------------------------

## Definition of Done

-   [ ] README com objetivo, arquitetura, instalação e uso.
-   [ ] Diagramas de arquitetura e fluxo de dados.
-   [ ] Modelo de ameaças e registro de riscos.
-   [ ] Validação de entradas e tratamento seguro de erros.
-   [ ] Autenticação e autorização quando aplicável.
-   [ ] Sem segredos no código; padrões seguros.
-   [ ] Testes unitários e de integração no CI.
-   [ ] `cargo audit`, `cargo deny`, `cargo clippy` e busca de segredos.
-   [ ] Logs sem credenciais ou dados sensíveis.
-   [ ] Limitações conhecidas e próximos passos documentados.

## Estrutura sugerida do repositório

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

## Referências oficiais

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

## Licença

Escolha uma licença explícita para o repositório (por exemplo, MIT ou
Apache-2.0) e revise as licenças das dependências antes de distribuir o
projeto.
