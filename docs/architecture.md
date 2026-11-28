# Arquitectura técnica — Finmo

## 1. Introducción

Este documento recoge las decisiones técnicas y los principios arquitectónicos de Finmo, una aplicación nativa para iOS orientada a la gestión de finanzas personales.

La arquitectura deberá facilitar el desarrollo incremental, la separación de responsabilidades, la reutilización de componentes, las pruebas automatizadas y la evolución futura del producto.

## 2. Stack tecnológico

| Área | Tecnología |
|---|---|
| Plataforma | iOS |
| Lenguaje | Swift |
| Interfaz de usuario | SwiftUI |
| Arquitectura de presentación | MVVM |
| Gestión del estado | Observation |
| Navegación | NavigationStack y Router |
| Persistencia local | Core Data |
| Acceso a datos | Repository Pattern |
| Inyección de dependencias | Inicializadores y composición de dependencias |
| Gestión de dependencias | Swift Package Manager |
| Sistema de diseño | FinmoDesignSystem |
| Pruebas | XCTest |
| Calidad de código | SwiftLint |
| Integración continua | GitHub Actions |

La versión mínima de iOS se determinará durante la configuración inicial del proyecto y deberá ser compatible con las tecnologías seleccionadas.

## 3. Principios arquitectónicos

- **Separación de responsabilidades:** cada componente tendrá una función claramente definida.
- **Modularización:** el sistema de diseño se desarrollará independientemente de la aplicación.
- **Bajo acoplamiento:** las capas superiores dependerán de abstracciones cuando sea apropiado.
- **Reutilización:** se priorizará el uso de componentes visuales y servicios compartidos.
- **Testabilidad:** la lógica de negocio podrá verificarse independientemente de la interfaz y la persistencia.
- **Desarrollo incremental:** se evitará introducir complejidad que no aporte valor a las funcionalidades actuales.
- **Persistencia local:** la aplicación funcionará sin conexión y sin necesidad de crear una cuenta.
- **Evolución futura:** la arquitectura facilitará la incorporación de servicios remotos y mecanismos de sincronización.

## 4. Organización de repositorios

Finmo se organizará en dos repositorios independientes.

### 4.1. finmo-ios

Repositorio principal de la aplicación.

Será responsable de:

- Pantallas y funcionalidades de Finmo.
- Lógica de presentación.
- Lógica de negocio.
- Navegación.
- Persistencia local.
- Gestión de dependencias.
- Integración con servicios externos en versiones futuras.

### 4.2. finmo-design-system

Repositorio dedicado al sistema de diseño de Finmo.

Se desarrollará como un Swift Package independiente y será responsable de:

- Tokens de diseño.
- Colores y estilos semánticos.
- Tipografías.
- Espaciados, tamaños y radios.
- Componentes visuales reutilizables.
- Recursos gráficos.
- Documentación y ejemplos de uso de componentes.

El Design System no dependerá de la aplicación ni contendrá lógica financiera, persistencia, repositorios o servicios específicos del producto.

### 4.3. Relación entre repositorios

`finmo-ios` consumirá `FinmoDesignSystem` mediante Swift Package Manager.

La dependencia será unidireccional: la aplicación dependerá del Design System, pero el Design System no dependerá de la aplicación.

Cada repositorio dispondrá de su propio historial Git, ramas, Pull Requests, versiones e integración continua.

## 5. Organización de la aplicación

La estructura inicial prevista para `finmo-ios` será:

```text
Finmo/
├── App/
├── Presentation/
│   ├── Navigation/
│   ├── Features/
│   └── Components/
├── Domain/
│   ├── Models/
│   ├── Repositories/
│   └── UseCases/
├── Data/
│   ├── Repositories/
│   └── Mappers/
├── Infrastructure/
│   └── Persistence/
├── Dependencies/
└── Resources/
```

La estructura podrá evolucionar conforme aumente la complejidad de la aplicación.

### App

Contendrá el punto de entrada de la aplicación y su configuración inicial.

### Presentation

Responsable de la interfaz, el estado de presentación y la interacción con el usuario.

Contendrá:

- Vistas SwiftUI.
- ViewModels.
- Routers y configuración de navegación.
- Componentes específicos de la aplicación.
- Pantallas organizadas por funcionalidades.

