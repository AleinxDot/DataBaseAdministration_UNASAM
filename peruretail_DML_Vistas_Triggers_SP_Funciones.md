# COMPONENTES DML - BASE DE DATOS PERURETAIL

## Información General
- **Base de Datos**: peruretail
- **Componentes**: 5 Vistas + 5 Triggers + 5 Procedimientos Almacenados + 5 Funciones
- **Propósito**: Automatización, reportes y gestión de datos

---

## PARTE 1: VISTAS (VIEWS)

Las vistas proporcionan una forma simplificada de acceder a datos complejos sin duplicar información.

### Vista 1: **vw_resumen_ventas_por_empleado**
**Propósito**: Mostrar el resumen de ventas por empleado con información personal

```sql
CREATE OR REPLACE VIEW vw_resumen_ventas_por_empleado AS
SELECT 
  e.codigo_empleado,
  CONCAT(p.nombres, ' ', p.apellido_paterno, ' ', p.apellido_materno) AS nombre_completo,
  c.cargo,
  COUNT(v.idventa) AS total_ventas,
  SUM(v.monto) AS monto_total_ventas,
  AVG(v.monto) AS promedio_venta,
  MAX(v.fecha_venta) AS ultima_venta,
  e.estado
FROM empleados e
INNER JOIN persona p ON e.fk_idpersona = p.id_persona
INNER JOIN cargos c ON e.fk_idcargo = c.idcargo
LEFT JOIN ventas v ON e.codigo_empleado = v.codigo_empleado
GROUP BY e.codigo_empleado, p.id_persona, c.idcargo
ORDER BY monto_total_ventas DESC;
```

**Campos Retornados**:

| Campo | Descripción |
|-------|-------------|
| codigo_empleado | Código del empleado |
| nombre_completo | Nombre completo del empleado |
| cargo | Puesto que desempeña |
| total_ventas | Cantidad de transacciones |
| monto_total_ventas | Suma de todos los montos |
| promedio_venta | Promedio por transacción |
| ultima_venta | Fecha de la última venta |
| estado | Estado del empleado (1=activo, 0=inactivo) |

---

### Vista 2: **vw_inventario_por_tienda**
**Propósito**: Ver el estado del inventario organizado por tienda y producto

```sql
CREATE OR REPLACE VIEW vw_inventario_por_tienda AS
SELECT 
  t.codigo_tienda,
  t.nombre AS nombre_tienda,
  c.nombre_ciudad,
  r.nombre_region,
  p.codigo_producto,
  p.nombre AS nombre_producto,
  cat.nombre AS categoria,
  i.stock_disponible,
  p.precio_venta,
  (i.stock_disponible * p.precio_venta) AS valor_inventario,
  i.fecha_ingreso,
  i.fecha_vencimiento,
  CASE 
    WHEN i.stock_disponible = 0 THEN 'Sin Stock'
    WHEN i.stock_disponible < 10 THEN 'Stock Bajo'
    ELSE 'Stock Disponible'
  END AS estado_stock
FROM inventarios i
INNER JOIN tiendas t ON i.codigo_tienda = t.codigo_tienda
INNER JOIN ciudades c ON t.fk_idciudad = c.id_ciudad
INNER JOIN regiones r ON c.fk_idregion = r.id_region
INNER JOIN productos p ON i.codigo_producto = p.codigo_producto
INNER JOIN categorias cat ON p.fk_idcategoria = cat.idcategoria
ORDER BY t.codigo_tienda, p.nombre;
```

**Campos Retornados**:

| Campo | Descripción |
|-------|-------------|
| codigo_tienda | Código de la tienda |
| nombre_tienda | Nombre de la tienda |
| nombre_ciudad | Ciudad donde está ubicada |
| nombre_region | Región de operación |
| codigo_producto | Código del producto |
| nombre_producto | Nombre del producto |
| categoria | Categoría del producto |
| stock_disponible | Cantidad en stock |
| precio_venta | Precio unitario |
| valor_inventario | Stock × Precio |
| fecha_ingreso | Fecha de ingreso |
| fecha_vencimiento | Fecha de vencimiento |
| estado_stock | Estado actual del stock |

---

### Vista 3: **vw_detalle_compras_con_distribucion**
**Propósito**: Ver detalles de compras con información de distribución a tiendas

```sql
CREATE OR REPLACE VIEW vw_detalle_compras_con_distribucion AS
SELECT 
  c.id_compra,
  prov.codigo_proveedor,
  prov.nombre AS nombre_proveedor,
  c.fecha_compra,
  dc.codigo_producto,
  p.nombre AS nombre_producto,
  dc.cantidad AS cantidad_comprada,
  dc.precio_compra,
  dc.subtotal,
  COALESCE(SUM(dist.cantidad), 0) AS cantidad_distribuida,
  (dc.cantidad - COALESCE(SUM(dist.cantidad), 0)) AS cantidad_pendiente,
  GROUP_CONCAT(DISTINCT t.nombre SEPARATOR ', ') AS tiendas_distribuidas
FROM compras c
INNER JOIN proveedores prov ON c.codigo_proveedor = prov.codigo_proveedor
INNER JOIN detalle_compras dc ON c.id_compra = dc.id_compra
INNER JOIN productos p ON dc.codigo_producto = p.codigo_producto
LEFT JOIN distribucion_compras dist ON dc.id_detalle_compra = dist.fk_id_detalle_compra
LEFT JOIN tiendas t ON dist.codigo_tienda = t.codigo_tienda
GROUP BY dc.id_detalle_compra
ORDER BY c.id_compra DESC, dc.codigo_producto;
```

