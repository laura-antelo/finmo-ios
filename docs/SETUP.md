# Configuración del proyecto — Finmo

## 1. Introducción

Este documento describe la configuración inicial del entorno de desarrollo de Finmo y la organización de sus repositorios.

## 2. Repositorios

Finmo se organiza en dos repositorios:

| Repositorio | Tipo |
|---|---|
| `finmo-ios` | Aplicación iOS |
| `finmo-design-system` | Swift Package |

Ambos repositorios deberán configurarse de forma independiente y vincularse al mismo GitHub Project.

## 3. Entorno de desarrollo

Para desarrollar Finmo será necesario disponer de:

- macOS.
- Xcode.
- Git.
- SwiftLint.
- Acceso a los repositorios de GitHub.

La versión mínima de iOS y los requisitos concretos de Xcode se establecerán durante la configuración inicial.

### Organización local recomendada

```text
FinmoDevelopment/
├── finmo-ios/
└── finmo-design-system/
```

Cada directorio corresponderá a un repositorio Git independiente.

Opcionalmente se podrá utilizar un Workspace local de Xcode para trabajar con ambos repositorios desde una misma ventana.

## 4. Configuración de GitFlow

Cada repositorio deberá disponer de las siguientes ramas:

- `main`: código estable.
- `develop`: integración de cambios.

Las ramas temporales seguirán las convenciones:

- `feature/*`
- `fix/*`
- `docs/*`
- `refactor/*`
- `chore/*`

Consultar [CONTRIBUTING.md](../CONTRIBUTING.md) para las convenciones completas.

## 5. Configuración de la aplicación

El repositorio `finmo-ios` contendrá un proyecto Xcode de tipo iOS App desarrollado con SwiftUI.

La configuración inicial incluirá:

- Proyecto Xcode.
- Scheme compartido.
- Identificador de aplicación.
- Estructura inicial de carpetas.
- Configuración de pruebas.
- Dependencia de FinmoDesignSystem.

Los archivos necesarios del proyecto Xcode deberán estar versionados.

## 6. Configuración del Design System

El repositorio `finmo-design-system` contendrá un Swift Package independiente.

La configuración inicial incluirá:

- Archivo `Package.swift`.
- Target de librería FinmoDesignSystem.
- Target de pruebas.
- Estructura de Foundations, Components y Resources.
- Configuración de recursos del paquete.
- Plataforma mínima compatible con la aplicación.

## 7. Gestión de dependencias

La aplicación incorporará FinmoDesignSystem mediante Swift Package Manager.

Se utilizarán versiones publicadas del paquete para mantener una integración estable y reproducible.

Durante el desarrollo conjunto se podrá sustituir temporalmente la dependencia remota por una copia local.

No deberán integrarse configuraciones que dependan de rutas locales específicas de un equipo.

## 8. Configuración de GitHub Actions

Cada repositorio dispondrá de su propio workflow de integración continua.

### 8.1. Aplicación iOS

Acceder a:

**Settings → Secrets and variables → Actions → Variables**

Configurar las variables requeridas por el workflow:

| Variable | Valor |
|---|---|
| `IOS_PROJECT` | Ruta relativa del archivo `.xcodeproj` |
| `IOS_WORKSPACE` | Ruta relativa del `.xcworkspace`, si corresponde |
| `IOS_SCHEME` | Scheme compartido de Xcode |
| `IOS_DESTINATION` | Destino de simulador para ejecutar tests |

Se configurará `IOS_PROJECT` o `IOS_WORKSPACE` según la estructura definitiva de la aplicación.

Los valores deberán adaptarse al proyecto y a los simuladores disponibles en el runner.

### 8.2. Design System

El workflow deberá adaptarse a la estructura de un Swift Package y verificar:

- Calidad del código mediante SwiftLint.
- Compilación del paquete.
- Ejecución de pruebas.

Cuando el paquete utilice APIs específicas de iOS, la compilación y las pruebas deberán ejecutarse en un destino compatible mediante Xcode.

### 8.3. Validación

Ejecutar los workflows y comprobar que los jobs correspondientes finalizan correctamente.

Un job omitido (`Skipped`) no significa que se haya ejecutado correctamente.

Los workflows podrán requerir ajustes relacionados con dependencias, versiones de Xcode, firma o simuladores.

## 9. Configuración de Rulesets

Los Rulesets del repositorio plantilla no se transfieren automáticamente.

Acceder a:

**Settings → Rules → Rulesets**

Crear las siguientes reglas en ambos repositorios.

### Protect main

- Target: `main`.
- Enforcement: `Active`.
- Restrict deletions.
- Block force pushes.
- Require a pull request before merging.
- Required approvals: `0`.
- Require conversation resolution before merging.
- Merge methods permitidos: Merge y Squash.

### Protect develop

Aplicar las mismas protecciones a `develop`.

Una vez que la integración continua esté correctamente configurada y validada, establecer los status checks obligatorios.

Verificar que las reglas se aplican efectivamente según la visibilidad de los repositorios y el plan de GitHub.

## 10. Configuración de Labels

Mantener las etiquetas predeterminadas de GitHub y añadir cuando corresponda:

| Label | Descripción |
|---|---|
| `refactor` | Mejoras internas del código |
| `chore` | Mantenimiento y configuración |

Se mantendrán convenciones coherentes entre ambos repositorios.

## 11. Configuración de GitHub Projects

Ambos repositorios utilizarán el mismo GitHub Project:

**Finmo — iOS Development**

Las Issues se crearán en el repositorio correspondiente y se incorporarán al Project compartido.

Campos:

| Campo | Valores o tipo |
|---|---|
| Status | Todo, In Progress, In Review, Blocked, Done |
| Priority | Urgent, High, Medium, Low |
| Story Points | Number |
| Start Date | Date |
| End Date | Date |

Las fechas de inicio y finalización representan fechas reales, no fechas previstas.

Se podrán añadir vistas y filtros por repositorio para facilitar el seguimiento.

Se revisarán las automatizaciones del Project para garantizar que contemplen las Issues de ambos repositorios.

## 12. Configuración de Milestones

Cada repositorio mantendrá sus propios Milestones.

Los Milestones de la aplicación seguirán las versiones funcionales definidas en `roadmap.md`.

Los Milestones del Design System seguirán su propio ciclo de desarrollo y versionado.

## 13. Checklist final

### Aplicación iOS

- [ ] Proyecto Xcode incorporado.
- [ ] Rama `develop` creada.
- [ ] Scheme compartido configurado.
- [ ] Dependencia del Design System incorporada.
- [ ] Variables de Actions configuradas.
- [ ] SwiftLint validado.
- [ ] Build ejecutada correctamente.
- [ ] Tests ejecutados.
- [ ] Rulesets creados y verificados.
- [ ] Etiquetas revisadas.
- [ ] GitHub Project vinculado.
- [ ] README personalizado.

### Design System

- [ ] Swift Package creado.
- [ ] Rama `develop` creada.
- [ ] Estructura inicial configurada.
- [ ] Workflow de integración continua configurado.
- [ ] SwiftLint validado.
- [ ] Build ejecutada correctamente.
- [ ] Tests ejecutados.
- [ ] Rulesets creados y verificados.
- [ ] Etiquetas revisadas.
- [ ] GitHub Project vinculado.
- [ ] README personalizado.
- [ ] Primera versión del paquete publicada.

### Configuración compartida

- [ ] Ambos repositorios vinculados al mismo Project.
- [ ] Automatizaciones revisadas.
- [ ] Milestones iniciales configurados.
- [ ] Archivos temporales y credenciales excluidos.