Las vistas consumirán los componentes y estilos proporcionados por FinmoDesignSystem.

### Domain

Contendrá los conceptos y las reglas de negocio de Finmo.

Incluirá:

- Modelos de dominio.
- Protocolos de repositorios.
- Casos de uso cuando la complejidad de una operación lo justifique.
- Reglas y cálculos financieros.

El dominio será independiente de SwiftUI, Core Data y FinmoDesignSystem.

### Data

Contendrá las implementaciones de acceso a datos.

Incluirá:

- Repositorios concretos.
- Conversión entre entidades persistidas y modelos de dominio.
- Operaciones de consulta y almacenamiento.

### Infrastructure

Contendrá los mecanismos técnicos que dan soporte a la aplicación.

Inicialmente incluirá:

- Configuración de Core Data.
- Gestión de contextos de persistencia.
- Servicios técnicos compartidos.

En versiones futuras podrá incorporar clientes HTTP y mecanismos de sincronización.

### Dependencies

Centralizará la creación y conexión de los componentes de la aplicación.

Se priorizará la inyección mediante inicializadores para facilitar las pruebas y sustituir implementaciones.

### Resources

Contendrá los recursos específicos de la aplicación, como textos localizados y recursos gráficos que no pertenezcan al Design System.

## 6. Organización del Design System

La estructura inicial prevista para `finmo-design-system` será:

```text
finmo-design-system/
├── Package.swift
├── Sources/
│   └── FinmoDesignSystem/
│       ├── Foundations/
│       │   ├── Colors/
│       │   ├── Typography/
│       │   ├── Spacing/
│       │   └── Shapes/
│       ├── Components/
│       └── Resources/
├── Tests/
│   └── FinmoDesignSystemTests/
└── docs/
```

### Foundations

Contendrá los valores fundamentales del sistema de diseño:

- Paleta de colores.
- Tokens semánticos.
- Tipografías y estilos de texto.
- Espaciados.
- Tamaños.
- Radios y formas.
- Sombras y otros estilos visuales.

Los valores deberán mantener la coherencia con el sistema de diseño definido en Figma.

### Components

Contendrá componentes SwiftUI reutilizables, como:

- Botones.
- Campos de texto.
- Cards.
- Badges.
- Selectores.
- Barras de progreso.
- Estados vacíos.

Los componentes se desarrollarán progresivamente conforme sean necesarios en la aplicación.

### Resources

Contendrá los recursos propios del sistema de diseño, incluyendo fuentes, iconos y otros recursos visuales compartidos.

### API pública

Únicamente se expondrán mediante modificadores de acceso público los elementos necesarios para consumir el Design System desde otros módulos.

Los detalles internos de implementación permanecerán encapsulados.

## 7. Arquitectura de presentación

Finmo utilizará MVVM como patrón de presentación.

### Model

Representará los datos y conceptos utilizados por la aplicación.

### View

Representará la interfaz mediante SwiftUI.

Será responsable de:

- Mostrar el estado de presentación.
- Recibir interacciones del usuario.
- Utilizar componentes del Design System.
- Comunicar acciones al ViewModel.

### ViewModel

Será responsable de:

- Gestionar el estado de presentación.
- Procesar acciones del usuario.
- Coordinar operaciones mediante repositorios o casos de uso.
- Exponer los datos necesarios para representar la interfaz.
- Gestionar estados de carga y error cuando corresponda.

Se utilizará Observation para permitir que las vistas reaccionen a los cambios del estado.

## 8. Navegación

La navegación se implementará utilizando las herramientas declarativas de SwiftUI.

Se utilizarán:

- TabView para la navegación principal.
- NavigationStack para la navegación jerárquica.
- Presentaciones modales cuando corresponda.
- Routers para centralizar la gestión de rutas cuando sea necesario.

La estructura funcional de navegación se describe en `navigation.md`.

## 9. Flujo de datos

El flujo habitual será:

1. El usuario interactúa con una vista SwiftUI.
2. La vista comunica la acción al ViewModel.
3. El ViewModel utiliza los repositorios o casos de uso correspondientes.
4. El repositorio obtiene o modifica los datos.
5. El ViewModel actualiza el estado de presentación.
6. SwiftUI actualiza automáticamente las vistas que dependen de dicho estado.