**Campos Retornados**:

| Campo | Descripción |
|-------|-------------|
| id_compra | ID de la compra |
| codigo_proveedor | Código del proveedor |
| nombre_proveedor | Nombre del proveedor |
| fecha_compra | Fecha de la compra |
| codigo_producto | Código del producto |
| nombre_producto | Nombre del producto |
| cantidad_comprada | Total comprado |
| precio_compra | Precio unitario |
| subtotal | Monto total de la línea |
| cantidad_distribuida | Cantidad ya distribuida |
| cantidad_pendiente | Cantidad sin distribuir |
| tiendas_distribuidas | Tiendas que recibieron |

---

### Vista 4: **vw_clientes_con_historial_compras**
**Propósito**: Información de clientes con historial de compras

```sql
CREATE OR REPLACE VIEW vw_clientes_con_historial_compras AS
SELECT 
  cl.idClientes,
  CONCAT(p.nombres, ' ', p.apellido_paterno, ' ', p.apellido_materno) AS nombre_completo,
  p.dni_otro AS documento,
  p.numero AS telefono,
  cl.correo,
  cl.fecha_registro,
  COUNT(v.idventa) AS total_compras,
  SUM(v.monto) AS monto_total_gastado,
  AVG(v.monto) AS promedio_compra,
  MAX(v.fecha_venta) AS ultima_compra,
  (CURDATE() - MAX(v.fecha_venta)) AS dias_sin_comprar
FROM clientes cl
INNER JOIN persona p ON cl.fk_idpersona = p.id_persona
LEFT JOIN ventas v ON cl.idClientes = v.fk_idcliente
GROUP BY cl.idClientes, p.id_persona
ORDER BY monto_total_gastado DESC;
```

**Campos Retornados**:

| Campo | Descripción |
|-------|-------------|
| idClientes | ID del cliente |
| nombre_completo | Nombre completo |
| documento | Número de DNI |
| telefono | Teléfono |
| correo | Email |
| fecha_registro | Fecha de registro |
| total_compras | Cantidad de compras |
| monto_total_gastado | Monto total gastado |
| promedio_compra | Promedio por compra |
| ultima_compra | Fecha de última compra |
| dias_sin_comprar | Días desde última compra |

---

### Vista 5: **vw_rendimiento_tiendas**
**Propósito**: Análisis de rendimiento de cada tienda

```sql
CREATE OR REPLACE VIEW vw_rendimiento_tiendas AS
SELECT 
  t.codigo_tienda,
  t.nombre AS nombre_tienda,
  c.nombre_ciudad,
  r.nombre_region,
  COUNT(DISTINCT v.idventa) AS total_transacciones,
  SUM(v.monto) AS total_ingresos,
  AVG(v.monto) AS promedio_transaccion,
  COUNT(DISTINCT a.codigo_empleado) AS empleados_asignados,
  SUM(i.stock_disponible) AS stock_total,
  COUNT(DISTINCT inv.codigo_producto) AS productos_diferentes,
  MAX(v.fecha_venta) AS ultima_venta,
  ROUND((SUM(v.monto) / COUNT(DISTINCT v.idventa)), 2) AS ticket_promedio
FROM tiendas t
INNER JOIN ciudades c ON t.fk_idciudad = c.id_ciudad
INNER JOIN regiones r ON c.fk_idregion = r.id_region
LEFT JOIN asignaciones a ON t.codigo_tienda = a.codigo_tienda AND a.fecha_culminacion IS NULL
LEFT JOIN ventas v ON a.codigo_empleado = v.codigo_empleado
LEFT JOIN inventarios i ON t.codigo_tienda = i.codigo_tienda
LEFT JOIN inventarios inv ON t.codigo_tienda = inv.codigo_tienda
GROUP BY t.codigo_tienda, c.id_ciudad, r.id_region
ORDER BY total_ingresos DESC;
```

**Campos Retornados**:



| Campo | Descripción |
|-------|-------------|
| codigo_tienda | Código de la tienda |
| nombre_tienda | Nombre de la tienda |
| nombre_ciudad | Ciudad |
| nombre_region | Región |
| total_transacciones | Cantidad de ventas |
| total_ingresos | Monto total vendido |
| promedio_transaccion | Promedio por transacción |
| empleados_asignados | Personal activo |
| stock_total | Stock total disponible |
| productos_diferentes | Variedad de productos |
| ultima_venta | Fecha de última venta |
| ticket_promedio | Promedio de venta |

---

## PARTE 2: TRIGGERS

Los triggers automatizan procesos al ocurrir cambios en los datos.

### Trigger 1: **trg_actualizar_historial_asignaciones**
**Propósito**: Registrar automáticamente cambios en asignaciones de empleados

