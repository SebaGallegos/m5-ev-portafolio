# Evaluación de portafolio del módulo 5

## 1. Distinguir las características, rol y elementos fundamentales de una base de datos relacional para la gestión de la información en una organización

En este proyecto se implementó una base de datos PostgreSQL para gestionar el inventario y transacciones de una empresa. La base de datos se diseñó siguiendo las características fundamentales de las bases de datos relacionales:

1. **Estructura tabular**: Los datos se organizan en tablas (productos, empresas, transacciones)
2. **Integridad referencial**: Mediante claves foráneas que mantienen la consistencia entre tablas relacionadas
3. **Normalización**: Se aplicaron las formas normales 1FN, 2FN y 3FN para eliminar redundancia
4. **Atomicidad de datos**: Cada campo contiene valores indivisibles y específicos
5. **Consistencia transaccional**: Se utilizaron constraints, triggers y transacciones

**Componentes básicos implementados:**

#### Tablas - Estructuras que organizan los datos
```sql
-- Tabla productos
CREATE TABLE IF NOT EXISTS productos (
     id SERIAL PRIMARY KEY,
     nombre VARCHAR(100) NOT NULL,
     descripcion VARCHAR(250) NOT NULL,
     precio NUMERIC(6,2) NOT NULL,
     cant_inventario INTEGER NOT NULL
);

-- Tabla empresas (clientes y proveedores)
CREATE TABLE IF NOT EXISTS empresas(
     id SERIAL PRIMARY KEY,
     nombre VARCHAR(100) NOT NULL,
     telefono VARCHAR(15) NOT NULL,
     direccion VARCHAR(100) NOT NULL,
     email VARCHAR(50) NOT NULL UNIQUE,
     tipo tipo_empresa NOT NULL
);
```

#### Registros - Instancias específicas de datos
```sql
-- Registros en la tabla productos
INSERT INTO productos (nombre, descripcion, precio, cant_inventario) VALUES
('Laptop', 'Laptop de última generación', 1200.00, 10),
('Mouse', 'Mouse óptico inalámbrico', 25.50, 5),
('Teclado', 'Teclado mecánico', 75.00, 30);
```

#### Campos - Atributos de las entidades
- En productos: `id`, `nombre`, `descripcion`, `precio`, `cant_inventario`
- En empresas: `id`, `nombre`, `telefono`, `direccion`, `email`, `tipo`

#### Claves Primarias - Identificadores únicos
```sql
id SERIAL PRIMARY KEY
```

#### Claves Foráneas - Referencias entre tablas con la clausula CONSTRAINT
```sql
-- En tabla transacciones
CONSTRAINT fk_empresa FOREIGN KEY (id_empresa) REFERENCES empresas(id) ON DELETE CASCADE

-- En tabla transacciones_productos
CONSTRAINT fk_producto FOREIGN KEY (id_producto) REFERENCES productos(id) ON DELETE CASCADE,
CONSTRAINT fk_transaccion FOREIGN KEY (id_transaccion) REFERENCES transacciones(id) ON DELETE CASCADE
```

**Ejemplo:** La tabla `empresas` se relaciona con `transacciones` mediante la clave foránea `id_empresa`, permitiendo saber qué empresa (cliente o proveedor) participó en cada transacción específica, cumpliendo con el ejemplo de crear una tabla de clientes y otra de pedidos relacionándolas por clave foránea.

---

## 2. Utilizar Lenguaje Estructurado de Consultas (SQL) para la obtención de información que satisface los requerimientos planteados a partir de un modelo de datos dado

Se desarrollaron consultas SQL utilizando diversas cláusulas (SELECT, WHERE, JOIN) para obtener información específica que satisface los requerimientos a partir del modelo de datos implementado.

### ¿Cómo se desarrollaron las consultas SQL?

#### Consultas básicas con SELECT y WHERE

**1. Recuperar todos los productos disponibles en el inventario:**
```sql
SELECT * FROM productos;
```

**2. Consultar todas las transacciones realizadas en una fecha específica:**
```sql
SELECT * FROM transacciones
WHERE DATE(fecha) = '2025-09-08';
```

#### Consultas con JOIN para relacionar tablas

**3. Recuperar todos los proveedores que suministran productos específicos:**
```sql
SELECT DISTINCT e.*
FROM empresas e
JOIN transacciones t ON e.id = t.id_empresa
JOIN transacciones_productos tp ON t.id = tp.id_transaccion
WHERE e.tipo = 'proveedor' AND tp.id_producto = 1;
```

**4. Recuperar el producto, proveedor, fecha y cantidad de todas las compras realizadas:**
```sql
SELECT 
  p.nombre AS producto,
  e.nombre AS proveedor,
  t.fecha,
  tp.cantidad
FROM transacciones_productos tp
JOIN productos p ON tp.id_producto = p.id
JOIN transacciones t ON tp.id_transaccion = t.id
JOIN empresas e ON t.id_empresa = e.id
WHERE t.tipo = 'compra';
```

