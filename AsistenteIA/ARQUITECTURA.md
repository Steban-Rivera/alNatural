# ARQUITECTURA.md

# Arquitectura Sistema

Proyecto:

Al Natural Hecho En Casa

Sistema interno de control de costos para producción artesanal.

---
## Diagrama de Arquitectura

```text
                        ┌──────────────────────┐
                        │      Cliente Web     │
                        │   Navegador Cliente  │
                        └──────────┬───────────┘
                                   │
                                   │ HTTP / HTTPS
                                   ▼
                  ┌────────────────────────────────┐
                  │ Frontend HTML + CSS + JS       │
                  │ index.html                     │
                  │ main.js                        │
                  │ styles.css                    │
                  └──────────┬────────────────────┘
                             │
                             │ fetch(API)
                             ▼
               ┌─────────────────────────────┐
               │ API REST Node + Express      │
               │                              │
               │ /ingredientes                │
               │ /envases                     │
               │ /etiquetas                   │
               │ /olla                        │
               │ /productos                   │
               │ /dashboard                   │
               └──────────┬──────────────────┘
                          │
                          │ Prisma ORM
                          ▼
                ┌──────────────────────┐
                │      MySQL DB        │
                │                      │
                │ Ingredientes         │
                │ Categorias           │
                │ Envases              │
                │ Etiquetas            │
                │ OllaVirtual          │
                │ OllaIngredientes     │
                │ OllaResultado        │
                │ Productos            │
                │ Relaciones Producto  │
                └──────────┬───────────┘
                           │
                           │ Persistencia
                           ▼
                ┌──────────────────────┐
                │ Host Producción      │
                │ Hostinger            │
                │ Acceso URL Cliente   │
                └──────────────────────┘
```
---
# Arquitectura General

Frontend

HTML
↓

JavaScript Vanilla
↓

API REST Node.js + Express
↓

Prisma ORM
↓

MySQL
↓

Hosting Producción

---

# Flujo General

Usuario interactúa con Frontend

↓

Frontend realiza petición HTTP

↓

Backend Express recibe solicitud

↓

Backend valida datos

↓

Prisma ejecuta operación

↓

MySQL persiste información

↓

Backend responde JSON

↓

Frontend actualiza interfaz

---
## Flujo Cocina Virtual

```text
Registrar Ingredientes
            │
            ▼
Agregar Costos Indirectos
            │
            ▼
Registrar Cantidad Envases
            │
            ▼
Generar Producción
            │
            ▼
Distribuir Ingredientes
Proporcionalmente
            │
            ▼
Distribuir Costos
Indirectos
            │
            ▼
Asignar Envase + Etiqueta
            │
            ▼
Calcular Costo Final
            │
            ▼
Generar Productos
Automáticamente
            │
            ▼
Permitir Ajuste Ganancia
            │
            ▼
Precio Sugerido
```
---
# Estructura Carpetas Esperada

PROYECTO/

AsistenteIA/

- CONTEXT.md
- REGLAS.md
- ARQUITECTURA.md

Backend/

backend/

src/

config/

middlewares/

routes/

services/

utils/

prisma/

Front actual raíz proyecto:

- index.html
- main.js
- styles.css
- logo.png

---

# Entidades Principales

## CategoriaIngrediente

Representa categorías de materia prima.

Campos:

id

nombre

activo

created_at

updated_at

---

## Ingrediente

Materia prima utilizada producción.

Campos:

id

categoria_id

nombre

costo_unidad

porcentaje_merma

activo

created_at

updated_at

Reglas:

Costo real ingrediente:

costo_unidad + merma

No guardar costos históricos.

---

## Etiqueta

Costo etiqueta global.

Campos:

id

nombre

costo

activo

created_at

updated_at

Regla:

Etiqueta afecta todos productos.

---

## Envase

Representa recipiente físico.

Campos:

id

tamano_ml

nombre

costo

activo

created_at

updated_at

Ejemplo:

Envase 35ml

Envase 250ml

Envase 500ml

---

## OllaVirtual

Representa producción realizada.

Campos:

id

nombre_produccion

costos_indirectos

created_at

---

## OllaIngrediente

Ingredientes usados producción.

Campos:

id

olla_id

ingrediente_id

cantidad_utilizada

unidad

created_at

---

## OllaResultado

Cantidad productos generados.

Campos:

id

olla_id

envase_id

cantidad_generada

created_at

Ejemplo:

Olla:

Aceite Facial

Resultados:

35ml → 10 unidades

250ml → 5 unidades

500ml → 2 unidades

---

## Producto

Representa producto final.

Campos:

id

nombre

tamano_ml

ganancia

activo

created_at

updated_at

IMPORTANTE:

NO guardar:

- costo_total
- precio_sugerido

Siempre calcular dinámicamente.

---

## ProductoIngrediente

Relación producto ingredientes.

Campos:

producto_id

ingrediente_id

cantidad_utilizada

---

## ProductoEnvase

Relación producto envase.

Campos:

producto_id

envase_id

---

## ProductoEtiqueta

Relación producto etiqueta.

Campos:

producto_id

etiqueta_id

---

## ProductoCostoIndirecto

Costos adicionales prorrateados.

Campos:

producto_id

nombre

valor

---

# Cálculo Costos

Costo Producto:

SUMA(

ingredientes

+

merma

+

envase

+

etiqueta

+

costos indirectos

)

Todo cálculo debe ejecutarse backend.

Frontend nunca calcula costos finales.

Frontend únicamente visualiza.

---

# API REST

Base URL:

/api

---

# Ingredientes

GET

/api/ingredientes

POST

/api/ingredientes

PUT

/api/ingredientes/:id

DELETE

/api/ingredientes/:id

---

# Envases

GET

/api/envases

POST

/api/envases

PUT

/api/envases/:id

DELETE

/api/envases/:id

---

# Etiquetas

GET

/api/etiquetas

PUT

/api/etiquetas/:id

---

# Cocina Virtual

POST

/api/olla/generar

Responsabilidad:

Crear producción.

Generar productos automáticamente.

Distribuir costos.

Persistir relaciones.

---

# Productos

GET

/api/productos/:id/resumen

GET

/api/productos

GET

/api/productos/:id

PUT

/api/productos/:id/ganancia

DELETE

/api/productos/:id

---

# Resumen Dashboard

GET

/api/dashboard

Debe devolver:

cantidad_materia_prima

cantidad_productos

costo_promedio

ganancia_promedio

---

# Reglas Arquitectura

Backend calcula.

Frontend visualiza.

Backend valida.

Frontend consume.

No lógica negocio compleja frontend.

No duplicar cálculos.

Persistencia siempre MySQL.

Prisma única capa acceso datos.

---

# Infraestructura

Producción:

Hosting externo.

Acceso navegador web.

Persistencia permanente.

No dependencia local.

Debe sobrevivir:

reinicios

actualizaciones

cambio equipo cliente

---

# Restricciones Arquitectura

No JWT

No Login

No Inventario

No Multiusuario

No Microservicios

No Redis

No Cache compleja

No Tecnologías adicionales

Mantener simple.

Mantener estable.

Mantener mantenible.

---

# Objetivo Final

Producto listo para cliente final.

Sistema estable.

Persistente.

Desplegable.

Sin dependencias locales.

Sin intervención futura desarrollo.

Entrega final producción.