```sql
DELIMITER //

CREATE TRIGGER trg_actualizar_historial_asignaciones
AFTER UPDATE ON asignaciones
FOR EACH ROW
BEGIN
  IF OLD.codigo_tienda != NEW.codigo_tienda THEN
    INSERT INTO historial_asignaciones (
      empleado,
      codigo_tienda_anterior,
      codigo_tienda_actual,
      fecha_actualizacion,
      responsable
    ) VALUES (
      NEW.codigo_empleado,
      OLD.codigo_tienda,
      NEW.codigo_tienda,
      CURDATE(),
      USER()
    );
  END IF;
END //

DELIMITER ;
```

**Descripción**:
- Se activa cuando se actualiza la tabla `asignaciones`
- Si cambia `codigo_tienda`, registra automáticamente en `historial_asignaciones`
- Captura usuario y fecha actual
- Útil para auditoría de movimientos de personal

---

### Trigger 2: **trg_validar_stock_suficiente**
**Propósito**: Validar que haya stock disponible antes de procesar una venta

```sql
DELIMITER //

CREATE TRIGGER trg_validar_stock_suficiente
BEFORE INSERT ON detalle_ventas
FOR EACH ROW
BEGIN
  DECLARE v_stock INT;
  DECLARE v_tienda VARCHAR(45);
  
  -- Obtener la tienda del empleado que realiza la venta
  SELECT a.codigo_tienda INTO v_tienda
  FROM empleados e
  INNER JOIN asignaciones a ON e.codigo_empleado = a.codigo_empleado
  WHERE e.codigo_empleado = (
    SELECT codigo_empleado FROM ventas WHERE idventa = NEW.Ventas_idventa
  )
  AND a.fecha_culminacion IS NULL
  LIMIT 1;
  
  -- Verificar stock
  SELECT COALESCE(stock_disponible, 0) INTO v_stock
  FROM inventarios
  WHERE codigo_producto = NEW.Productos_codigo
  AND codigo_tienda = v_tienda;
  
  IF v_stock < NEW.cantidad THEN
    SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'Stock insuficiente para procesar esta venta';
  END IF;
END //

DELIMITER ;
```

**Descripción**:
- Se activa antes de insertar en `detalle_ventas`
- Verifica que exista stock suficiente en la tienda
- Si no hay stock, rechaza la operación con un error
- Previene venta de productos sin disponibilidad

---

### Trigger 3: **trg_actualizar_inventario_post_venta**
**Propósito**: Reducir automáticamente el stock cuando se registra una venta

```sql
DELIMITER //

CREATE TRIGGER trg_actualizar_inventario_post_venta
AFTER INSERT ON detalle_ventas
FOR EACH ROW
BEGIN
  DECLARE v_tienda VARCHAR(45);
  
  -- Obtener la tienda del empleado
  SELECT a.codigo_tienda INTO v_tienda
  FROM empleados e
  INNER JOIN asignaciones a ON e.codigo_empleado = a.codigo_empleado
  WHERE e.codigo_empleado = (
    SELECT codigo_empleado FROM ventas WHERE idventa = NEW.Ventas_idventa
  )
  AND a.fecha_culminacion IS NULL
  LIMIT 1;
  
  -- Actualizar stock
  UPDATE inventarios
  SET stock_disponible = stock_disponible - NEW.cantidad
  WHERE codigo_producto = NEW.Productos_codigo
  AND codigo_tienda = v_tienda;
END //

DELIMITER ;
```

**Descripción**:
- Se activa después de insertar en `detalle_ventas`
- Reduce automáticamente el stock en la tienda correspondiente
- Mantiene la consistencia del inventario
- Relaciona venta con tienda a través del empleado

---

### Trigger 4: **trg_auditoria_cambios_precio_producto**
**Propósito**: Registrar cambios en precios de productos

```sql
DELIMITER //

CREATE TRIGGER trg_auditoria_cambios_precio_producto
BEFORE UPDATE ON productos
FOR EACH ROW
BEGIN
  IF OLD.precio_venta != NEW.precio_venta THEN
    INSERT INTO historial_cambios_precios (
      codigo_producto,
      precio_anterior,
      precio_nuevo,
      fecha_cambio,
      usuario
    ) VALUES (
      OLD.codigo_producto,
      OLD.precio_venta,
      NEW.precio_venta,
      NOW(),
      USER()
    );
  END IF;
END //

DELIMITER ;
```

**Nota**: Requiere crear tabla `historial_cambios_precios`:
```sql
CREATE TABLE IF NOT EXISTS historial_cambios_precios (
  id_cambio INT AUTO_INCREMENT PRIMARY KEY,
  codigo_producto VARCHAR(45),
  precio_anterior DECIMAL(10,2),
  precio_nuevo DECIMAL(10,2),
  fecha_cambio DATETIME,
  usuario VARCHAR(100),
  KEY FK_producto (codigo_producto),
  CONSTRAINT fk_producto_cambios FOREIGN KEY (codigo_producto)
    REFERENCES productos (codigo_producto)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;
```

