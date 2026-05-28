# REGLAS.md

# REGLAS OBLIGATORIAS

Todas las reglas definidas aquí son obligatorias.

Si existe conflicto entre una decisión técnica y una regla de negocio, SIEMPRE prevalece la regla de negocio.

---

# REGLAS DE NEGOCIO

REGLA 1

NUNCA almacenar costos finales congelados.

Incorrecto:

Producto:

- costo_total = 45000

Correcto:

El costo debe calcularse dinámicamente utilizando:

- ingredientes
- merma
- envases
- etiquetas
- costos indirectos

---

REGLA 2

Si cambia:

- ingrediente
- costo ingrediente
- merma ingrediente
- envase
- etiqueta

Todos los productos relacionados deben reflejar automáticamente el nuevo costo.

No se permiten costos históricos.

---

REGLA 3

No implementar inventario.

No existen:

- entradas inventario
- salidas inventario
- existencias
- stock

---

REGLA 4

No implementar login.

No implementar:

- JWT
- sesiones
- recuperación contraseña
- autenticación

Si existen componentes heredados relacionados con login deben eliminarse o quedar deshabilitados.

---

REGLA 5

No implementar múltiples usuarios.

Existe únicamente un administrador.

---

REGLA 6

No romper Cocina Virtual.

La Cocina Virtual es el núcleo principal del negocio.

Debe mantenerse el flujo:

Ingredientes
↓

Costos indirectos
↓

Cantidad envases llenados
↓

Generación automática productos
↓

Costo automático
↓

Precio sugerido

---

REGLA 7

Etiqueta afecta TODOS los productos.

Debe comportarse como costo global.

---

REGLA 8

Costos indirectos deben distribuirse proporcionalmente.

Nunca asignarse completos a un único producto.

---

# REGLAS FRONTEND

REGLA 9

No modificar diseño visual existente.

Mantener:

- HTML actual
- CSS actual
- estructura visual actual

Solo modificar lo estrictamente necesario para conectar API.

---

REGLA 10

No romper JavaScript existente.

Prioridad:

1. conservar comportamiento actual
2. conectar backend
3. optimizar después

---

REGLA 11

Eliminar dependencia de data.json.

Toda información debe provenir API.

Incorrecto:

fetch("data.json")

Correcto:

fetch(API_URL)

---

REGLA 12

No hardcodear información.

Incorrecto:

const costoEtiqueta=1000

Correcto:

Obtener desde base datos.

---

# REGLAS BACKEND

REGLA 13

Mantener stack actual.

Usar:

- Node.js
- Express
- Prisma
- MySQL

No migrar stack.

No implementar FastAPI.

No implementar tecnologías adicionales innecesarias.

---

REGLA 14

Toda operación base datos debe usar Prisma.

Evitar SQL repetido.

Centralizar acceso BD.

---

REGLA 15

Toda API debe validar datos entrada.

Validar:

- null
- undefined
- negativos
- texto vacío

---

REGLA 16

Toda API debe manejar errores.

Nunca permitir:

500 silenciosos

Siempre responder:

mensaje claro

ejemplo:

{
 "error":
 "Ingrediente no encontrado"
}

---

REGLA 17

Usar variables descriptivas.

Correcto:

ingredienteCosto

Incorrecto:

x

---

REGLA 18

No duplicar lógica.

Si existe cálculo reutilizable:

crear función reutilizable.

---

REGLA 19

Nunca eliminar datos críticos automáticamente.

Eliminar únicamente bajo acción explícita usuario.

---

REGLA 20

Toda modificación importante debe preservar integridad relacional.

No dejar:

- productos huérfanos
- referencias rotas

---

# REGLAS BASE DE DATOS

REGLA 21

Toda entidad debe tener identificador único.

---

REGLA 22

Toda relación debe usar claves foráneas.

---

REGLA 23

No guardar información derivada innecesaria.

Incorrecto:

guardar costo producto

Correcto:

calcular costo producto

---

REGLA 24

Diseñar pensando persistencia largo plazo.

La aplicación será desplegada en hosting.

La información debe sobrevivir:

- reinicios
- despliegues
- actualizaciones

---

# REGLAS IA

REGLA 25

Antes de programar:

leer:

- CONTEXT.md
- REGLAS.md
- ARQUITECTURA.md

---

REGLA 26

Nunca asumir comportamiento negocio.

Si existe duda:

preguntar.

---

REGLA 27

No generar código masivo sin explicar primero qué se va a modificar.

Explicar:

- qué cambiará
- por qué cambiará
- impacto cambio

Antes de escribir código.

---

REGLA 28

Prioridad máxima:

Correctitud cálculos.

Después:

estructura.

Después:

optimización.

---

REGLA 29

No eliminar funcionalidades existentes que funcionen correctamente.

Refactorizar únicamente lo necesario.

---

REGLA 30

Todo cambio debe mantener aplicación lista para despliegue final producción.

No generar soluciones temporales.

No generar mocks.

No generar datos falsos.

No generar soluciones demo.