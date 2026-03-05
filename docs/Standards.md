# Estándares del Proyecto

## 1. Idioma y Nomenclatura
- **Código Fuente**: Todo el código (clases, métodos, variables, archivos, carpetas) debe escribirse en **Inglés**.
- **Documentación**: Los archivos en la carpeta `docs/` y el archivo `README.md` deben escribirse en **Español**.
- **Comentarios**: Los comentarios dentro del código deben escribirse en **Español** (de forma temporal, según lo solicitado).

## 2. Arquitectura (Vertical Slice Architecture)
- Cada microservicio se organiza en tres carpetas raíz:
    - `Domain/`: Agregados, entidades, objetos de valor y lógica pura de negocio.
    - `Infrastructure/`: Persistencia, clientes externos y detalles tecnológicos.
    - `Features/`: Casos de uso organizados por funcionalidad.
- Cada **Feature** debe contener su propio par de Command/Query, Handlers y mapeos si es necesario.

## 3. Patrones Transversales
- **Result Pattern**: Se utiliza `Result<T>` para el flujo de control en lugar de excepciones.
- **CQRS**: Separación estricta de lectura y escritura.