**Descripción**:
- Registra cada cambio de precio en productos
- Guarda precio anterior, nuevo, fecha y usuario
- Útil para análisis histórico de precios
- Facilita auditoría de cambios

---

### Trigger 5: **trg_validar_fecha_vencimiento_producto**
**Propósito**: Alertar cuando un producto está próximo a vencer

```sql
DELIMITER //

CREATE TRIGGER trg_validar_fecha_vencimiento_producto
BEFORE INSERT ON inventarios
FOR EACH ROW
BEGIN
  DECLARE dias_para_vencer INT;
  
  IF NEW.fecha_vencimiento IS NOT NULL THEN
    SET dias_para_vencer = DATEDIFF(NEW.fecha_vencimiento, CURDATE());
    
    IF dias_para_vencer < 0 THEN
      SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'No se puede ingresar producto con fecha de vencimiento pasada';
    ELSEIF dias_para_vencer < 30 THEN
      INSERT INTO alertas_inventario (
        codigo_producto,
        codigo_tienda,
        tipo_alerta,
        mensaje,
        fecha_alerta
      ) VALUES (
        NEW.codigo_producto,
        NEW.codigo_tienda,
        'PROXIMO_VENCIMIENTO',
        CONCAT('Producto próximo a vencer en ', dias_para_vencer, ' días'),
        NOW()
      );
    END IF;
  END IF;
END //

DELIMITER ;
```

**Nota**: Requiere crear tabla `alertas_inventario`:
```sql
CREATE TABLE IF NOT EXISTS alertas_inventario (
  id_alerta INT AUTO_INCREMENT PRIMARY KEY,
  codigo_producto VARCHAR(45),
  codigo_tienda VARCHAR(45),
  tipo_alerta VARCHAR(50),
  mensaje TEXT,
  fecha_alerta DATETIME,
  estado VARCHAR(20) DEFAULT 'PENDIENTE',
  KEY FK_producto_alerta (codigo_producto),
  KEY FK_tienda_alerta (codigo_tienda)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;
```

**Descripción**:
- Valida fecha de vencimiento al ingresar productos
- Rechaza productos ya vencidos
- Genera alerta para productos próximos a vencer (< 30 días)
- Facilita gestión de inventario perecedero

---

## PARTE 3: PROCEDIMIENTOS ALMACENADOS (STORED PROCEDURES)

Los procedimientos automatizan procesos complejos.

### Procedimiento 1: **sp_procesar_venta_completa**
**Propósito**: Procesar una venta completa en una sola transacción

```sql
DELIMITER //

CREATE PROCEDURE sp_procesar_venta_completa(
  IN p_codigo_empleado VARCHAR(45),
  IN p_idcliente INT,
  IN p_fecha_venta DATE,
  IN p_productos JSON,
  OUT p_id_venta INT,
  OUT p_mensaje VARCHAR(500)
)
BEGIN
  DECLARE v_monto_total DECIMAL(10,2);
  DECLARE v_cantidad_items INT;
  DECLARE i INT DEFAULT 0;
  DECLARE v_codigo_producto VARCHAR(45);
  DECLARE v_cantidad INT;
  DECLARE v_precio_unitario DECIMAL(10,2);
  DECLARE v_subtotal DECIMAL(10,2);
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    SET p_mensaje = 'Error al procesar la venta. Transacción revertida.';
  END;
  
  START TRANSACTION;
  
  -- Validar empleado
  IF NOT EXISTS (SELECT 1 FROM empleados WHERE codigo_empleado = p_codigo_empleado) THEN
    SET p_mensaje = 'Empleado no encontrado';
    ROLLBACK;
    LEAVE;
  END IF;
  
  -- Inicializar variables
  SET v_monto_total = 0;
  SET v_cantidad_items = JSON_LENGTH(p_productos);
  
  -- Crear venta
  INSERT INTO ventas (fecha_venta, monto, codigo_empleado, fk_idcliente)
  VALUES (p_fecha_venta, 0, p_codigo_empleado, p_idcliente);
  
  SET p_id_venta = LAST_INSERT_ID();
  
  -- Procesar cada producto
  WHILE i < v_cantidad_items DO
    SET v_codigo_producto = JSON_EXTRACT(p_productos, CONCAT('$[', i, '].codigo_producto'));
    SET v_cantidad = JSON_EXTRACT(p_productos, CONCAT('$[', i, '].cantidad'));
    SET v_precio_unitario = JSON_EXTRACT(p_productos, CONCAT('$[', i, '].precio_unitario'));
    SET v_subtotal = v_cantidad * v_precio_unitario;
    
    -- Insertar detalle de venta
    INSERT INTO detalle_ventas (
      Productos_codigo,
      Ventas_idventa,
      precio_unitario,
      cantidad,
      subtotal
    ) VALUES (
      v_codigo_producto,
      p_id_venta,
      v_precio_unitario,
      v_cantidad,
      v_subtotal
    );
    
    SET v_monto_total = v_monto_total + v_subtotal;
    SET i = i + 1;
  END WHILE;
  
  -- Actualizar monto total en venta
  UPDATE ventas
  SET monto = v_monto_total
  WHERE idventa = p_id_venta;
  
  COMMIT;
  SET p_mensaje = 'Venta procesada exitosamente';
END //

DELIMITER ;
```

