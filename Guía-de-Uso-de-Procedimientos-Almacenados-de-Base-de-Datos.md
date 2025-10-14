# BackendDoctorWare

Backend para el sistema de gestión de consultorios médicos DoctorWare.
Desarrollado en C# con ASP.NET Core y PostgreSQL.

## Guía de Uso de Procedimientos Almacenados de Base de Datos

Este proyecto utiliza una serie de procedimientos almacenados (SPs) en PostgreSQL para estandarizar y simplificar la creación y modificación del esquema de la base de datos. A continuación se detalla cómo utilizar cada uno de ellos.

**Nota Importante:** La versión actual de los procedimientos convierte todos los nombres de tablas, columnas y otros identificadores a mayúsculas (UPPERCASE) antes de ejecutar los comandos. Ten esto en cuenta al nombrar tus objetos de base de datos.

## Procedimientos para Crear Estructuras (CREATE)

### 1. `crear_tabla`

Crea una nueva tabla en un esquema específico. Automáticamente añade una columna de clave primaria (PK) de tipo `SERIAL` llamada `id_<nombre_tabla>`.

**Ejemplo:**
```sql
CALL crear_tabla('public', 'ROLES');
```

### 2. `crear_columna`

Añade una nueva columna a una tabla existente.

**Ejemplo:**
```sql
CALL crear_columna('public', 'ROLES', 'nombre', 'VARCHAR(50) NOT NULL UNIQUE');
```

### 3. `crear_fk`

Crea una columna de clave foránea (FK) y su respectiva constraint. El nombre de la columna se infiere del nombre de la tabla padre (`ID_<NOMBRETABLAPADRE>`).

**Ejemplo:**
```sql
CALL crear_fk('public', 'USUARIOS_ROLES', 'USUARIOS');
```

### 4. `crear_indice`

Crea un índice en una o más columnas. El nombre del índice se genera automáticamente.

**Ejemplo:**
```sql
CALL crear_indice('public', 'USUARIOS_ROLES', 'id_usuarios,id_roles', 'btree', TRUE);
```

### 5. `agregar_versionado`

Añade columnas de auditoría (`FECHACREACION`, `VERSION`) y un trigger de actualización automática a una tabla.

**Ejemplo:**
```sql
CALL agregar_versionado('public', 'ROLES');
```

## Procedimientos para Modificar Estructuras (ALTER)

### 6. `renombrar_tabla`

Cambia el nombre de una tabla existente.

**Ejemplo:**
```sql
CALL renombrar_tabla('public', 'roles', 'roles_del_sistema');
```

### 7. `renombrar_columna`

Cambia el nombre de una columna.

**Ejemplo:**
```sql
CALL renombrar_columna('public', 'roles_del_sistema', 'nombre', 'nombre_rol');
```

### 8. `modificar_tipo_columna`

Modifica el tipo de dato de una columna. **¡Cuidado!** Puede fallar si los datos existentes no son compatibles con el nuevo tipo.

**Ejemplo:**
```sql
CALL modificar_tipo_columna('public', 'personas', 'nro_documento', 'VARCHAR(25)');
```

### 9. `agregar_constraint_check`

Añade una restricción `CHECK` a una tabla.

**Ejemplo:**
```sql
CALL agregar_constraint_check('public', 'usuarios', 'chk_intentos_fallidos', 'intentos_fallidos >= 0');
```

### 10. `agregar_valor_default`

Establece un valor por defecto para una columna.

**Ejemplo:**
```sql
CALL agregar_valor_default('public', 'personas', 'pais', '''Argentina''');
```

### 11. `quitar_valor_default`

Elimina el valor por defecto de una columna.

**Ejemplo:**
```sql
CALL quitar_valor_default('public', 'personas', 'pais');
```

### 12. `hacer_columna_nullable`

Permite que una columna acepte valores `NULL`.

**Ejemplo:**
```sql
CALL hacer_columna_nullable('public', 'personas', 'apellido');
```

### 13. `hacer_columna_not_null`

Hace que una columna sea `NOT NULL`. **¡Cuidado!** Fallará si la columna ya contiene valores `NULL`.

**Ejemplo:**
```sql
CALL hacer_columna_not_null('public', 'personas', 'apellido');
```

## Procedimientos para Eliminar Estructuras (DROP)

### 14. `eliminar_tabla`

Elimina una tabla completa. **¡Cuidado!** Usa `CASCADE`, por lo que también elimina objetos dependientes.

**Ejemplo:**
```sql
CALL eliminar_tabla('public', 'usuarios_roles');
```

### 15. `eliminar_columna`

Elimina una columna de una tabla.

**Ejemplo:**
```sql
CALL eliminar_columna('public', 'personas', 'telefono_principal');
```

### 16. `eliminar_indice`

Elimina un índice por su nombre.

**Ejemplo:**
```sql
CALL eliminar_indice('public', 'idx_usuarios_email');
```

### 17. `eliminar_fk`

Elimina una constraint de clave foránea por su nombre.

**Ejemplo:**
```sql
CALL eliminar_fk('public', 'usuarios_roles', 'fk_usuarios_roles_id_roles');
```
