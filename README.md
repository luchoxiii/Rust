# 🦀 Rust

Guía completa para instalar, configurar y comenzar a desarrollar aplicaciones utilizando **Rust**, el lenguaje de programación enfocado en rendimiento, seguridad de memoria y concurrencia.

## 📋 Índice

- [1. Requisitos previos](#1-requisitos-previos)
- [2. Instalación en Windows](#2-instalación-en-windows)
- [3. Instalación en Linux](#3-instalación-en-linux)
- [4. Instalación en macOS](#4-instalación-en-macos)
- [5. Verificar la instalación](#5-verificar-la-instalación)
- [6. Configurar Cargo](#6-configurar-cargo)
- [7. Crear el primer proyecto](#7-crear-el-primer-proyecto)
- [8. Compilar y ejecutar](#8-compilar-y-ejecutar)
- [9. Actualizar Rust](#9-actualizar-rust)
- [10. Desinstalar Rust](#10-desinstalar-rust)
- [11. Recursos oficiales](#11-recursos-oficiales)

## 1. Requisitos previos

Antes de instalar Rust, se recomienda disponer de:

- Sistema operativo Windows, Linux o macOS.
- Conexión a Internet.
- Terminal o consola de comandos.
- Permisos para instalar programas.
- Un editor de código (recomendado: Visual Studio Code).

Rust utiliza **rustup** para administrar las instalaciones y versiones del compilador.

La instalación incluye:

| Herramienta | Descripción |
|---|---|
| `rustc` | Compilador de Rust. |
| `cargo` | Gestor de paquetes, dependencias y proyectos. |
| `rustup` | Administrador de versiones y toolchains. |
| `rustfmt` | Formateador de código. |
| `clippy` | Herramienta de análisis estático y buenas prácticas. |

## 2. Instalación en Windows

### Paso 1. Descargar Rustup

Ingresar al sitio oficial:

https://www.rust-lang.org/tools/install

Descargar el instalador `rustup-init.exe`.

También se puede utilizar PowerShell:

```powershell
winget install Rustlang.Rustup
```

### Paso 2. Ejecutar el instalador

Abrir el instalador y seleccionar la opción predeterminada:

```text
1) Proceed with standard installation
```

Esto instalará la cadena de herramientas estándar de Rust.

### Paso 3. Instalar herramientas de compilación

Para compilar proyectos que necesitan el enlazador y las herramientas nativas de Windows, instalar **Visual Studio Build Tools**.

Descarga:

https://visualstudio.microsoft.com/visual-cpp-build-tools/

Durante la instalación, seleccionar:

- Desktop development with C++
- MSVC C++ Build Tools.
- Windows SDK.

Reiniciar la terminal después de completar la instalación.

## 3. Instalación en Linux

Rust se instala mediante `rustup`.

### Paso 1. Instalar dependencias

En Ubuntu y Debian:

```bash
sudo apt update
sudo apt install build-essential curl
```

### Paso 2. Instalar Rustup

Ejecutar:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Seleccionar la instalación predeterminada.

### Paso 3. Configurar el entorno

Ejecutar:

```bash
source "$HOME/.cargo/env"
```

Si se utiliza una terminal nueva, normalmente Cargo se incorpora automáticamente al PATH.

## 4. Instalación en macOS

### Paso 1. Instalar las herramientas de desarrollo

Abrir la terminal y ejecutar:

```bash
xcode-select --install
```

Esto instala las herramientas de línea de comandos de Apple.

### Paso 2. Instalar Rustup

Ejecutar:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Seleccionar la instalación predeterminada.

### Paso 3. Configurar el entorno

```bash
source "$HOME/.cargo/env"
```

## 5. Verificar la instalación

Abrir una terminal y ejecutar:

```bash
rustc --version
cargo --version
rustup --version
```

Si la instalación fue correcta, se mostrarán las versiones correspondientes.

Ejemplo:

```text
rustc 1.xx.x
cargo 1.xx.x
rustup 1.xx.x
```

También se puede comprobar la configuración:

```bash
rustup show
```

## 6. Configurar Cargo

Cargo es el gestor de paquetes y sistema de compilación de Rust.

Permite:

- Crear proyectos.
- Administrar dependencias.
- Compilar aplicaciones.
- Ejecutar pruebas.
- Generar documentación.
- Publicar paquetes.

### Instalar herramientas adicionales

Instalar Rustfmt:

```bash
rustup component add rustfmt
```

Instalar Clippy:

```bash
rustup component add clippy
```

Verificar:

```bash
cargo fmt --version
cargo clippy --version
```

## 7. Crear el primer proyecto

Crear un proyecto nuevo:

```bash
cargo new hello_rust
```

Ingresar al directorio:

```bash
cd hello_rust
```

La estructura generada será:

```text
hello_rust/
│
├── Cargo.toml
├── Cargo.lock
└── src/
    └── main.rs
```

### Explicación de los archivos

| Archivo | Función |
|---|---|
| `Cargo.toml` | Configuración del proyecto y dependencias. |
| `Cargo.lock` | Registro de versiones exactas de dependencias. |
| `src/main.rs` | Punto de entrada de la aplicación. |

## 8. Compilar y ejecutar

### Ejecutar el proyecto

```bash
cargo run
```

### Compilar sin ejecutar

```bash
cargo build
```

### Compilar en modo optimizado

```bash
cargo build --release
```

### Ejecutar pruebas

```bash
cargo test
```

### Formatear el código

```bash
cargo fmt
```

### Analizar el código

```bash
cargo clippy
```

### Ejemplo de código

Archivo: `src/main.rs`

```rust
fn main() {
    println!("¡Hola, mundo desde Rust!");
}
```

## 9. Actualizar Rust

Para actualizar Rust y sus componentes:

```bash
rustup update
```

Consultar las versiones instaladas:

```bash
rustup show
```

Consultar las toolchains disponibles:

```bash
rustup toolchain list
```

## 10. Desinstalar Rust

Para eliminar Rust y las herramientas administradas por Rustup:

```bash
rustup self uninstall
```

Confirmar la operación cuando el instalador lo solicite.

## 11. Recursos oficiales

- [Sitio oficial de Rust](https://www.rust-lang.org/)
- [Documentación oficial](https://doc.rust-lang.org/)
- [The Rust Programming Language - The Book](https://doc.rust-lang.org/book/)
- [Rustup](https://rustup.rs/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)
- [Rust Playground](https://play.rust-lang.org/)

---

## Videos

### Español

- [Aprende Rust Minudev](https://www.youtube.com/watch?v=WMeM7-JswKQ/)

### Ingles

---