**Parámetros**:

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| p_codigo_empleado | IN VARCHAR | Código del empleado |
| p_idcliente | IN INT | ID del cliente (opcional) |
| p_fecha_venta | IN DATE | Fecha de la venta |
| p_productos | IN JSON | Array JSON con productos |
| p_id_venta | OUT INT | ID generado de venta |
| p_mensaje | OUT VARCHAR | Mensaje de resultado |

**Ejemplo de Uso**:
```sql
CALL sp_procesar_venta_completa(
  'EMP001',
  1,
  '2025-01-15',
  '[
    {"codigo_producto": "PROD001", "cantidad": 2, "precio_unitario": 100.00},
    {"codigo_producto": "PROD002", "cantidad": 1, "precio_unitario": 250.00}
  ]',
  @id_venta,
  @mensaje
);

SELECT @id_venta, @mensaje;
```

---

### Procedimiento 2: **sp_distribuir_compra_a_tiendas**
**Propósito**: Distribuir productos comprados entre múltiples tiendas

```sql
DELIMITER //

CREATE PROCEDURE sp_distribuir_compra_a_tiendas(
  IN p_id_detalle_compra INT,
  IN p_distribucion JSON,
  OUT p_mensaje VARCHAR(500)
)
BEGIN
  DECLARE v_cantidad_total INT;
  DECLARE v_cantidad_distribuida INT;
  DECLARE i INT DEFAULT 0;
  DECLARE v_codigo_tienda VARCHAR(45);
  DECLARE v_cantidad INT;
  DECLARE v_num_items INT;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    SET p_mensaje = 'Error en la distribución. Transacción revertida.';
  END;
  
  START TRANSACTION;
  
  -- Obtener cantidad total de la compra
  SELECT cantidad INTO v_cantidad_total
  FROM detalle_compras
  WHERE id_detalle_compra = p_id_detalle_compra;
  
  IF v_cantidad_total IS NULL THEN
    SET p_mensaje = 'Detalle de compra no encontrado';
    ROLLBACK;
    LEAVE;
  END IF;
  
  SET v_cantidad_distribuida = 0;
  SET v_num_items = JSON_LENGTH(p_distribucion);
  
  -- Procesar cada distribución
  WHILE i < v_num_items DO
    SET v_codigo_tienda = JSON_EXTRACT(p_distribucion, CONCAT('$[', i, '].codigo_tienda'));
    SET v_cantidad = JSON_EXTRACT(p_distribucion, CONCAT('$[', i, '].cantidad'));
    
    INSERT INTO distribucion_compras (
      cantidad,
      codigo_tienda,
      fk_id_detalle_compra
    ) VALUES (
      v_cantidad,
      v_codigo_tienda,
      p_id_detalle_compra
    );
    
    SET v_cantidad_distribuida = v_cantidad_distribuida + v_cantidad;
    SET i = i + 1;
  END WHILE;
  
  -- Validar que se distribuyó correctamente
  IF v_cantidad_distribuida != v_cantidad_total THEN
    SET p_mensaje = CONCAT('Advertencia: se distribuyeron ', v_cantidad_distribuida, 
                           ' de ', v_cantidad_total, ' unidades');
  ELSE
    SET p_mensaje = 'Distribución completada exitosamente';
  END IF;
  
  COMMIT;
END //

DELIMITER ;
```

**Parámetros**:

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| p_id_detalle_compra | IN INT | ID del detalle de compra |
| p_distribucion | IN JSON | Array JSON con tiendas y cantidades |
| p_mensaje | OUT VARCHAR | Mensaje de resultado |

**Ejemplo de Uso**:
```sql
CALL sp_distribuir_compra_a_tiendas(
  5,
  '[
    {"codigo_tienda": "TI001", "cantidad": 50},
    {"codigo_tienda": "TI002", "cantidad": 30},
    {"codigo_tienda": "TI003", "cantidad": 20}
  ]',
  @mensaje
);

SELECT @mensaje;
```

---

### Procedimiento 3: **sp_cambiar_asignacion_empleado**
**Propósito**: Cambiar la asignación de un empleado a otra tienda

