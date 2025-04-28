## 📦 Acciones sobre Clases Principales y Clases Relacionadas

| Clase Principal | Acciones sobre la Clase | Acciones sobre Clases Relacionadas (listas) |
|:----------------|:------------------------|:-------------------------------------------|
| **Usuario** | Crear, Leer, Actualizar, Eliminar | Adicionar Forma de Contacto, Eliminar Forma de Contacto, Adicionar Libro, Eliminar Libro |
| **Perfil** | Crear, Leer, Actualizar, Eliminar | (Ninguna - relación simple 1:1) |
| **TipoContacto** | Crear, Leer, Actualizar, Eliminar | (Ninguna) |
| **FormaContacto** | Crear, Leer, Actualizar, Eliminar | (Ninguna - tabla de relación) |
| **Categoria** | Crear, Leer, Actualizar, Eliminar | (Ninguna) |
| **EstadoLibro** | Crear, Leer, Actualizar, Eliminar | (Ninguna) |
| **Libro** | Crear, Leer, Actualizar, Eliminar | (Ninguna - relaciones 1:1) |
| **EstadoPeticion** | Crear, Leer, Actualizar, Eliminar | (Ninguna) |
| **Peticion** | Crear, Leer, Actualizar, Eliminar | (Ninguna) |

---

### 📌 Notas:
- **Usuario** es la única clase que tiene acciones sobre relaciones de tipo lista (`formasContacto`, `libros`).
- Las demás clases realizan solamente operaciones **CRUD tradicionales** sobre sí mismas.
- Clases como **FormaContacto** y **Libro** tienen relaciones pero son individuales (1:1) por cada registro.

---
