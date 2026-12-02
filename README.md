# FacturaDos: facturación electrónica para Ecuador

Sistema web de facturación electrónica según las reglas del SRI de Ecuador: clientes, productos, facturas, notas de crédito, anulaciones, certificados, auditoría y archivo documental, con un monitor del estado de cada comprobante.

> **El código es privado.** Este repositorio muestra qué hace el sistema, cómo está construido y algunas pantallas. Puedo enseñar el código en un proceso de selección.
>
> **Estado:** MVP para demostración y validación interna. La autorización del SRI y la firma electrónica son simuladas; no se usa para emitir comprobantes reales.

## Arquitectura

```mermaid
flowchart LR
    ui["🖥️ Aplicación web<br/>Angular"] -- "OIDC bearer" --> rec

    subgraph api["API REST · Java 21 · Quarkus 3"]
        direction LR
        rec["Recursos REST<br/>facturas, notas de crédito,<br/>anulaciones, certificados"] --> reglas["Reglas tributarias<br/>impuestos y catálogos por fecha"]
        reglas --> emision["Emisión<br/>Idempotency-Key y secuencia<br/>con bloqueo pesimista"]
        worker["Worker del outbox<br/>cada 2 s, reclamo exclusivo"]
    end

    emision -- "factura + evento<br/>en una transacción" --> db[("PostgreSQL 18<br/>Flyway")]
    db -- "eventos pendientes" --> worker
    worker --> sri["SRI<br/>adaptador simulado"]
    worker --> archivo["Archivo documental<br/>XML firmado y autorizado<br/>con hash SHA-256"]
```

### Emitir una factura

```mermaid
sequenceDiagram
    autonumber
    participant U as Web
    participant A as API
    participant D as PostgreSQL
    participant W as Worker
    participant S as SRI (simulado)

    U->>A: POST /api/v1/invoices/{id}/issue + Idempotency-Key
    A->>D: ¿Clave ya usada? Misma petición → misma respuesta, otra → 409
    A->>D: Bloquea la factura y la secuencia del punto de emisión
    A->>D: Número sin huecos, clave de acceso y<br/>copia congelada del emisor y del cliente
    A->>D: Evento en el outbox y auditoría (misma transacción)
    A-->>U: Factura ISSUED · SRI QUEUED
    loop Cada 2 segundos
        W->>D: Reclama eventos pendientes con bloqueo
    end
    W->>W: Genera el XML y lo firma
    W->>S: Recepción y autorización
    S-->>W: RECIBIDA → AUTORIZADO
    W->>D: Guarda XML, respuesta y hashes SHA-256
```

### Estado de un comprobante ante el SRI

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NOT_SENT: borrador
    NOT_SENT --> QUEUED: emitir
    QUEUED --> SENDING: el worker lo reclama
    SENDING --> RECEIVED: SRI lo recibe
    RECEIVED --> AUTHORIZED: SRI lo autoriza
    SENDING --> RETRYABLE_ERROR: fallo transitorio
    RETRYABLE_ERROR --> SENDING: reintento con espera exponencial, máx. 15 min
    RETRYABLE_ERROR --> PERMANENT_ERROR: agota los intentos
    AUTHORIZED --> CANCELLED: anulación confirmada
    AUTHORIZED --> [*]
    PERMANENT_ERROR --> [*]: cola de fallidos
```

| Capa | Tecnología |
|---|---|
| Backend | Java 21, Quarkus 3, Hibernate ORM con Panache, Bean Validation, OpenAPI |
| Datos | PostgreSQL 18, Flyway |
| Frontend | Angular, TypeScript |
| Seguridad | OIDC (bearer), control de acceso por roles y aislamiento por emisor |
| Operación | Docker Compose, Micrometer y Prometheus, Mailpit para correo de pruebas |

## Reglas de negocio que implementa

- **El cálculo lo hace el servidor:** precio, descripción, impuestos y catálogos se resuelven en el backend según el producto y la fecha. Todo importe usa `BigDecimal`/`numeric` y redondeo fiscal a dos decimales.
- **Emisión idempotente:** emitir una factura o una nota de crédito exige el encabezado `Idempotency-Key`; repetir la petición no duplica el comprobante.
- **Secuencias sin huecos:** la numeración se reserva con bloqueo pesimista y la fecha de emisión debe ser la fecha actual de Ecuador.
- **Comprobantes inmutables:** una factura emitida no se modifica; el XML y el RIDE se generan a partir de una copia congelada del cliente y del producto, no de los datos maestros editables.
- **Archivo a prueba de alteraciones:** cada XML, respuesta de autorización y RIDE se guarda con su hash SHA-256, sin sobrescritura y con retención mínima de siete años.
- **Envíos fiables:** un outbox con reclamo exclusivo entre instancias, bloqueo con tiempo de vida, reintentos con espera exponencial y cola de mensajes fallidos.
- **Notas de crédito y anulaciones controladas:** una nota no puede superar lo pendiente de la factura, y una anulación queda pendiente hasta que el SRI la confirma.
- **Certificados seguros:** solo se guardan la huella, la vigencia y una referencia al gestor de secretos; nunca el archivo `.p12` ni su contraseña.

## Pantallas

Capturas con datos de demostración.

| | |
|---|---|
| ![Resumen](capturas/01-resumen.png) **Resumen:** ventas autorizadas, estado de los comprobantes y actividad reciente | ![Comprobantes](capturas/02-comprobantes-y-estado-sri.png) **Comprobantes:** número, cliente, total con IVA, estado SRI, PDF y XML |
| ![Nueva factura](capturas/03-nueva-factura.png) **Nueva factura:** emisor, cliente, detalle, forma de pago y totales | ![Clientes](capturas/04-clientes.png) **Clientes:** directorio con identificación y contacto |
| ![Cumplimiento](capturas/05-cumplimiento.png) **Cumplimiento:** anulaciones, certificados y control tributario | ![Auditoría](capturas/06-auditoria.png) **Auditoría:** cada operación sensible con su actor y su hora |

## Mi papel

Diseño y desarrollo completos: modelo de datos, reglas tributarias, API, interfaz, pruebas y documentación técnica.

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