```sql
DELIMITER //

CREATE PROCEDURE sp_cambiar_asignacion_empleado(
  IN p_codigo_empleado VARCHAR(45),
  IN p_codigo_tienda_nueva VARCHAR(45),
  IN p_fecha_cambio DATE,
  OUT p_mensaje VARCHAR(500)
)
BEGIN
  DECLARE v_codigo_tienda_anterior VARCHAR(45);
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    SET p_mensaje = 'Error al cambiar asignación. Transacción revertida.';
  END;
  
  START TRANSACTION;
  
  -- Validar empleado
  IF NOT EXISTS (SELECT 1 FROM empleados WHERE codigo_empleado = p_codigo_empleado) THEN
    SET p_mensaje = 'Empleado no encontrado';
    ROLLBACK;
    LEAVE;
  END IF;
  
  -- Validar tienda
  IF NOT EXISTS (SELECT 1 FROM tiendas WHERE codigo_tienda = p_codigo_tienda_nueva) THEN
    SET p_mensaje = 'Tienda destino no encontrada';
    ROLLBACK;
    LEAVE;
  END IF;
  
  -- Obtener tienda anterior
  SELECT codigo_tienda INTO v_codigo_tienda_anterior
  FROM asignaciones
  WHERE codigo_empleado = p_codigo_empleado
  AND fecha_culminacion IS NULL;
  
  IF v_codigo_tienda_anterior IS NOT NULL THEN
    -- Cerrar asignación anterior
    UPDATE asignaciones
    SET fecha_culminacion = p_fecha_cambio
    WHERE codigo_empleado = p_codigo_empleado
    AND fecha_culminacion IS NULL;
  END IF;
  
  -- Crear nueva asignación
  INSERT INTO asignaciones (
    codigo_tienda,
    codigo_empleado,
    fecha_ingreso,
    fecha_culminacion
  ) VALUES (
    p_codigo_tienda_nueva,
    p_codigo_empleado,
    p_fecha_cambio,
    NULL
  );
  
  COMMIT;
  SET p_mensaje = 'Asignación actualizada exitosamente';
END //

DELIMITER ;
```

**Parámetros**:

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| p_codigo_empleado | IN VARCHAR | Código del empleado |
| p_codigo_tienda_nueva | IN VARCHAR | Código de nueva tienda |
| p_fecha_cambio | IN DATE | Fecha del cambio |
| p_mensaje | OUT VARCHAR | Mensaje de resultado |

---

### Procedimiento 4: **sp_generar_reporte_ventas**
**Propósito**: Generar reporte consolidado de ventas por período

```sql
DELIMITER //

CREATE PROCEDURE sp_generar_reporte_ventas(
  IN p_fecha_inicio DATE,
  IN p_fecha_fin DATE
)
BEGIN
  SELECT 
    v.fecha_venta,
    e.codigo_empleado,
    CONCAT(p.nombres, ' ', p.apellido_paterno) AS vendedor,
    t.nombre AS tienda,
    COUNT(v.idventa) AS cantidad_transacciones,
    SUM(v.monto) AS total_vendido,
    AVG(v.monto) AS promedio_venta,
    COUNT(DISTINCT cl.idClientes) AS clientes_atendidos
  FROM ventas v
  INNER JOIN empleados e ON v.codigo_empleado = e.codigo_empleado
  INNER JOIN persona p ON e.fk_idpersona = p.id_persona
  INNER JOIN asignaciones a ON e.codigo_empleado = a.codigo_empleado
    AND v.fecha_venta BETWEEN a.fecha_ingreso 
    AND COALESCE(a.fecha_culminacion, CURDATE())
  INNER JOIN tiendas t ON a.codigo_tienda = t.codigo_tienda
  LEFT JOIN clientes cl ON v.fk_idcliente = cl.idClientes
  WHERE v.fecha_venta BETWEEN p_fecha_inicio AND p_fecha_fin
  GROUP BY DATE(v.fecha_venta), e.codigo_empleado, t.codigo_tienda
  ORDER BY v.fecha_venta DESC, total_vendido DESC;
END //

DELIMITER ;
```

**Parámetros**:

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| p_fecha_inicio | IN DATE | Fecha inicial del reporte |
| p_fecha_fin | IN DATE | Fecha final del reporte |

**Ejemplo de Uso**:
```sql
CALL sp_generar_reporte_ventas('2025-01-01', '2025-01-31');
```

---

### Procedimiento 5: **sp_liquidar_pago_venta**
**Propósito**: Registrar pago de una venta con método específico

```sql
DELIMITER //

CREATE PROCEDURE sp_liquidar_pago_venta(
  IN p_idventa INT,
  IN p_monto_pagado DECIMAL(10,2),
  IN p_id_metodo INT,
  OUT p_mensaje VARCHAR(500),
  OUT p_vuelto DECIMAL(10,2)
)
BEGIN
  DECLARE v_monto_venta DECIMAL(10,2);
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    SET p_mensaje = 'Error al procesar pago';
  END;
  
  START TRANSACTION;
  
  -- Obtener monto de la venta
  SELECT monto INTO v_monto_venta
  FROM ventas
  WHERE idventa = p_idventa;
  
  IF v_monto_venta IS NULL THEN
    SET p_mensaje = 'Venta no encontrada';
    ROLLBACK;
    LEAVE;
  END IF;
  
  -- Validar método de pago
  IF NOT EXISTS (SELECT 1 FROM metodos_pago WHERE id_metodo = p_id_metodo) THEN
    SET p_mensaje = 'Método de pago inválido';
    ROLLBACK;
    LEAVE;
  END IF;
  
  -- Registrar pago
  INSERT INTO pagos_ventas (
    monto_pagado,
    fk_idventa,
    fk_id_metodo
  ) VALUES (
    p_monto_pagado,
    p_idventa,
    p_id_metodo
  );
  
  -- Calcular vuelto
  SET p_vuelto = p_monto_pagado - v_monto_venta;
  
  COMMIT;
  
  IF p_vuelto >= 0 THEN
    SET p_mensaje = CONCAT('Pago procesado. Vuelto: ', p_vuelto);
  ELSE
    SET p_mensaje = CONCAT('Falta pagar: ', ABS(p_vuelto));
  END IF;
END //

DELIMITER ;
```

