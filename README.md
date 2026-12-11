# RumbaMatch

Hola, soy Mateo Alcalá, ingeniero de sistemas de Sincelejo, Colombia.

RumbaMatch es una aplicación móvil en la que he venido trabajando como proyecto personal. La idea es que las personas puedan conocer gente, encontrar lugares para salir y comunicarse entre ellas.

El proyecto también me ha servido para aprender y familiarizarme con tecnologías que no había utilizado antes.

## ¿Qué tiene la aplicación?

- Registro, inicio de sesión y perfiles de usuario.
- Chat, conexiones entre usuarios y envío de contenido multimedia.
- Mapa de lugares cercanos y geolocalización.
- Notificaciones, verificación de usuarios y sistema de recompensas.
- Panel de administración y moderación.

## Tecnologías utilizadas

| Parte del proyecto | Tecnologías |
| --- | --- |
| Aplicación móvil | Flutter y Dart |
| Backend | TypeScript, Node.js y Firebase Cloud Functions |
| Base de datos y archivos | Cloud Firestore y Firebase Storage |
| Autenticación y seguridad | Firebase Authentication, App Check y reglas de acceso |
| Comunicación | Socket.IO (cliente) y Firebase Cloud Messaging |
| Herramientas | Git, GitHub y Firebase CLI |

La aplicación está organizada en pantallas, modelos, repositorios y servicios. También cuenta con pruebas y herramientas de diagnóstico de Firebase.

## Cómo está organizada la app

```mermaid
flowchart TD
    A[Aplicación Flutter / Dart] --> B[Firebase Authentication]
    A --> C[Cloud Firestore]
    A --> D[Firebase Storage]
    A --> E[Cloud Functions: TypeScript / Node.js]
    E --> C
    E --> D
    E --> F[Notificaciones FCM]
    F --> A
```

## Capturas de la app

Algunas pantallas del proyecto. Oculté datos personales para poder compartirlas.

| Lugares cercanos | Mapa de lugares | Chat |
| :---: | :---: | :---: |
| <img src="capturas/lugares.jpg" width="220" alt="Lugares cercanos"> | <img src="capturas/mapa.jpg" width="220" alt="Mapa de lugares"> | <img src="capturas/chat.jpg" width="220" alt="Mensajería"> |

| Perfil | Verificación y recompensas |
| :---: | :---: |
| <img src="capturas/perfil.jpg" width="220" alt="Información del perfil"> | <img src="capturas/verificacion.jpg" width="220" alt="Verificación y recompensas"> |

## Sobre este repositorio

Aquí comparto información sobre RumbaMatch y su desarrollo. El código completo de la aplicación se mantiene en un repositorio privado.

[Mi perfil de GitHub](https://github.com/MateoAlcala)
