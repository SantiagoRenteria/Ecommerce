# Visión General del Proyecto: E-Commerce Microservices System

## 1. Objetivo Principal

Desarrollar un sistema de comercio electrónico como práctica avanzada (sandbox) para dominar la construcción de arquitecturas distribuidas y escalables.

El proyecto busca implementar y comprender de forma práctica una variedad de **Patrones de Diseño en .NET 10**, priorizando:

- **Vertical Slice Architecture (VSA)**
- **Domain-Driven Design (DDD)**

Adicionalmente, el proyecto se prepara para despliegues modernos en la nube, particularmente en entornos basados en **Kubernetes**, como **Google Kubernetes Engine (GKE)**.

---

# 2. Arquitectura de Alto Nivel (Sistema Completo)

El sistema opera bajo una arquitectura basada en **microservicios independientes**, los cuales se comunican principalmente mediante **eventos de integración**.

## Seguridad Perimetral y Enrutamiento

Un **API Gateway** actúa como la única puerta de entrada pública al sistema.

Responsabilidades principales:

- Enrutamiento de solicitudes HTTP hacia los microservicios internos.
- Control centralizado de acceso.
- Exposición de endpoints públicos.

Implementación:

- API Gateway construido utilizando **YARP (Yet Another Reverse Proxy)**.

## Comunicación Asíncrona (Event-Driven)

Los microservicios **no se comunican directamente entre sí mediante HTTP para los procesos de negocio**.

En su lugar, utilizan un **Message Broker** que permite la comunicación mediante **eventos de integración**.

Tecnología utilizada:

- RabbitMQ

Patrón aplicado:

- **Observer / Publish-Subscribe**

Este enfoque permite que los microservicios reaccionen a eventos del sistema sin generar acoplamiento directo entre ellos.

---

# 3. Arquitectura Interna (Por Microservicio)

Cada microservicio es **completamente autónomo** y define sus propias reglas de negocio, persistencia y estructura interna.

## Vertical Slice Architecture (VSA)

El código se organiza por **funcionalidades o casos de uso (Features)** en lugar de organizarse por capas técnicas tradicionales como:

- Controladores
- Servicios
- Repositorios

Cada **Feature** contiene todo lo necesario para ejecutar un caso de uso específico.

Dentro de cada feature se aplica el patrón **CQRS (Command Query Responsibility Segregation)**, separando:

- **Commands** para operaciones de escritura.
- **Queries** para operaciones de lectura.

Este enfoque mejora:

- La cohesión del código
- La mantenibilidad
- La escalabilidad del sistema

## Domain-Driven Design (DDD)

Cada microservicio contiene un **modelo de dominio rico** que encapsula la lógica del negocio.

Elementos fundamentales del dominio:

- **Aggregates**
- **Entities**
- **Value Objects**
- **Domain Events**

Principios aplicados:

- Las entidades no exponen **setters públicos**.
- Las reglas de negocio viven dentro del dominio.
- El dominio permanece aislado de frameworks y tecnologías externas.

## Persistencia Aislada

Cada microservicio gestiona su propia persistencia utilizando el patrón **Repository**.

Objetivo del patrón:

- Abstraer el acceso a datos.
- Evitar que el dominio dependa de detalles de infraestructura o de la base de datos.

---

# 4. Stack Tecnológico y Persistencia Políglota

Para enriquecer el aprendizaje y reflejar escenarios reales, cada microservicio utiliza una base de datos distinta dependiendo de sus necesidades.

Este enfoque se conoce como **Persistencia Políglota (Polyglot Persistence)**.

Distribución de bases de datos:

- **Orders.Api (Pedidos)**  
  Utiliza **PostgreSQL**, una base de datos relacional orientada a operaciones transaccionales.

- **Inventory.Api (Inventario)**  
  Utiliza **SQL Server**, adecuada para escenarios con alta concurrencia transaccional.

- **Catalog / Items.Api (Catálogo)**  
  Utiliza **MongoDB**, una base de datos NoSQL ideal para modelos flexibles y consultas de lectura rápidas.

Framework utilizado:

- **.NET 10**
- **Minimal APIs**

---

# 5. Prácticas Transversales y Estandarización

## Shared Kernel

Existe un proyecto compartido que contiene únicamente:

- Contratos de eventos utilizados en RabbitMQ.
- Interfaces base.
- Abstracciones mínimas necesarias para la comunicación entre servicios.

El objetivo del **Shared Kernel** es evitar duplicación sin introducir acoplamiento excesivo entre microservicios.

## Patrón Result

El sistema elimina el uso de excepciones para controlar el flujo de ejecución.

Todas las APIs devuelven un objeto genérico:

Result<T>

Este patrón permite estandarizar las respuestas HTTP del sistema.

Tipos de respuesta soportados:

- Éxito
- Error de validación
- Recurso no encontrado
- Conflictos de negocio
- Errores controlados

## Observabilidad

El sistema incorpora observabilidad desde su diseño mediante **OpenTelemetry**.

Las métricas y trazas generadas por los microservicios son recolectadas y visualizadas mediante las siguientes herramientas:

- **Prometheus** para recolección de métricas.
- **Grafana** para visualización y monitoreo.

Esto permite rastrear completamente el recorrido de una petición, desde el **API Gateway** hasta la base de datos correspondiente de cualquier microservicio.

---

