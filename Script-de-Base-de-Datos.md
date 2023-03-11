CREATE DATABASE Dulceria;

USE Dulceria;

CREATE TABLE Clientes
(
Id INT PRIMARY KEY, 
Nombre VARCHAR(100),
Apellido VARCHAR(100),
Celular VARCHAR(20),
Identificacion VARCHAR(50),
CorreoElectronico VARCHAR(200)
);


CREATE TABLE Mensajes
(
Id INT PRIMARY KEY,
Encabezado VARCHAR(150),
Cuerpo VARCHAR(200),
Fecha DATETIME
);

CREATE TABLE Pedido
(
Id INT PRIMARY KEY,
Factura VARCHAR(50),
Fecha DATETIME,
Proveedor VARCHAR(150)
);

# CREATE TABLE Producto
(
Id INT PRIMARY KEY,
Nombre VARCHAR(150),
Referencia VARCHAR(150),
Costo DECIMAL,
Cantidad INT
);


CREATE TABLE TipoProducto
(
Id INT PRIMARY KEY,
Marca VARCHAR(150),
Nombre VARCHAR(150)
);

SELECT *FROM TipoProducto;