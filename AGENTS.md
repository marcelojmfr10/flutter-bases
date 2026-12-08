# AGENTS.md — hello_world_app

Primer proyecto: contador.

## Stack

- Flutter
- Dart SDK ^3.13.5

## Comandos

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `flutter test` | Tests |
| `flutter build apk` | Build Android |

## Estructura

| Ruta | Contenido |
|---|---|
| `lib/presentation/screens/counter/` | Pantallas de contador |

## Arquitectura

- Estado local con `setState`.

## Convenciones

- `snake_case` en archivos, `PascalCase` en clases; barrel files donde existan.
- Lint con `flutter_lints` (`analysis_options.yaml`).

Más detalle en [README.md](./README.md).