# 6. Infraestructura y DevOps

## Entorno Local

Todo el sistema se ejecuta localmente utilizando **contenedores Docker**.

Las dependencias del sistema (bases de datos, brokers de mensajería y herramientas de monitoreo) se levantan mediante:

- Docker
- docker-compose

Esto permite iniciar todo el entorno de desarrollo con un único comando.

## CI/CD y Estrategia de Pruebas

El proyecto está preparado para integración continua mediante **GitHub Actions**.

La estrategia de pruebas se organiza fuera de la carpeta `src` y se divide en tres tipos principales:

- **Pruebas Unitarias**  
  Validan la lógica del dominio.

- **Pruebas de Integración**  
  Validan la interacción entre infraestructura y servicios.

- **Pruebas de Arquitectura**  
  Verifican que se cumplan las reglas arquitectónicas del proyecto.

El pipeline de CI/CD permitirá:

- Compilar el proyecto
- Ejecutar pruebas automatizadas
- Construir imágenes Docker
- Preparar despliegues hacia entornos Kubernetes como **Google Kubernetes Engine (GKE)**.

---

# 7. Mapeo de Patrones de Diseño (Ámbito Práctico)

Dado que el proyecto tiene un enfoque académico avanzado, se implementarán estratégicamente **16 patrones de diseño**, distribuidos en diferentes microservicios según su contexto de negocio.

---

## Patrones Estructurales y de Arquitectura Base

### CQRS (Command Query Responsibility Segregation)

Es el núcleo de la **Vertical Slice Architecture (VSA)** en todos los microservicios.

Separa estrictamente:

- Intenciones de escritura (**Commands**)
- Operaciones de lectura (**Queries**)

### Command

Cada operación de modificación del sistema se modela como un **Command**, representando una intención explícita del usuario o del sistema.

### Repository

Utilizado para abstraer el acceso a datos en la capa de infraestructura, evitando que el dominio dependa directamente de la tecnología de persistencia.

Se aplica principalmente en:

- Orders.Api
- Inventory.Api

### Options

Patrón utilizado de forma nativa en .NET mediante **IOptions<T>**.

Permite inyectar configuraciones fuertemente tipadas como:

- Cadenas de conexión
- Configuraciones de RabbitMQ
- Configuración de JWT
- Parámetros de infraestructura

### Singleton

Aplicado en el contenedor de dependencias para servicios que requieren una única instancia compartida.

Ejemplos:

- Conexiones a RabbitMQ
- Cachés en memoria
- Clientes de infraestructura

---

## Patrones de Creación (Domain-Driven Design)

### Factory / Builder

Implementados en el núcleo del dominio para encapsular la lógica de creación de agregados complejos.

Estos patrones garantizan que las entidades siempre se creen en un **estado válido**, cumpliendo todas las invariantes del dominio.

Se aplicarán principalmente en:

- Orders.Api
- Catalog / Items.Api

---

## Patrones de Comportamiento e Integración

### Observer

Es el corazón de la comunicación asíncrona del sistema.

Se aplica en dos niveles:

- **Eventos de Dominio (in-memory)**
- **Eventos de Integración (RabbitMQ)**

Permite que los microservicios reaccionen a cambios sin depender directamente unos de otros.

### State

Aplicado en **Orders.Api** para modelar el ciclo de vida de un pedido.

Permite representar estados como:

- Pendiente
- Pagado
- Enviado
- Entregado

Este patrón evita la proliferación de condicionales complejos dentro del dominio.

### Chain of Responsibility

Aplicado en **Basket.Api** o **Orders.Api** para procesar pipelines secuenciales de reglas de negocio.

Ejemplo típico:

Motor de cálculo de precios con múltiples reglas de descuento.

### Decorator

Utilizado a nivel de aplicación mediante **Pipeline Behaviors**.

Permite envolver los handlers con funcionalidades transversales como:

- Logging estructurado
- Validación con FluentValidation
- Medición de tiempos con OpenTelemetry

Todo esto sin modificar la lógica principal del caso de uso.

---

## Patrones de Resiliencia y Sistemas Externos

### Circuit Breaker

Utilizado en microservicios que dependen de sistemas externos.

Ejemplos:

- Payments.Api
- Shipping.Api

Su objetivo es prevenir fallos en cascada cuando servicios externos se encuentran caídos o presentan latencias elevadas.

La implementación se realizará mediante librerías como **Polly**.

### Facade / Adapter

Aplicados en la capa de **Anti-Corruption Layer (ACL)** cuando los microservicios deben comunicarse con APIs de terceros.

- **Adapter** traduce modelos externos hacia el modelo interno del dominio.
- **Facade** simplifica la interacción con sistemas externos complejos o heredados.

Estos patrones son especialmente útiles en integraciones como:

- Pasarelas de pago
- Sistemas de facturación electrónica
- Proveedores logísticos

### Bridge

Utilizado para desacoplar la abstracción de un servicio de sus implementaciones concretas.

Un caso típico es el sistema de notificaciones, permitiendo cambiar entre distintos canales de comunicación como:

- Email
- SMS

sin afectar la lógica del cliente que utiliza el servicio.

### Memento

Podría implementarse en **Basket.Api** para almacenar snapshots del estado del carrito de compras.

Esto permitiría funcionalidades como **deshacer (undo)** cuando un usuario elimina productos o modifica su carrito.