# RumbaMatch | Portafolio de desarrollo de software

**Mateo Alcalá Olmos** · Ingeniería de Sistemas · Sincelejo, Colombia  
[Perfil de GitHub](https://github.com/MateoAlcala)

## Sobre el proyecto

RumbaMatch es un proyecto personal de una aplicación móvil de conexión social. Reúne interfaces de usuario, perfiles, descubrimiento de personas y lugares, mensajería, geolocalización y servicios en la nube.

Este repositorio presenta el proyecto con fines de portafolio profesional. El código fuente de la aplicación original permanece privado.

## Funcionalidades del proyecto

- Registro, inicio de sesión y gestión de perfiles.
- Descubrimiento, mapas y geolocalización.
- Solicitudes de conexión y mensajería en tiempo real.
- Gestión de contenido multimedia y notificaciones.
- Panel administrativo, moderación y verificación de identidad.

## Tecnologías utilizadas en el proyecto

| Área | Tecnologías |
| --- | --- |
| Frontend móvil | Flutter, Dart |
| Backend | TypeScript, Node.js 22, Firebase Cloud Functions |
| Datos y autenticación | Cloud Firestore (NoSQL), Firebase Authentication |
| Archivos | Firebase Storage |
| Comunicación y notificaciones | Socket.IO (cliente), Firebase Cloud Messaging |
| Seguridad | Firebase App Check, reglas de Firestore y Storage |
| Diagnóstico | Firebase Crashlytics y Analytics |
| Herramientas | Git, GitHub, Firebase CLI, Flutter Test, emuladores de Firebase |

## Arquitectura general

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

La aplicación separa las pantallas y componentes visuales de los modelos, repositorios y servicios. El backend utiliza funciones en la nube para gestionar operaciones de negocio. El proyecto incluye configuración de reglas de acceso, índices y pruebas unitarias y de integración con emuladores.

## Mi enfoque profesional

RumbaMatch forma parte de mi experiencia práctica en proyectos personales. Actualmente estoy fortaleciendo mis fundamentos de programación y mi autonomía técnica, con interés en oportunidades junior de desarrollo frontend móvil, backend y full stack.

Durante el proyecto he recurrido a documentación técnica, investigación de soluciones y herramientas de desarrollo asistido. Mi objetivo es seguir aprendiendo, comprender mejor la arquitectura y adquirir experiencia trabajando en equipo.

## Demostración y código

Este portafolio documenta el proyecto sin publicar el código privado ni datos de usuarios. Una demostración de las funcionalidades puede coordinarse durante un proceso de selección. Las capturas o videos podrán incorporarse cuando estén disponibles y revisados para proteger la privacidad de los usuarios.

---

**Mateo Alcalá Olmos** · Ingeniero de Sistemas · [GitHub](https://github.com/MateoAlcala)
