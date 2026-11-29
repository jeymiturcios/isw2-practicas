# ADR-001: Selección de arquitectura para el sistema de la cooperativa de buses

- **Estado:** Aceptado
- **Fecha:** 29 de noviembre de 2026
- **Decisión:** Monolito modular con escalabilidad horizontal y caché.

## 1. Contexto

La cooperativa de buses ha experimentado un crecimiento significativo y necesita adaptar su sistema para atender aproximadamente 50,000 usuarios. Además, existen períodos de alta demanda, especialmente a las 5:00 AM, cuando numerosos clientes intentan consultar horarios, rutas y comprar boletos simultáneamente.

El gerente propone adoptar microservicios como solución al crecimiento. Sin embargo, antes de seleccionar una arquitectura, es necesario evaluar las necesidades reales del sistema y los costos asociados a cada alternativa.

### Atributos de calidad priorizados

1. **Rendimiento:** el sistema debe responder rápidamente durante los períodos de mayor demanda, especialmente en las consultas de rutas, horarios y disponibilidad de boletos.

2. **Disponibilidad:** la plataforma debe permanecer operativa durante los horarios de mayor actividad, evitando interrupciones que impidan realizar compras.

3. **Escalabilidad:** debe ser posible aumentar la capacidad del sistema cuando se incremente el número de usuarios o las solicitudes simultáneas.

4. **Consistencia de datos:** las ventas y la disponibilidad de asientos deben mantenerse sincronizadas para evitar vender dos veces el mismo asiento.

5. **Mantenibilidad:** el código debe estar organizado en módulos independientes que faciliten su modificación, pruebas y evolución.

6. **Costo operativo:** se busca evitar infraestructura y complejidad innecesarias, considerando que no se ha demostrado la necesidad de mantener múltiples servicios independientes.

## 2. Opciones evaluadas

### Opción A: Monolito modular

Consiste en desarrollar una aplicación centralizada, organizada internamente en módulos independientes, como usuarios, rutas, horarios, reservas y ventas.

**Ventajas:**
- Menor complejidad de infraestructura y despliegue.
- Comunicación directa entre módulos.
- Mayor facilidad para mantener transacciones consistentes en las ventas.
- Permite escalar horizontalmente mediante múltiples instancias de la aplicación.
- Facilita el desarrollo y mantenimiento si se respetan los límites entre módulos.

**Desventajas:**
- Los módulos comparten el mismo proceso de ejecución.
- Una falla crítica de la aplicación puede afectar varios módulos.
- No permite escalar un módulo de manera completamente independiente.
- Los despliegues afectan al sistema como una unidad.

### Opción B: Microservicios

Consiste en dividir el sistema en servicios independientes, por ejemplo, usuarios, rutas, reservas, pagos y ventas.

**Ventajas:**
- Cada servicio puede escalar independientemente.
- Permite desplegar funcionalidades por separado.
- Facilita que diferentes equipos trabajen sobre servicios específicos.
- Un problema en un servicio puede aislarse de otros si existe una adecuada tolerancia a fallos.

**Desventajas:**
- Requiere infraestructura adicional para comunicación y descubrimiento de servicios.
- Incrementa la complejidad de monitoreo y mantenimiento.
- Introduce problemas de consistencia distribuida.
- Requiere mecanismos adicionales para manejar transacciones entre servicios.
- Aumenta los costos de infraestructura y operación.

Para esta cooperativa, no se ha identificado una necesidad de escalado independiente por módulo ni la existencia de equipos autónomos que justifique asumir esta complejidad.

### Opción C: Serverless

Consiste en ejecutar funcionalidades mediante servicios administrados por un proveedor de nube, activados por eventos o solicitudes.

**Ventajas:**
- Escalado automático según la demanda.
- No requiere administrar directamente servidores.
- Puede reducir costos cuando las cargas de trabajo son variables.
- Facilita ejecutar procesos específicos bajo demanda.

