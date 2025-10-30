# tpractico1
/* ==================== EXPLICACIÓN PARA JUNIOR ====================

ARQUITECTURA EN CAPAS:

1. CONTROLLER (Presentación): 
   - Recibe peticiones HTTP (GET, POST, etc.)
   - Valida entrada
   - Llama al Service
   - Devuelve respuesta HTTP

2. SERVICE (Lógica de Negocio):
   - Contiene las reglas del negocio
   - Coordina entre Controller y DAO
   - Transforma Entidades ↔ DTOs

3. DAO (Acceso a Datos):
   - Se comunica con la base de datos
   - CRUD básico
   - Consultas personalizadas

4. MODEL (Entidades):
   - Representa tablas de BD
   - Contiene toda la información

DIFERENCIAS CLAVE:

• ENTIDAD (Producto): Mapeo directo de la tabla en BD. Tiene TODOS los campos.
• DTO (ProductoDTO): Solo datos que se exponen en la API. Puede tener campos calculados.
• DAO: Interfaz que hereda de JpaRepository para operaciones de BD.

¿POR QUÉ USAR DTOs?

1. Seguridad: No exponer campos sensibles (ej: contraseñas)
2. Performance: Enviar solo datos necesarios
3. Desacoplamiento: La API no depende de la estructura de BD
4. Flexibilidad: Agregar campos calculados (ej: "disponible")

ENDPOINTS RESULTANTES:

GET    /api/productos              → Lista todos
GET    /api/productos/{id}         → Obtiene uno
POST   /api/productos              → Crea nuevo
PATCH  /api/productos/{id}/stock   → Actualiza stock
GET    /api/productos/disponibles  → Solo con stock

*=====================================================*/
