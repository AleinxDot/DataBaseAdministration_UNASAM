# ESTRUCTURA DDL - BASE DE DATOS PERURETAIL

## Información General de la Base de Datos
- **Nombre**: peruretail
- **Motor**: InnoDB
- **Collation**: utf8mb3_general_ci
- **Version de MySQL**: 8.0.41
- **Total de Tablas**: 20 tablas

---

## CÓDIGO DDL - CREACIÓN DE TABLAS

```sql
-- Crear la base de datos
CREATE DATABASE IF NOT EXISTS peruretail
CHARACTER SET utf8mb3
COLLATE utf8mb3_general_ci;

USE peruretail;
```

---

## TABLAS Y ESTRUCTURA DETALLADA

### 1. **tipo_identificacion**
**Propósito**: Almacenar los tipos de identificación válidos para personas (DNI, RUC, Pasaporte, etc.)

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS tipo_identificacion (
  idTipo_Identificacion INT AUTO_INCREMENT NOT NULL,
  tipo VARCHAR(45) NOT NULL,
  PRIMARY KEY (idTipo_Identificacion)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| idTipo_Identificacion | INT | PK, AUTO_INCREMENT | Identificador único del tipo de identificación |
| tipo | VARCHAR(45) | NOT NULL | Nombre del tipo (DNI, RUC, Pasaporte, etc.) |

**Índices**:
- PRIMARY KEY: idTipo_Identificacion

---

### 2. **persona**
**Propósito**: Almacenar información personal de empleados, clientes y proveedores

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS persona (
  id_persona INT AUTO_INCREMENT NOT NULL,
  fk_identificacion INT NOT NULL,
  dni_otro VARCHAR(11) NOT NULL UNIQUE,
  apellido_paterno VARCHAR(45) NOT NULL,
  apellido_materno VARCHAR(45) NOT NULL,
  nombres VARCHAR(45) NOT NULL,
  numero VARCHAR(9) NOT NULL,
  PRIMARY KEY (id_persona),
  KEY fk_Persona_Tipo_Identificacion1_idx (fk_identificacion),
  CONSTRAINT fk_Persona_Tipo_Identificacion1 FOREIGN KEY (fk_identificacion) 
    REFERENCES tipo_identificacion (idTipo_Identificacion)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_persona | INT | PK, AUTO_INCREMENT | Identificador único de la persona |
| fk_identificacion | INT | NOT NULL, FK | Referencia al tipo de identificación |
| dni_otro | VARCHAR(11) | NOT NULL, UNIQUE | Número de documento único |
| apellido_paterno | VARCHAR(45) | NOT NULL | Apellido paterno |
| apellido_materno | VARCHAR(45) | NOT NULL | Apellido materno |
| nombres | VARCHAR(45) | NOT NULL | Nombres de la persona |
| numero | VARCHAR(9) | NOT NULL | Número telefónico |

**Relaciones**:
- FK: fk_identificacion → tipo_identificacion.idTipo_Identificacion

**Índices**:
- PRIMARY KEY: id_persona
- UNIQUE: dni_otro
- INDEX: fk_Persona_Tipo_Identificacion1_idx

---

### 3. **regiones**
**Propósito**: Almacenar las regiones del Perú donde opera la empresa

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS regiones (
  id_region INT AUTO_INCREMENT NOT NULL,
  nombre_region VARCHAR(45) NOT NULL,
  PRIMARY KEY (id_region)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_region | INT | PK, AUTO_INCREMENT | Identificador único de región |
| nombre_region | VARCHAR(45) | NOT NULL | Nombre de la región |

**Índices**:
- PRIMARY KEY: id_region

---

### 4. **ciudades**
**Propósito**: Almacenar las ciudades por región donde tiene presencia la empresa

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS ciudades (
  id_ciudad INT AUTO_INCREMENT NOT NULL,
  nombre_ciudad VARCHAR(45) NOT NULL,
  fk_idregion INT NOT NULL,
  PRIMARY KEY (id_ciudad),
  KEY fk_Ciudades_Regiones1_idx (fk_idregion),
  CONSTRAINT fk_Ciudades_Regiones1 FOREIGN KEY (fk_idregion) 
    REFERENCES regiones (id_region)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_ciudad | INT | PK, AUTO_INCREMENT | Identificador único de ciudad |
| nombre_ciudad | VARCHAR(45) | NOT NULL | Nombre de la ciudad |
| fk_idregion | INT | NOT NULL, FK | Referencia a la región |

**Relaciones**:
- FK: fk_idregion → regiones.id_region

**Índices**:
- PRIMARY KEY: id_ciudad
- INDEX: fk_Ciudades_Regiones1_idx

---

### 5. **tiendas**
**Propósito**: Almacenar información de las sucursales/tiendas de retail

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS tiendas (
  codigo_tienda VARCHAR(45) NOT NULL,
  nombre VARCHAR(45) NOT NULL,
  direccion VARCHAR(45) NOT NULL,
  telefono VARCHAR(9) NOT NULL,
  fk_idciudad INT NOT NULL,
  PRIMARY KEY (codigo_tienda),
  KEY fk_Tiendas_Ciudades1_idx (fk_idciudad),
  CONSTRAINT fk_Tiendas_Ciudades1 FOREIGN KEY (fk_idciudad) 
    REFERENCES ciudades (id_ciudad)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| codigo_tienda | VARCHAR(45) | PK, UNIQUE | Código único de la tienda |
| nombre | VARCHAR(45) | NOT NULL | Nombre comercial de la tienda |
| direccion | VARCHAR(45) | NOT NULL | Dirección física de la tienda |
| telefono | VARCHAR(9) | NOT NULL | Teléfono de contacto |
| fk_idciudad | INT | NOT NULL, FK | Referencia a la ciudad |

**Relaciones**:
- FK: fk_idciudad → ciudades.id_ciudad

**Índices**:
- PRIMARY KEY: codigo_tienda
- INDEX: fk_Tiendas_Ciudades1_idx

---

### 6. **cargos**
**Propósito**: Catálogo de posiciones laborales disponibles

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS cargos (
  idcargo INT AUTO_INCREMENT NOT NULL,
  cargo VARCHAR(45) NOT NULL,
  PRIMARY KEY (idcargo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| idcargo | INT | PK, AUTO_INCREMENT | Identificador único del cargo |
| cargo | VARCHAR(45) | NOT NULL | Nombre del cargo |

**Índices**:
- PRIMARY KEY: idcargo

---

### 7. **empleados**
**Propósito**: Almacenar información de los empleados de la empresa

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS empleados (
  codigo_empleado VARCHAR(45) NOT NULL,
  fk_idcargo INT NOT NULL,
  fk_idpersona INT NOT NULL,
  fecha_registro TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  estado TINYINT NOT NULL DEFAULT 1,
  PRIMARY KEY (codigo_empleado),
  UNIQUE KEY codigo_empleado_UNIQUE (codigo_empleado),
  KEY fk_Empleados_table11_idx (fk_idcargo),
  KEY fk_Empleados_Persona1_idx (fk_idpersona),
  CONSTRAINT fk_Empleados_table11 FOREIGN KEY (fk_idcargo) 
    REFERENCES cargos (idcargo),
  CONSTRAINT fk_Empleados_Persona1 FOREIGN KEY (fk_idpersona) 
    REFERENCES persona (id_persona)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| codigo_empleado | VARCHAR(45) | PK, UNIQUE | Código único del empleado |
| fk_idcargo | INT | NOT NULL, FK | Referencia al cargo |
| fk_idpersona | INT | NOT NULL, FK | Referencia a datos personales |
| fecha_registro | TIMESTAMP | NOT NULL | Fecha de registro del empleado |
| estado | TINYINT | NOT NULL | Estado (1=activo, 0=inactivo) |

**Relaciones**:
- FK: fk_idcargo → cargos.idcargo
- FK: fk_idpersona → persona.id_persona

**Índices**:
- PRIMARY KEY: codigo_empleado
- UNIQUE: codigo_empleado_UNIQUE

---

### 8. **asignaciones**
**Propósito**: Registrar la asignación actual de empleados a tiendas

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS asignaciones (
  codigo_tienda VARCHAR(45) NOT NULL,
  codigo_empleado VARCHAR(45) NOT NULL,
  fecha_ingreso DATE NOT NULL,
  fecha_culminacion DATE NULL,
  PRIMARY KEY (codigo_tienda, codigo_empleado),
  KEY fk_Equipos_Tiendas1_idx (codigo_tienda),
  KEY fk_Equipos_Empleados1_idx (codigo_empleado),
  CONSTRAINT fk_Equipos_Tiendas1 FOREIGN KEY (codigo_tienda) 
    REFERENCES tiendas (codigo_tienda),
  CONSTRAINT fk_Equipos_Empleados1 FOREIGN KEY (codigo_empleado) 
    REFERENCES empleados (codigo_empleado)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| codigo_tienda | VARCHAR(45) | PK, FK | Código de la tienda |
| codigo_empleado | VARCHAR(45) | PK, FK | Código del empleado |
| fecha_ingreso | DATE | NOT NULL | Fecha de asignación |
| fecha_culminacion | DATE | NULL | Fecha de término de asignación |

**Relaciones**:
- FK: codigo_tienda → tiendas.codigo_tienda
- FK: codigo_empleado → empleados.codigo_empleado

**Índices**:
- PRIMARY KEY: (codigo_tienda, codigo_empleado)

---

### 9. **historial_asignaciones**
**Propósito**: Mantener un registro histórico de cambios de asignación de empleados

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS historial_asignaciones (
  idHistorial_Asignaciones INT AUTO_INCREMENT NOT NULL,
  empleado VARCHAR(45) NOT NULL,
  codigo_tienda_anterior VARCHAR(45) NOT NULL,
  codigo_tienda_actual VARCHAR(45) NOT NULL,
  fecha_actualizacion DATE NOT NULL,
  responsable VARCHAR(45) NOT NULL,
  PRIMARY KEY (idHistorial_Asignaciones)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| idHistorial_Asignaciones | INT | PK, AUTO_INCREMENT | ID único del registro histórico |
| empleado | VARCHAR(45) | NOT NULL | Código del empleado |
| codigo_tienda_anterior | VARCHAR(45) | NOT NULL | Tienda anterior |
| codigo_tienda_actual | VARCHAR(45) | NOT NULL | Tienda actual |
| fecha_actualizacion | DATE | NOT NULL | Fecha del cambio |
| responsable | VARCHAR(45) | NOT NULL | Quien realizó el cambio |

**Índices**:
- PRIMARY KEY: idHistorial_Asignaciones

---

### 10. **categorias**
**Propósito**: Catálogo de categorías de productos

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS categorias (
  idcategoria INT AUTO_INCREMENT NOT NULL,
  nombre VARCHAR(45) NOT NULL,
  PRIMARY KEY (idcategoria)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| idcategoria | INT | PK, AUTO_INCREMENT | Identificador único de categoría |
| nombre | VARCHAR(45) | NOT NULL | Nombre de la categoría |

**Índices**:
- PRIMARY KEY: idcategoria

---

### 11. **productos**
**Propósito**: Catálogo de productos disponibles para la venta

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS productos (
  codigo_producto VARCHAR(45) NOT NULL,
  nombre VARCHAR(45) NOT NULL,
  descripcion TEXT NULL,
  precio_venta DECIMAL(10,2) NOT NULL,
  fk_idcategoria INT NOT NULL,
  PRIMARY KEY (codigo_producto),
  UNIQUE KEY codigo_producto_UNIQUE (codigo_producto),
  KEY fk_Productos_Categorias_idx (fk_idcategoria),
  CONSTRAINT fk_Productos_Categorias FOREIGN KEY (fk_idcategoria) 
    REFERENCES categorias (idcategoria)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| codigo_producto | VARCHAR(45) | PK, UNIQUE | Código único del producto |
| nombre | VARCHAR(45) | NOT NULL | Nombre del producto |
| descripcion | TEXT | NULL | Descripción detallada |
| precio_venta | DECIMAL(10,2) | NOT NULL | Precio de venta al público |
| fk_idcategoria | INT | NOT NULL, FK | Referencia a la categoría |

**Relaciones**:
- FK: fk_idcategoria → categorias.idcategoria

**Índices**:
- PRIMARY KEY: codigo_producto
- INDEX: fk_Productos_Categorias_idx

---

### 12. **proveedores**
**Propósito**: Almacenar información de proveedores de productos

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS proveedores (
  codigo_proveedor VARCHAR(45) NOT NULL,
  nombre VARCHAR(45) NOT NULL,
  ruc VARCHAR(11) NOT NULL,
  direccion VARCHAR(45) NOT NULL,
  telefono VARCHAR(9) NOT NULL,
  PRIMARY KEY (codigo_proveedor),
  UNIQUE KEY codigo_proveedor_UNIQUE (codigo_proveedor)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| codigo_proveedor | VARCHAR(45) | PK, UNIQUE | Código único del proveedor |
| nombre | VARCHAR(45) | NOT NULL | Razón social del proveedor |
| ruc | VARCHAR(11) | NOT NULL | RUC del proveedor |
| direccion | VARCHAR(45) | NOT NULL | Dirección del proveedor |
| telefono | VARCHAR(9) | NOT NULL | Teléfono de contacto |

**Índices**:
- PRIMARY KEY: codigo_proveedor

---

### 13. **compras**
**Propósito**: Registrar compras realizadas a proveedores

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS compras (
  id_compra INT AUTO_INCREMENT NOT NULL,
  codigo_proveedor VARCHAR(45) NOT NULL,
  fecha_compra DATE NOT NULL,
  monto DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (id_compra),
  KEY fk_Compras_Proveedores1_idx (codigo_proveedor),
  CONSTRAINT fk_Compras_Proveedores1 FOREIGN KEY (codigo_proveedor) 
    REFERENCES proveedores (codigo_proveedor)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_compra | INT | PK, AUTO_INCREMENT | Identificador único de compra |
| codigo_proveedor | VARCHAR(45) | NOT NULL, FK | Referencia al proveedor |
| fecha_compra | DATE | NOT NULL | Fecha de la compra |
| monto | DECIMAL(10,2) | NOT NULL | Monto total de la compra |

**Relaciones**:
- FK: codigo_proveedor → proveedores.codigo_proveedor

**Índices**:
- PRIMARY KEY: id_compra
- INDEX: fk_Compras_Proveedores1_idx

---

### 14. **detalle_compras**
**Propósito**: Detallar línea por línea los productos en cada compra

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS detalle_compras (
  id_detalle_compra INT AUTO_INCREMENT NOT NULL,
  codigo_producto VARCHAR(45) NOT NULL,
  id_compra INT NOT NULL,
  precio_compra DECIMAL(10,2) NOT NULL,
  cantidad INT NOT NULL,
  subtotal DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (id_detalle_compra),
  KEY fk_Detalle_Compras_Productos1_idx (codigo_producto),
  KEY fk_Detalle_Compras_Compras1_idx (id_compra),
  CONSTRAINT fk_Detalle_Compras_Productos1 FOREIGN KEY (codigo_producto) 
    REFERENCES productos (codigo_producto),
  CONSTRAINT fk_Detalle_Compras_Compras1 FOREIGN KEY (id_compra) 
    REFERENCES compras (id_compra)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_detalle_compra | INT | PK, AUTO_INCREMENT | ID único del detalle |
| codigo_producto | VARCHAR(45) | NOT NULL, FK | Referencia al producto |
| id_compra | INT | NOT NULL, FK | Referencia a la compra |
| precio_compra | DECIMAL(10,2) | NOT NULL | Precio unitario de compra |
| cantidad | INT | NOT NULL | Cantidad comprada |
| subtotal | DECIMAL(10,2) | NOT NULL | Subtotal (cantidad × precio) |

**Relaciones**:
- FK: codigo_producto → productos.codigo_producto
- FK: id_compra → compras.id_compra

**Índices**:
- PRIMARY KEY: id_detalle_compra

---

### 15. **inventarios**
**Propósito**: Controlar el stock de productos en cada tienda

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS inventarios (
  id_inventario INT AUTO_INCREMENT NOT NULL,
  codigo_producto VARCHAR(45) NOT NULL,
  codigo_tienda VARCHAR(45) NOT NULL,
  stock_disponible INT NOT NULL,
  fecha_ingreso DATE NOT NULL,
  fecha_vencimiento DATE NULL,
  PRIMARY KEY (id_inventario),
  KEY fk_Inventarios_Productos1_idx (codigo_producto),
  KEY fk_Inventarios_Tiendas1_idx (codigo_tienda),
  CONSTRAINT fk_Inventarios_Productos1 FOREIGN KEY (codigo_producto) 
    REFERENCES productos (codigo_producto),
  CONSTRAINT fk_Inventarios_Tiendas1 FOREIGN KEY (codigo_tienda) 
    REFERENCES tiendas (codigo_tienda)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_inventario | INT | PK, AUTO_INCREMENT | ID único del registro |
| codigo_producto | VARCHAR(45) | NOT NULL, FK | Referencia al producto |
| codigo_tienda | VARCHAR(45) | NOT NULL, FK | Referencia a la tienda |
| stock_disponible | INT | NOT NULL | Cantidad disponible |
| fecha_ingreso | DATE | NOT NULL | Fecha de ingreso a inventario |
| fecha_vencimiento | DATE | NULL | Fecha de vencimiento del producto |

**Relaciones**:
- FK: codigo_producto → productos.codigo_producto
- FK: codigo_tienda → tiendas.codigo_tienda

**Índices**:
- PRIMARY KEY: id_inventario

---

### 16. **distribucion_compras**
**Propósito**: Registrar la distribución de productos comprados a diferentes tiendas

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS distribucion_compras (
  id_distribucion INT AUTO_INCREMENT NOT NULL,
  cantidad INT NOT NULL,
  codigo_tienda VARCHAR(45) NOT NULL,
  fk_id_detalle_compra INT NOT NULL,
  PRIMARY KEY (id_distribucion),
  KEY fk_Distribucion_Compras_Tiendas1_idx (codigo_tienda),
  KEY fk_Distribucion_Compras_Detalle_Compras1_idx (fk_id_detalle_compra),
  CONSTRAINT fk_Distribucion_Compras_Tiendas1 FOREIGN KEY (codigo_tienda) 
    REFERENCES tiendas (codigo_tienda),
  CONSTRAINT fk_Distribucion_Compras_Detalle_Compras1 FOREIGN KEY (fk_id_detalle_compra) 
    REFERENCES detalle_compras (id_detalle_compra)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_distribucion | INT | PK, AUTO_INCREMENT | ID único de distribución |
| cantidad | INT | NOT NULL | Cantidad distribuida |
| codigo_tienda | VARCHAR(45) | NOT NULL, FK | Tienda destino |
| fk_id_detalle_compra | INT | NOT NULL, FK | Referencia al detalle de compra |

**Relaciones**:
- FK: codigo_tienda → tiendas.codigo_tienda
- FK: fk_id_detalle_compra → detalle_compras.id_detalle_compra

**Índices**:
- PRIMARY KEY: id_distribucion

---

### 17. **clientes**
**Propósito**: Almacenar información de clientes registrados

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS clientes (
  idClientes INT AUTO_INCREMENT NOT NULL,
  fecha_registro TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  correo VARCHAR(45) NOT NULL,
  fk_idpersona INT NOT NULL,
  PRIMARY KEY (idClientes),
  KEY fk_Clientes_Persona1_idx (fk_idpersona),
  CONSTRAINT fk_Clientes_Persona1 FOREIGN KEY (fk_idpersona) 
    REFERENCES persona (id_persona)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| idClientes | INT | PK, AUTO_INCREMENT | Identificador único del cliente |
| fecha_registro | TIMESTAMP | NOT NULL | Fecha de registro |
| correo | VARCHAR(45) | NOT NULL | Correo electrónico |
| fk_idpersona | INT | NOT NULL, FK | Referencia a datos personales |

**Relaciones**:
- FK: fk_idpersona → persona.id_persona

**Índices**:
- PRIMARY KEY: idClientes

---

### 18. **metodos_pago**
**Propósito**: Catálogo de métodos de pago disponibles

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS metodos_pago (
  id_metodo INT AUTO_INCREMENT NOT NULL,
  descripcion VARCHAR(45) NOT NULL,
  PRIMARY KEY (id_metodo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_metodo | INT | PK, AUTO_INCREMENT | ID único del método |
| descripcion | VARCHAR(45) | NOT NULL | Descripción (Efectivo, Tarjeta, etc.) |

**Índices**:
- PRIMARY KEY: id_metodo

---

### 19. **ventas**
**Propósito**: Registrar transacciones de venta realizadas

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS ventas (
  idventa INT AUTO_INCREMENT NOT NULL,
  fecha_venta DATE NOT NULL,
  monto DECIMAL(10,2) NOT NULL,
  codigo_empleado VARCHAR(45) NOT NULL,
  fk_idcliente INT NULL,
  PRIMARY KEY (idventa),
  KEY fk_Ventas_Empleados1_idx (codigo_empleado),
  KEY fk_Ventas_Clientes1_idx (fk_idcliente),
  CONSTRAINT fk_Ventas_Empleados1 FOREIGN KEY (codigo_empleado) 
    REFERENCES empleados (codigo_empleado),
  CONSTRAINT fk_Ventas_Clientes1 FOREIGN KEY (fk_idcliente) 
    REFERENCES clientes (idClientes)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| idventa | INT | PK, AUTO_INCREMENT | ID único de la venta |
| fecha_venta | DATE | NOT NULL | Fecha de la transacción |
| monto | DECIMAL(10,2) | NOT NULL | Monto total de la venta |
| codigo_empleado | VARCHAR(45) | NOT NULL, FK | Empleado que realizó la venta |
| fk_idcliente | INT | NULL, FK | Cliente (opcional) |

**Relaciones**:
- FK: codigo_empleado → empleados.codigo_empleado
- FK: fk_idcliente → clientes.idClientes

**Índices**:
- PRIMARY KEY: idventa

---

### 20. **detalle_ventas**
**Propósito**: Detallar línea por línea los productos en cada venta

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS detalle_ventas (
  id_detalle_venta INT AUTO_INCREMENT NOT NULL,
  Productos_codigo VARCHAR(45) NOT NULL,
  Ventas_idventa INT NOT NULL,
  precio_unitario DECIMAL(10,2) NOT NULL,
  cantidad INT NOT NULL,
  subtotal DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (id_detalle_venta),
  KEY fk_Detalle_Ventas_Productos1_idx (Productos_codigo),
  KEY fk_Detalle_Ventas_Ventas1_idx (Ventas_idventa),
  CONSTRAINT fk_Detalle_Ventas_Productos1 FOREIGN KEY (Productos_codigo) 
    REFERENCES productos (codigo_producto),
  CONSTRAINT fk_Detalle_Ventas_Ventas1 FOREIGN KEY (Ventas_idventa) 
    REFERENCES ventas (idventa)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_detalle_venta | INT | PK, AUTO_INCREMENT | ID único del detalle |
| Productos_codigo | VARCHAR(45) | NOT NULL, FK | Referencia al producto |
| Ventas_idventa | INT | NOT NULL, FK | Referencia a la venta |
| precio_unitario | DECIMAL(10,2) | NOT NULL | Precio unitario de venta |
| cantidad | INT | NOT NULL | Cantidad vendida |
| subtotal | DECIMAL(10,2) | NOT NULL | Subtotal (cantidad × precio) |

**Relaciones**:
- FK: Productos_codigo → productos.codigo_producto
- FK: Ventas_idventa → ventas.idventa

**Índices**:
- PRIMARY KEY: id_detalle_venta

---

### 21. **pagos_ventas**
**Propósito**: Registrar los pagos realizados por las ventas

**Código SQL**:
```sql
CREATE TABLE IF NOT EXISTS pagos_ventas (
  id_pago INT AUTO_INCREMENT NOT NULL,
  monto_pagado VARCHAR(45) NOT NULL,
  fk_idventa INT NOT NULL,
  fk_id_metodo INT NOT NULL,
  PRIMARY KEY (id_pago),
  KEY fk_Pagos_Ventas_Ventas1_idx (fk_idventa),
  KEY fk_Pagos_Ventas_Metodos_Pago1_idx (fk_id_metodo),
  CONSTRAINT fk_Pagos_Ventas_Ventas1 FOREIGN KEY (fk_idventa) 
    REFERENCES ventas (idventa),
  CONSTRAINT fk_Pagos_Ventas_Metodos_Pago1 FOREIGN KEY (fk_id_metodo) 
    REFERENCES metodos_pago (id_metodo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| id_pago | INT | PK, AUTO_INCREMENT | ID único del pago |
| monto_pagado | VARCHAR(45) | NOT NULL | Monto pagado |
| fk_idventa | INT | NOT NULL, FK | Referencia a la venta |
| fk_id_metodo | INT | NOT NULL, FK | Método de pago utilizado |

**Relaciones**:
- FK: fk_idventa → ventas.idventa
- FK: fk_id_metodo → metodos_pago.id_metodo

**Índices**:
- PRIMARY KEY: id_pago

---

## DIAGRAMA DE RELACIONES

```
tipo_identificacion
    ↓
persona ← clientes
    ↓
empleados → asignaciones → tiendas → ciudades → regiones
    ↓
    ventas → detalle_ventas → productos ← detalle_compras ← compras ← proveedores
    ↓
    pagos_ventas → metodos_pago

productos → inventarios → tiendas
detalle_compras → distribucion_compras → tiendas

empleados → historial_asignaciones (registro histórico)
```

---

## CARACTERÍSTICAS PRINCIPALES

### ✓ Gestión de Recursos Humanos
- Control de empleados, cargos y asignaciones a tiendas
- Histórico de cambios de asignación
- Información personal centralizada

### ✓ Gestión de Tiendas
- Múltiples sucursales por región/ciudad
- Información de contacto y ubicación
- Control de inventario por tienda

### ✓ Gestión de Productos
- Catálogo organizado por categorías
- Control de precios de venta
- Descripción de productos

### ✓ Gestión de Compras
- Registro de compras a proveedores
- Detalles de línea de compra
- Distribución de productos a tiendas
- Control de inventario con fechas de vencimiento

### ✓ Gestión de Ventas
- Registro de transacciones
- Detalles de productos vendidos
- Registro de clientes
- Control de métodos de pago

### ✓ Gestión de Proveedores
- Información de contacto
- RUC y datos fiscales

---

## NOTAS IMPORTANTES

1. **Integridad Referencial**: Todas las claves foráneas están configuradas
2. **Motor**: InnoDB para garantizar transacciones ACID
3. **Charset**: utf8mb3_general_ci para soporte de caracteres latinos
4. **Claves Primarias**: Todas las tablas tienen claves primarias definidas
5. **Índices**: Optimizados para consultas frecuentes

