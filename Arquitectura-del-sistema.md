# Arquitectura del sistema

El simulador está diseñado bajo el paradigma de programación orientada a objetos, lo que permite una adecuada modularidad, escalabilidad y reutilización del código.

## Componentes principales

### Activo

Clase base que define el comportamiento general de los activos financieros.

### Acción

Representa activos de renta variable. Permite:

* Gestionar precios históricos
* Calcular el valor actual
* Incorporar posibles dividendos

### Renta Fija

Representa instrumentos como bonos o certificados de depósito a término. Permite:

* Calcular el valor acumulado
* Simular la generación de intereses

### Portafolio

Es el componente central del sistema. Se encarga de:

* Administrar los activos
* Controlar el capital disponible
* Registrar transacciones
* Calcular el valor total del portafolio

### Transacción

Representa las operaciones de compra y venta. Incluye:

* Tipo de operación
* Fecha
* Precio
* Cantidad
* Comisión

### Simulador

Coordina el funcionamiento general del sistema:

* Actualiza precios
* Ejecuta simulaciones
* Gestiona el flujo temporal

### Gráfico

Se encarga de la visualización de la información generada por el sistema.