#### Consultas con funciones agregadas

**5. Calcular el valor total de las compras realizadas:**
```sql
SELECT SUM(tp.cantidad * p.precio) AS valor_total_compras
FROM transacciones_productos tp
JOIN transacciones t ON tp.id_transaccion = t.id
JOIN productos p ON tp.id_producto = p.id
WHERE t.tipo = 'compra';
```

**6. Consulta que recupera el total de ventas de un producto durante el mes anterior:**
```sql
SELECT p.nombre, SUM(tp.cantidad) AS total_vendido
FROM transacciones_productos tp
JOIN transacciones t ON tp.id_transaccion = t.id
JOIN productos p ON tp.id_producto = p.id
WHERE t.tipo = 'venta'
   AND t.fecha >= date_trunc('month', CURRENT_DATE) - INTERVAL '1 month'
   AND t.fecha < date_trunc('month', CURRENT_DATE)
GROUP BY p.nombre;
```

---

## 3. Utilizar lenguaje de manipulación de datos (DML) para la modificación de los datos existentes en una base de datos dando solución a un problema planteado

Se implementaron consultas de inserción (INSERT), actualización (UPDATE) y eliminación (DELETE) para modificar los datos dentro de las tablas, dando solución a problemas específicos del negocio como actualización automática de inventario y gestión de productos.

### ¿Cómo se implementaron las consultas DML?

#### INSERT - Inserción de datos

**1. Insertar nuevos productos en el inventario:**
```sql
INSERT INTO productos (nombre, descripcion, precio, cant_inventario) VALUES
('Laptop', 'Laptop de última generación', 1200.00, 10),
('Mouse', 'Mouse óptico inalámbrico', 25.50, 5),
('Teclado', 'Teclado mecánico', 75.00, 30);
```

**2. Registrar transacciones comerciales:**
```sql
-- Crear nueva transacción de compra
INSERT INTO transacciones (tipo, id_empresa) VALUES ('compra', 1);

-- Registrar productos en la transacción
INSERT INTO transacciones_productos (cantidad, id_producto, id_transaccion) VALUES (20, 1, 1);
```

#### UPDATE - Actualización automática de datos

Problema planteado: Mantener actualizado el inventario automáticamente cuando se realizan compras o ventas.

Solución implementada:
```sql
-- Función que actualiza inventario automáticamente
CREATE OR REPLACE FUNCTION actualizar_inventario()
RETURNS TRIGGER AS $$
DECLARE
    tipo_transaccion VARCHAR(20);
BEGIN
    PERFORM * FROM productos WHERE id = NEW.id_producto FOR UPDATE;
    SELECT tipo INTO tipo_transaccion FROM transacciones WHERE id = NEW.id_transaccion;
    
    IF tipo_transaccion = 'compra' THEN
        UPDATE productos SET cant_inventario = cant_inventario + NEW.cantidad WHERE id = NEW.id_producto;
    ELSIF tipo_transaccion = 'venta' THEN
        UPDATE productos SET cant_inventario = cant_inventario - NEW.cantidad WHERE id = NEW.id_producto;
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

#### DELETE - Eliminación condicional de datos

Problema planteado: Eliminar productos que no tienen stock disponible.

Solución implementada:
```sql
-- Función que elimina productos con inventario 0
CREATE OR REPLACE FUNCTION eliminar_producto()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.cant_inventario = 0 THEN
        DELETE FROM productos WHERE id = NEW.id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### ¿Por qué esta implementación DML es efectiva?

La implementación DML es efectiva por ejemplo en los siguientes casos de uso:

**1. Transacción de compra exitosa:**
```sql
BEGIN;
INSERT INTO transacciones (tipo, id_empresa) VALUES ('compra', 1);
INSERT INTO transacciones_productos (cantidad, id_producto, id_transaccion) VALUES (20, 1, 1);
-- El trigger actualiza automáticamente el inventario
COMMIT;
```

**2. Transacción fallida por inventario insuficiente:**
```sql
BEGIN;
INSERT INTO transacciones (tipo, id_empresa) VALUES ('venta', 2);
INSERT INTO transacciones_productos (cantidad, id_producto, id_transaccion) VALUES (35, 3, 3);
-- Esto fallará por constraint, se ejecuta ROLLBACK
ROLLBACK;
```

---

## 4. Implementar estructuras de datos relacionales utilizando lenguaje de definición de datos (DDL) a partir de un modelo de datos para la creación y mantención de las definiciones de los objetos de una base de datos

Se utilizó el lenguaje DDL (Data Definition Language) para crear, modificar y definir todos los objetos de la base de datos, implementando una estructura relacional completa a partir del modelo de datos diseñado.

### ¿Cómo se implementó el DDL?

#### CREATE DATABASE - Creación de la base de datos
```sql
CREATE DATABASE evaluacion_m5;
\c evaluacion_m5;
```