**Parámetros**:

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| p_idventa | IN INT | ID de la venta |
| p_monto_pagado | IN DECIMAL | Monto pagado |
| p_id_metodo | IN INT | ID del método de pago |
| p_mensaje | OUT VARCHAR | Mensaje de resultado |
| p_vuelto | OUT DECIMAL | Vuelto calculado |

**Ejemplo de Uso**:
```sql
CALL sp_liquidar_pago_venta(
  1,
  1050.00,
  1,
  @mensaje,
  @vuelto
);

SELECT @mensaje, @vuelto;
```

---

## PARTE 4: FUNCIONES PERSONALIZADAS

Las funciones retornan un valor y pueden usarse en consultas.

### Función 1: **fn_calcular_antiguedad_empleado**
**Propósito**: Calcular años de antiguedad de un empleado

```sql
DELIMITER //

CREATE FUNCTION fn_calcular_antiguedad_empleado(p_codigo_empleado VARCHAR(45))
RETURNS INT
READS SQL DATA
BEGIN
  DECLARE v_anos_antiguedad INT;
  
  SELECT YEAR(CURDATE()) - YEAR(fecha_registro)
  INTO v_anos_antiguedad
  FROM empleados
  WHERE codigo_empleado = p_codigo_empleado;
  
  RETURN COALESCE(v_anos_antiguedad, 0);
END //

DELIMITER ;
```

**Descripción**: Retorna el número de años de antigüedad desde que fue registrado el empleado

**Ejemplo de Uso**:
```sql
SELECT 
  codigo_empleado,
  fn_calcular_antiguedad_empleado(codigo_empleado) AS anos_antiguedad
FROM empleados
WHERE fn_calcular_antiguedad_empleado(codigo_empleado) >= 2;
```

---

### Función 2: **fn_obtener_stock_producto_tienda**
**Propósito**: Obtener el stock de un producto en una tienda específica

```sql
DELIMITER //

CREATE FUNCTION fn_obtener_stock_producto_tienda(
  p_codigo_producto VARCHAR(45),
  p_codigo_tienda VARCHAR(45)
)
RETURNS INT
READS SQL DATA
BEGIN
  DECLARE v_stock INT;
  
  SELECT COALESCE(SUM(stock_disponible), 0)
  INTO v_stock
  FROM inventarios
  WHERE codigo_producto = p_codigo_producto
  AND codigo_tienda = p_codigo_tienda;
  
  RETURN v_stock;
END //

DELIMITER ;
```

**Descripción**: Retorna la cantidad de stock disponible para un producto en una tienda

**Ejemplo de Uso**:
```sql
SELECT 
  codigo_producto,
  nombre,
  fn_obtener_stock_producto_tienda(codigo_producto, 'TI001') AS stock_tienda_1
FROM productos
WHERE fn_obtener_stock_producto_tienda(codigo_producto, 'TI001') < 10;
```

---

### Función 3: **fn_calcular_comision_empleado**
**Propósito**: Calcular comisión de un empleado según sus ventas

```sql
DELIMITER //

CREATE FUNCTION fn_calcular_comision_empleado(
  p_codigo_empleado VARCHAR(45),
  p_fecha_inicio DATE,
  p_fecha_fin DATE
)
RETURNS DECIMAL(10,2)
READS SQL DATA
BEGIN
  DECLARE v_total_ventas DECIMAL(10,2);
  DECLARE v_comision DECIMAL(10,2);
  
  -- Obtener total de ventas
  SELECT COALESCE(SUM(monto), 0)
  INTO v_total_ventas
  FROM ventas
  WHERE codigo_empleado = p_codigo_empleado
  AND fecha_venta BETWEEN p_fecha_inicio AND p_fecha_fin;
  
  -- Calcular comisión: 5% sobre ventas
  SET v_comision = v_total_ventas * 0.05;
  
  RETURN v_comision;
END //

DELIMITER ;
```

**Descripción**: Calcula comisión del 5% sobre las ventas en un período específico

**Ejemplo de Uso**:
```sql
SELECT 
  codigo_empleado,
  SUM(v.monto) AS total_ventas,
  fn_calcular_comision_empleado(codigo_empleado, '2025-01-01', '2025-01-31') AS comision
FROM ventas v
WHERE MONTH(fecha_venta) = 1
GROUP BY codigo_empleado;
```

---

### Función 4: **fn_validar_documento_unico**
**Propósito**: Validar si un documento DNI/RUC es único

```sql
DELIMITER //

CREATE FUNCTION fn_validar_documento_unico(p_dni_otro VARCHAR(11))
RETURNS BOOLEAN
READS SQL DATA
BEGIN
  DECLARE v_existe INT;
  
  SELECT COUNT(*)
  INTO v_existe
  FROM persona
  WHERE dni_otro = p_dni_otro;
  
  IF v_existe > 0 THEN
    RETURN FALSE;
  ELSE
    RETURN TRUE;
  END IF;
END //

DELIMITER ;
```