**Desventajas:**
- Dependencia de un proveedor de nube.
- Posibles costos variables difíciles de predecir durante picos de tráfico.
- Riesgo de latencia de arranque en frío.
- Restricciones de ejecución y configuración según el proveedor.
- Puede complicar las transacciones que requieren consistencia entre varias operaciones.

Para las ventas de boletos, es importante controlar las transacciones y la disponibilidad de asientos. Por ello, una migración completa a serverless no representa la mejor alternativa inicial.

## 3. Decisión

Se selecciona una arquitectura de **monolito modular con escalabilidad horizontal y mecanismos de caché**.

La decisión se fundamenta en que el principal desafío de la cooperativa es atender una cantidad elevada de solicitudes simultáneas, no distribuir el desarrollo entre múltiples equipos independientes.

La arquitectura estará organizada en módulos:

- Usuarios y autenticación.
- Gestión de rutas.
- Horarios y disponibilidad.
- Reservas.
- Ventas y pagos.

Para responder al crecimiento se implementarán las siguientes estrategias:

1. **Caché:** almacenar temporalmente información de lectura frecuente, como rutas, horarios y consultas de disponibilidad, utilizando una política de expiración y mecanismos de invalidación cuando cambie la información.

2. **Balanceador de carga:** distribuir las solicitudes entrantes entre diferentes instancias de la aplicación para evitar concentrar todo el tráfico en un único servidor.

3. **Réplicas de aplicación:** ejecutar varias instancias de la aplicación para incrementar la capacidad de procesamiento durante los períodos de mayor demanda.

4. **Consistencia en las ventas:** mantener las operaciones de reserva y compra dentro de transacciones de base de datos, verificando la disponibilidad del asiento y evitando reservas duplicadas.

El caché no será la fuente definitiva de disponibilidad de los asientos. Las operaciones de compra deberán validar nuevamente la disponibilidad directamente en la base de datos.

### Diagrama de arquitectura

```mermaid
flowchart TD
    U[Usuarios de la cooperativa] --> LB[Balanceador de carga]

    LB --> A1[Instancia aplicación 1]
    LB --> A2[Instancia aplicación 2]
    LB --> A3[Instancia aplicación 3]

    A1 --> C[Cache compartida]
    A2 --> C
    A3 --> C

    A1 --> DB[(Base de datos)]
    A2 --> DB
    A3 --> DB

    C -.->|Datos de lectura frecuente| A1
```

## 4. Consecuencias

### Consecuencias positivas

- Se reduce la complejidad inicial de desarrollo y operación.
- Se facilita el mantenimiento mediante la separación modular.
- Se puede aumentar la capacidad agregando instancias.
- Las consultas repetidas pueden responderse desde caché.
- Las operaciones de compra conservan un control centralizado de consistencia.
- Se evita introducir infraestructura distribuida sin una necesidad comprobada.

### Consecuencias negativas y trade-offs

- No será posible escalar cada módulo independientemente.
- Las instancias comparten los recursos y el ciclo de despliegue de la aplicación.
- Una falla general del monolito puede afectar varias funcionalidades.
- Será necesario administrar correctamente la caché para evitar información desactualizada.
- El balanceador y las réplicas incrementan los recursos de infraestructura.
- La base de datos podría convertirse en un cuello de botella si no se optimizan las consultas y transacciones.

### Riesgos y evolución futura

Se deberán monitorear los tiempos de respuesta, el uso de CPU y memoria, las conexiones a la base de datos y los errores durante los períodos de mayor demanda.

Si en el futuro determinados módulos presentan necesidades de escalado muy diferentes o existen equipos independientes que requieren desplegar funcionalidades por separado, se podrá evaluar una extracción progresiva de módulos hacia microservicios.

La decisión podrá revisarse con métricas reales de rendimiento y disponibilidad, evitando una migración basada únicamente en tendencias tecnológicas.

---

**Conclusión:** Se elige el monolito modular porque proporciona un equilibrio adecuado entre rendimiento, mantenibilidad, consistencia y costo operativo. La escalabilidad se abordará mediante caché, balanceo de carga y réplicas, sin asumir desde el inicio la complejidad de una arquitectura de microservicios.