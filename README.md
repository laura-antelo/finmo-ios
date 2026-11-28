# finmo.

**Tus finanzas, a tu ritmo.**

Finmo es una aplicación iOS de finanzas personales diseñada para registrar ingresos y gastos, analizar su evolución y planificar presupuestos y objetivos de ahorro.

Su objetivo es ofrecer una experiencia sencilla, visual y personalizable, sin conexiones bancarias y con control total sobre los datos registrados.

## Funcionalidades previstas

- Registro y gestión de ingresos y gastos.
- Balance personal con saldo inicial configurable.
- Análisis de ingresos, gastos y ahorro.
- Presupuestos mensuales por categoría.
- Objetivos de ahorro y planificación financiera.
- Personalización de categorías y preferencias.

## Tecnologías

- Swift.
- SwiftUI.
- MVVM.
- Observation.
- Core Data.
- Swift Package Manager.
- XCTest.
- SwiftLint.
- GitHub Actions.

## Organización del proyecto

Finmo se organiza en dos repositorios independientes:

| Repositorio | Responsabilidad |
|---|---|
| `finmo-ios` | Aplicación iOS, lógica de negocio, navegación y persistencia. |
| `finmo-design-system` | Sistema de diseño, estilos, recursos y componentes visuales reutilizables. |

La aplicación consumirá el Design System como una dependencia mediante Swift Package Manager.

Ambos repositorios compartirán un único GitHub Project para centralizar la planificación y el seguimiento del desarrollo.

## Desarrollo

El proyecto se desarrolla de forma incremental, comenzando por una primera versión centrada en el registro de movimientos y la consulta del balance.

**Estado:** En planificación y diseño.

**Plataforma:** iOS.

## Documentación

- [Visión del producto](docs/product-vision.md)
- [Requisitos funcionales](docs/functional-requirements.md)
- [Navegación y estructura](docs/navigation.md)
- [Roadmap](docs/roadmap.md)
- [Arquitectura técnica](docs/architecture.md)
- [Configuración del proyecto](docs/SETUP.md)

Las convenciones de desarrollo y contribución están disponibles en [CONTRIBUTING.md](CONTRIBUTING.md).