**Descripción**: Retorna TRUE si el documento es único, FALSE si ya existe

**Ejemplo de Uso**:
```sql
SELECT fn_validar_documento_unico('12345678') AS es_unico;

-- Usar en INSERT para validar
INSERT INTO persona (
  fk_identificacion,
  dni_otro,
  apellido_paterno,
  apellido_materno,
  nombres,
  numero
) SELECT 1, '12345678', 'Pérez', 'García', 'Juan', '987654321'
WHERE fn_validar_documento_unico('12345678');
```

---

### Función 5: **fn_dias_para_vencimiento**
**Propósito**: Obtener días faltantes para vencimiento de producto

```sql
DELIMITER //

CREATE FUNCTION fn_dias_para_vencimiento(
  p_codigo_producto VARCHAR(45),
  p_codigo_tienda VARCHAR(45)
)
RETURNS INT
READS SQL DATA
BEGIN
  DECLARE v_dias INT;
  
  SELECT DATEDIFF(fecha_vencimiento, CURDATE())
  INTO v_dias
  FROM inventarios
  WHERE codigo_producto = p_codigo_producto
  AND codigo_tienda = p_codigo_tienda
  LIMIT 1;
  
  RETURN COALESCE(v_dias, 999);
END //

DELIMITER ;
```

**Descripción**: Retorna días faltantes para vencimiento (999 si sin fecha de vencimiento)

**Ejemplo de Uso**:
```sql
SELECT 
  codigo_tienda,
  codigo_producto,
  stock_disponible,
  fn_dias_para_vencimiento(codigo_producto, codigo_tienda) AS dias_para_vencer
FROM inventarios
WHERE fn_dias_para_vencimiento(codigo_producto, codigo_tienda) BETWEEN 1 AND 30
ORDER BY fn_dias_para_vencimiento(codigo_producto, codigo_tienda);
```

---

## RESUMEN DE COMPONENTES DML

| Componente | Cantidad | Propósito |
|-----------|----------|-----------|
| **Vistas** | 5 | Consultas simplificadas y reportes |
| **Triggers** | 5 | Automatización de procesos |
| **Procedimientos** | 5 | Operaciones complejas transaccionales |
| **Funciones** | 5 | Cálculos y validaciones reutilizables |
| **TOTAL** | 20 | Componentes DML para la BD |

---

## NOTAS DE IMPLEMENTACIÓN

### Consideraciones importantes:

1. **Transacciones**: Los procedimientos incluyen manejo de transacciones con ROLLBACK
2. **Manejo de Errores**: Se utiliza EXIT HANDLER para capturar excepciones
3. **JSON Support**: MySQL 8.0+ soporta JSON nativamente
4. **Triggers**: Automatizan auditoría, validaciones e integridad de datos
5. **Vistas**: Facilitan consultas complejas sin duplicar lógica

### Permisos recomendados:

```sql
-- Para crear vistas
GRANT CREATE VIEW ON peruretail.* TO 'usuario'@'localhost';

-- Para crear triggers
GRANT TRIGGER ON peruretail.* TO 'usuario'@'localhost';

-- Para crear procedimientos
GRANT CREATE ROUTINE ON peruretail.* TO 'usuario'@'localhost';
```

### Orden de creación recomendado:

1. Crear tablas base (si no existen)
2. Crear tablas auxiliares (alertas, auditoría)
3. Crear funciones
4. Crear procedimientos
5. Crear vistas
6. Crear triggers (últimos para evitar dependencias)

---

## EJEMPLOS DE CONSULTAS COMBINADAS

### Ejemplo 1: Consultar ventas con análisis completo
```sql
SELECT 
  v.idventa,
  vw.nombre_completo,
  vic.nombre_completo AS cliente,
  vr.nombre_region,
  SUM(dv.cantidad) AS total_items,
  SUM(dv.subtotal) AS monto_venta
FROM ventas v
INNER JOIN vw_resumen_ventas_por_empleado vw 
  ON v.codigo_empleado = vw.codigo_empleado
LEFT JOIN vw_clientes_con_historial_compras vic 
  ON v.fk_idcliente = vic.idClientes
LEFT JOIN vw_rendimiento_tiendas vr 
  ON a.codigo_tienda = vr.codigo_tienda
INNER JOIN detalle_ventas dv ON v.idventa = dv.Ventas_idventa
GROUP BY v.idventa;
```

### Ejemplo 2: Análisis de inventario crítico
```sql
SELECT 
  vit.nombre_tienda,
  vit.nombre_producto,
  vit.stock_disponible,
  vit.estado_stock,
  fn_dias_para_vencimiento(vit.codigo_producto, vit.codigo_tienda) AS dias_vencimiento
FROM vw_inventario_por_tienda vit
WHERE vit.stock_disponible = 0
  OR fn_dias_para_vencimiento(vit.codigo_producto, vit.codigo_tienda) < 15
ORDER BY dias_vencimiento ASC;
```

---

**Documento Completo de Componentes DML**  
*Base de Datos: peruretail*  
*Última actualización: 2025-01-23*

