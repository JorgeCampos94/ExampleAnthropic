# ProyectoDeAnthropic

## Descripción

Proyecto Android desarrollado en Kotlin que sirve como base para experimentar con **Skills** de Claude Code. El repositorio combina una aplicación Android estándar (configurada con Gradle Kotlin DSL) con una colección de Skills reutilizables que automatizan tareas de desarrollo, como la redacción de descripciones de Pull Requests.

## Objetivos

- Mantener una aplicación Android funcional como espacio de pruebas.
- Centralizar las Skills de Claude Code dentro del directorio `skills/`.
- Estandarizar y automatizar tareas recurrentes del flujo de desarrollo.
- Servir como referencia para la creación y organización de nuevas Skills.

## Estructura del Proyecto

```
ProyectoDeAnthropic/
├── app/                      # Módulo principal de la aplicación Android
│   └── src/
│       ├── main/             # Código fuente y recursos
│       ├── test/             # Pruebas unitarias
│       └── androidTest/      # Pruebas instrumentadas
├── skills/                   # Skills de Claude Code
│   └── pr-descriptions/      # Skill para redactar descripciones de PR
│       └── SKILL.md
├── gradle/                   # Configuración del wrapper de Gradle
├── build.gradle.kts          # Configuración de build raíz
├── settings.gradle.kts       # Configuración de módulos del proyecto
└── gradle.properties         # Propiedades de Gradle
```

## Skills Disponibles

| Skill | Descripción | Estado |
|-------|-------------|--------|
| pr-descriptions | Redacta descripciones de Pull Requests con un formato estandarizado (Qué / Por qué / Cambios) a partir del diff de la rama. | Estable |

## Instalación

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd ProyectoDeAnthropic

# Compilar el proyecto
./gradlew build
```

## Requisitos

- JDK 17 o superior.
- Android SDK configurado (`local.properties` con `sdk.dir`).
- Gradle (incluido mediante el wrapper `./gradlew`).

## Tecnologías Compatibles

- **Kotlin**
- **Android** (Gradle Kotlin DSL)
- **Gradle Wrapper**
- **Claude Code Skills**

## Roadmap

- [ ] Añadir nuevas Skills al directorio `skills/`.
- [ ] Incorporar pruebas unitarias e instrumentadas de ejemplo.
- [ ] Documentar el uso de cada Skill con ejemplos prácticos.
- [ ] Añadir un archivo `CHANGELOG.md`.
- [ ] Añadir una licencia al proyecto.

## Contribuciones

Las contribuciones son bienvenidas. Para colaborar:

1. Crea una rama a partir de `master`.
2. Realiza tus cambios siguiendo el estilo del proyecto.
3. Abre un Pull Request describiendo el qué y el por qué de los cambios.

## Licencia

Pendiente de definir.