## 10. Persistencia

### 10.1. Persistencia local

Finmo utilizará Core Data para almacenar localmente la información financiera.

La primera versión incluirá los datos necesarios para gestionar movimientos, categorías predefinidas y saldo inicial.

### 10.2. Independencia del almacenamiento

Los repositorios expondrán contratos definidos mediante protocolos.

Los ViewModels y la lógica de dominio no accederán directamente a `NSManagedObject`, `NSManagedObjectContext` ni otros tipos específicos de Core Data.

Las implementaciones de persistencia serán responsables de transformar las entidades almacenadas en modelos de dominio.

### 10.3. Consideraciones financieras

- Los importes se representarán mediante `Decimal` en el dominio.
- Los movimientos dispondrán de identificadores estables.
- El balance se calculará a partir del saldo inicial y los movimientos registrados.
- Las operaciones de almacenamiento deberán preservar la consistencia de los datos.

## 11. Evolución hacia persistencia remota

La primera versión funcionará exclusivamente con almacenamiento local.

En una versión posterior podrá incorporarse una cuenta de usuario opcional y sincronización con un servicio remoto.

La arquitectura deberá facilitar:

- Incorporar un cliente de API.
- Añadir mecanismos de autenticación.
- Mantener una copia local de los datos.
- Sincronizar modificaciones entre dispositivos.
- Gestionar conflictos y eliminaciones.
- Recuperarse de interrupciones de conectividad.

La sincronización requerirá una estrategia específica y no se considerará únicamente un cambio de implementación del repositorio.

No se seleccionará todavía un proveedor remoto.

## 12. Gestión de dependencias

Swift Package Manager será el mecanismo principal de gestión de dependencias.

FinmoDesignSystem se incorporará a la aplicación como un paquete remoto versionado.

Durante el desarrollo conjunto de ambos repositorios se podrá utilizar temporalmente una copia local del paquete para probar cambios antes de publicar una nueva versión.

La configuración compartida de la aplicación deberá permitir resolver las dependencias sin depender de rutas locales específicas de un equipo.

Se versionará el archivo `Package.resolved` de la aplicación para mantener una resolución reproducible de sus dependencias.

## 13. Versionado

La aplicación y el Design System seguirán estrategias de versionado semántico independientes.

Las versiones del Design System no tendrán que coincidir con las versiones de la aplicación.

Cuando una funcionalidad requiera modificaciones en el Design System:

1. Se desarrollarán y verificarán los cambios en su repositorio.
2. Se integrarán mediante una Pull Request.
3. Se publicará una nueva versión del paquete.
4. Se actualizará la dependencia en `finmo-ios`.
5. Se verificará la integración en la aplicación.

## 14. Pruebas y calidad

Cada repositorio dispondrá de sus propias pruebas y mecanismos de integración continua.

En la aplicación se priorizarán las pruebas de:

- Cálculos financieros.
- Reglas de validación.
- Casos de uso.
- ViewModels.
- Repositorios y persistencia.

En el Design System se priorizarán:

- Validación de tokens y recursos.
- Pruebas de utilidades y comportamientos verificables.
- Previsualizaciones de componentes.
- Verificación de estados visuales y accesibilidad.

SwiftLint y GitHub Actions ayudarán a mantener la calidad y verificar los cambios antes de su integración.

## 15. Organización del desarrollo

Ambos repositorios seguirán un flujo de trabajo basado en GitFlow.

Las Issues se crearán en el repositorio responsable de cada cambio y se gestionarán desde un único GitHub Project compartido.

Cuando una funcionalidad requiera cambios en ambos repositorios, se crearán Issues independientes y se establecerán referencias entre ellas.

Cada repositorio mantendrá sus propios Milestones y versiones.

## 16. Evolución de la arquitectura

La arquitectura se revisará conforme se incorporen funcionalidades.

Se evitará introducir capas, abstracciones o dependencias que no respondan a necesidades concretas del producto.

Las decisiones técnicas relevantes se documentarán antes de implementar cambios estructurales significativos.

## 17. Documentación relacionada

- [Visión del producto](product-vision.md)
- [Requisitos funcionales](functional-requirements.md)
- [Navegación](navigation.md)
- [Roadmap](roadmap.md)