#### CREATE TYPE - Definición de tipos personalizados
```sql
CREATE TYPE tipo_empresa AS ENUM ('cliente', 'proveedor');
```

#### CREATE TABLE - Creación de tablas con constraints

**1. Tabla productos con validaciones de negocio:**
```sql
CREATE TABLE IF NOT EXISTS productos (
     id SERIAL PRIMARY KEY,
     nombre VARCHAR(100) NOT NULL,
     descripcion VARCHAR(250) NOT NULL,
     precio NUMERIC(6,2) NOT NULL,
     cant_inventario INTEGER NOT NULL,

     CONSTRAINT chk_precio_negativo CHECK (precio > 0),
     CONSTRAINT chk_cant_inventario CHECK (cant_inventario >= 0)
);
```

**2. Tabla transacciones con claves foráneas:**
```sql
CREATE TABLE IF NOT EXISTS transacciones(
     id SERIAL PRIMARY KEY,
     tipo VARCHAR(20) NOT NULL,
     fecha TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
     id_empresa INTEGER NOT NULL,

     CONSTRAINT fk_empresa FOREIGN KEY (id_empresa) REFERENCES empresas(id) ON DELETE CASCADE
);
```

**3. Tabla intermedia para relación M:N:**
```sql
CREATE TABLE IF NOT EXISTS transacciones_productos(
     id SERIAL PRIMARY KEY,
     cantidad INTEGER NOT NULL,
     id_producto INTEGER NOT NULL,
     id_transaccion INTEGER NOT NULL,

     CONSTRAINT chk_cantidad CHECK (cantidad > 0),
     CONSTRAINT fk_producto FOREIGN KEY (id_producto) REFERENCES productos(id) ON DELETE CASCADE,
     CONSTRAINT fk_transaccion FOREIGN KEY (id_transaccion) REFERENCES transacciones(id) ON DELETE CASCADE
);
```

#### CREATE FUNCTION - Definición de funciones PL/pgSQL
```sql
CREATE OR REPLACE FUNCTION actualizar_inventario()
RETURNS TRIGGER AS $$
DECLARE
    tipo_transaccion VARCHAR(20);
BEGIN
    PERFORM * FROM productos WHERE id = NEW.id_producto FOR UPDATE;
    SELECT tipo INTO tipo_transaccion FROM transacciones WHERE id = NEW.id_transaccion;
    IF tipo_transaccion = 'compra' THEN
        UPDATE productos SET cant_inventario = cant_inventario + NEW.cantidad WHERE id = NEW.id_producto;
    ELSIF tipo_transaccion = 'venta' THEN
        UPDATE productos SET cant_inventario = cant_inventario - NEW.cantidad WHERE id = NEW.id_producto;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

#### CREATE TRIGGER - Automatización de procesos
```sql
DROP TRIGGER IF EXISTS tr_actualizar_inventario ON transacciones_productos;

CREATE TRIGGER tr_actualizar_inventario
AFTER INSERT ON transacciones_productos
FOR EACH ROW
EXECUTE FUNCTION actualizar_inventario();
```

---

## 5. Elaborar un modelo de datos de acuerdo a los estándares de modelamiento para resolver un problema de baja complejidad

Se creó un modelo de datos completo para resolver el problema de gestión de inventario y transacciones en una empresa de ventas, incluyendo un diagrama entidad-relación (ER) y su posterior implementación normalizada.

### ¿Cómo se elaboró el modelo de datos?

#### Modelo Entidad-Relación (ER)

![Diagrama ER](assets/img/mer.jpg)

Entidades identificadas:
1. **Productos**: Artículos que maneja la empresa
2. **Empresas**: Clientes y proveedores
3. **Transacciones**: Operaciones de compra y venta

Atributos por entidad:
```
PRODUCTOS: id, nombre, descripción, precio, cantidad_inventario
EMPRESAS: id, nombre, dirección, teléfono, email, tipo
TRANSACCIONES: id, tipo, fecha, id_empresa
```

Relaciones identificadas:
- **"Realizan"**: Empresas - Transacciones (1:N)
- **"Contienen"**: Transacciones - Productos (M:N)

#### Aplicación de la normalización

Primera Forma Normal (1FN): Todos los atributos contienen valores atómicos, no hay grupos repetitivos

Segunda Forma Normal (2FN): Se creó tabla intermedia para eliminar dependencias parciales
```sql
CREATE TABLE transacciones_productos(
     id SERIAL PRIMARY KEY,
     cantidad INTEGER NOT NULL,
     id_producto INTEGER NOT NULL,
     id_transaccion INTEGER NOT NULL
);
```

Tercera Forma Normal (3FN): No existen dependencias transitivas, cada atributo no clave depende directamente de la clave primaria

#### **Modelo Relacional Normalizado**

![Diagrama ER](assets/img/mr.jpg)