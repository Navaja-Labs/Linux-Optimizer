# Contributing to Linux Optimizer

Thank you for your interest in contributing to **Linux Optimizer**, a free and open-source project maintained by **Navaja Labs**. Contributions of code, documentation, testing, bug reports, and thoughtful feature proposals are welcome.

[Español](#contribuir-a-linux-optimizer)

## Before you start

- Read the [README](README.md) to understand the project's goals, current capabilities, and limitations.
- Linux Optimizer is **Linux-only**. Do not add Windows or macOS support unless the project direction changes.
- The project is in early development (`0.1.0-SNAPSHOT`). Features and internal APIs may change.
- Do not claim guaranteed FPS gains or universal compatibility. Detection and recommendations must reflect what the system actually reports.

## Ways to contribute

- Report reproducible bugs and compatibility problems.
- Improve diagnostics, distribution detection, accessibility, localization, or documentation.
- Add tests for existing behavior and new functionality.
- Propose focused features that fit the project's safety-first approach.

For substantial changes, open an issue or discussion first so the scope can be agreed before significant work begins.

## Development setup

Requirements:

- Linux
- JDK 21
- Maven (the repository also includes bootstrap/packaging scripts)
- Git

Clone the repository:

```bash
git clone https://github.com/Navaja-Labs/Linux-Optimizer.git
cd Linux-Optimizer
```

Build and run the test suite:

```bash
mvn test
mvn package
```

You can also use the project's scripts:

```bash
bash scripts/bootstrap.sh
bash scripts/package.sh
bash scripts/launch.sh --diagnostics
```

Launch the graphical interface with:

```bash
bash scripts/launch.sh --gui
```

Use the scripts and commands documented in the current README if they change.

## Pull request guidelines

1. Fork the repository and create a focused branch from `main`.
2. Keep each pull request limited to one logical change.
3. Explain the problem, the solution, and any relevant trade-offs.
4. Add or update tests when behavior changes.
5. Update documentation and translations when user-facing behavior or commands change.
6. Run `mvn test` and `mvn package`; include the results in your pull request.
7. Review your diff and remove unrelated changes, generated build output, personal data, and machine-specific configuration.
8. Open a pull request against `main` and describe how reviewers can verify it.

Keep code readable and consistent with the surrounding Java style. Prefer small, testable components and clear error handling. Avoid introducing dependencies without explaining why they are needed.

## Safety and system changes

Linux Optimizer can inspect system information and offer optional operations that affect a Linux installation. Contributions in this area must follow these rules:

- Never run privileged commands, install packages, enable services, or change system settings silently.
- Show users what an operation will do and require explicit confirmation before making changes.
- Prefer read-only inspection by default.
- Validate distribution, package manager, paths, and command availability before acting; do not assume all distributions behave alike.
- Avoid destructive commands and broad cleanup. Provide a clear rollback path for reversible changes.
- Do not collect, upload, or expose personal/system information without a clear user-facing reason and consent.
- Never hard-code credentials, tokens, or private machine information.

Changes to package installation, drivers, kernels, boot configuration, power management, storage, or privileged operations need especially careful tests and documentation.

## Bug reports

When reporting a bug, include:

- A clear title and description.
- Steps to reproduce the issue.
- Expected behavior and actual behavior.
- Linux distribution and version, kernel, desktop environment, and Java version, when relevant.
- Relevant terminal output or logs, with usernames, hostnames, serial numbers, IP addresses, and other sensitive information removed.
- Whether the issue also occurs on the latest version of the default branch.

Do not attach full diagnostic reports without checking them for private information first.

## Feature proposals

Describe the use case, expected behavior, affected distributions, possible risks, and how the feature could be tested. Small, specific proposals are easier to review than broad rewrites.

## Security issues

Please do not publish exploitable security vulnerabilities, credential leaks, or sensitive system-change flaws in a public issue. Use GitHub's **Report a vulnerability** feature on the repository's Security tab when it is available. If that option is unavailable, contact the maintainers privately through an official channel listed on the Navaja Labs GitHub organization.

## License

By submitting a contribution, you agree that it may be distributed under the repository's **GNU General Public License v3.0**. You retain copyright to your contribution; please ensure you have the right to submit all code and content included in your pull request.

---

# Contribuir a Linux Optimizer

Gracias por tu interés en contribuir a **Linux Optimizer**, un proyecto libre y de código abierto mantenido por **Navaja Labs**. Son bienvenidas las contribuciones de código, documentación, pruebas, reportes de errores y propuestas de mejoras.

## Antes de comenzar

- Lee el [README](README.md) para conocer los objetivos, las funciones actuales y las limitaciones del proyecto.
- Linux Optimizer es **exclusivo para Linux**. No agregues compatibilidad con Windows o macOS salvo que la dirección del proyecto cambie.
- El proyecto está en una etapa temprana (`0.1.0-SNAPSHOT`); sus funciones y APIs internas pueden cambiar.
- No prometas aumentos garantizados de FPS ni compatibilidad universal. Los diagnósticos deben reflejar los datos reales que proporciona el sistema.

## Formas de contribuir

- Reportar errores reproducibles y problemas de compatibilidad.
- Mejorar diagnósticos, detección de distribuciones, accesibilidad, traducciones o documentación.
- Añadir pruebas para funciones existentes y nuevas.
- Proponer mejoras concretas que respeten el enfoque de seguridad del proyecto.

Para cambios grandes, abre primero un issue o una discusión y acuerda el alcance antes de comenzar un trabajo considerable.

## Preparar el entorno

Requisitos:

- Linux
- JDK 21
- Maven (el repositorio también incluye scripts de preparación y compilación)
- Git

Clona el repositorio:

```bash
git clone https://github.com/Navaja-Labs/Linux-Optimizer.git
cd Linux-Optimizer
```

Compila y ejecuta las pruebas:

```bash
mvn test
mvn package
```

También puedes utilizar los scripts del proyecto:

```bash
bash scripts/bootstrap.sh
bash scripts/package.sh
bash scripts/launch.sh --diagnostics
```

Para iniciar la interfaz gráfica:

```bash
bash scripts/launch.sh --gui
```

Si los comandos cambian, sigue las instrucciones actualizadas del README.

## Guía para pull requests

1. Crea un fork y abre una rama enfocada a partir de `main`.
2. Mantén cada pull request limitado a un cambio lógico.
3. Explica el problema, la solución y las decisiones importantes.
4. Añade o actualiza pruebas cuando cambie el comportamiento.
5. Actualiza la documentación y las traducciones cuando cambien funciones, mensajes o comandos visibles.
6. Ejecuta `mvn test` y `mvn package`; incluye los resultados en el pull request.
7. Revisa los cambios y elimina archivos generados, datos personales y configuraciones específicas de tu equipo.
8. Abre el pull request hacia `main` e indica cómo verificarlo.

Mantén el código legible y coherente con el estilo Java existente. Prefiere componentes pequeños, fáciles de probar y con manejo claro de errores. Si agregas dependencias, explica por qué son necesarias.

## Seguridad y cambios en el sistema

Linux Optimizer puede inspeccionar información del sistema y ofrecer operaciones opcionales que afectan una instalación Linux. Toda contribución relacionada debe cumplir estas reglas:

- Nunca ejecutes comandos privilegiados, instales paquetes, habilites servicios ni cambies ajustes del sistema en silencio.
- Explica qué hará una operación y solicita confirmación explícita antes de ejecutarla.
- Prioriza las inspecciones de solo lectura.
- Valida la distribución, el gestor de paquetes, las rutas y la disponibilidad de comandos; no asumas que todas las distribuciones funcionan igual.
- Evita comandos destructivos y limpiezas generales. Ofrece una forma clara de revertir los cambios reversibles.
- No recopiles, subas ni expongas información personal o del sistema sin una razón clara y consentimiento.
- Nunca incluyas credenciales, tokens o datos privados de equipos en el código.

Los cambios relacionados con instalación de paquetes, controladores, kernels, arranque, energía, almacenamiento u operaciones privilegiadas requieren pruebas y documentación especialmente cuidadosas.

## Reportar errores

Incluye:

- Título y descripción claros.
- Pasos para reproducir el problema.
- Comportamiento esperado y comportamiento observado.
- Distribución y versión de Linux, kernel, entorno de escritorio y versión de Java, cuando corresponda.
- Salida de terminal o registros relevantes, eliminando nombres de usuario, nombres de equipo, números de serie, direcciones IP y otros datos sensibles.
- Si el problema también ocurre con la versión más reciente de la rama principal.

No adjuntes informes de diagnóstico completos sin comprobar primero que no contengan información privada.

## Propuestas de funciones

Explica el caso de uso, el comportamiento esperado, las distribuciones afectadas, los posibles riesgos y cómo se podría probar la función. Las propuestas pequeñas y concretas son más fáciles de revisar.

## Problemas de seguridad

No publiques en un issue público vulnerabilidades explotables, filtraciones de credenciales o fallos sensibles en operaciones del sistema. Utiliza la opción **Report a vulnerability** de la pestaña Security del repositorio cuando esté disponible. Si no aparece, contacta en privado con los mantenedores mediante un canal oficial publicado en la organización Navaja Labs.

## Licencia

Al enviar una contribución, aceptas que pueda distribuirse bajo la **GNU General Public License v3.0** del repositorio. Conservas los derechos de autor de tu contribución; asegúrate de tener permiso para enviar todo el código y contenido incluido en tu pull request.
