# CONTEXT.md

# Proyecto

Al Natural Hecho En Casa

Sistema interno de control de costos y producción artesanal.

---

# Objetivo del Proyecto

Desarrollar una aplicación web interna que permita gestionar costos reales de producción para productos artesanales elaborados por el cliente.

La aplicación debe permitir:

- Registrar ingredientes (materia prima)
- Registrar envases
- Registrar etiquetas
- Gestionar costos indirectos
- Simular producción real mediante una Cocina Virtual
- Calcular automáticamente costos de fabricación
- Generar productos finales automáticamente
- Ajustar márgenes de ganancia
- Obtener precio sugerido de venta
- Actualizar automáticamente costos cuando cambien insumos

El objetivo principal es evitar cálculos manuales y mantener costos actualizados automáticamente.

---

# Usuario Objetivo

Administrador interno del negocio.

Características:

- Una única persona utilizará el sistema
- Usuario con conocimientos técnicos básicos
- No se requiere sistema multiusuario
- No se requiere inventario
- No se requiere recuperación operativa avanzada
- No se requiere gestión comercial

---

# Reglas Fundamentales Del Negocio

IMPORTANTE:

El sistema trabaja con COSTEO DINÁMICO.

SIEMPRE:

Si cambia el precio de:

- ingrediente
- envase
- etiqueta

Todos los productos relacionados deben actualizar su costo automáticamente.

NO almacenar costos finales congelados.

NO almacenar precios históricos dentro del producto.

Los costos deben calcularse dinámicamente.

---

# Flujo Principal Del Negocio

1. Registrar ingredientes

Cada ingrediente debe almacenar:

- nombre
- costo unidad
- porcentaje merma
- categoría

---

2. Registrar empaques

Cada empaque debe almacenar:

- tamaño ml
- costo

Existe además:

Etiqueta:

- costo único
- afecta todos los productos

---

3. Cocina Virtual

El usuario registra:

- nombre producción
- ingredientes utilizados
- cantidad utilizada
- costos indirectos
- cantidad de envases llenados

El sistema debe calcular automáticamente:

- distribución proporcional ingredientes
- distribución proporcional costos indirectos
- costo unitario producto
- costo empaque
- costo etiqueta
- costo total producto

El sistema debe generar automáticamente productos independientes.

Ejemplo:

Aceite Facial

Producción realizada:

35 ml -> 10 unidades
250 ml -> 5 unidades
500 ml -> 3 unidades

Resultado esperado:

Producto independiente:

- Aceite Facial x35ml
- Aceite Facial x250ml
- Aceite Facial x500ml

Cada uno debe conservar relación dinámica con ingredientes.

---

4. Productos

Cada producto debe permitir:

- visualizar composición costo
- visualizar costo total
- ajustar porcentaje ganancia
- calcular precio sugerido
- editar
- eliminar

---

# Stack Tecnológico Actual

Frontend:

- HTML
- CSS
- JavaScript Vanilla

Backend existente:

- Node.js
- Express
- Prisma ORM
- MySQL

Infraestructura:

- Hosting externo (Hostinger)
- Acceso mediante URL
- Persistencia permanente

---

# Restricciones

NO implementar:

- login
- autenticación usuarios
- recuperación contraseña
- inventario
- múltiples usuarios
- módulos adicionales
- funcionalidades futuras

NO romper Frontend existente.

NO cambiar diseño visual existente.

NO modificar flujo Cocina Virtual.

NO almacenar costos congelados.

---

# Estado Actual Proyecto

Frontend visual prácticamente terminado.

Backend existente requiere refactorización para alinearse con reglas reales del negocio.

Objetivo actual:

Refactorizar backend.

Conectar frontend.

Desplegar producto final.

No habrá continuidad posterior al proyecto.

La solución debe quedar funcional y estable para uso real.

---

# Prioridad Máxima

Correctitud de costos.

Antes que rendimiento.

Antes que arquitectura compleja.

Antes que optimizaciones.

Los cálculos deben ser correctos.