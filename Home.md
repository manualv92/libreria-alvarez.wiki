Welcome to the libreria-alvarez wiki!

Inserts de datos paramétricos(Primero correr el programa para que cree las tablas automaticamente y luego correr los siguientes scripts):

/**************INSERTS****************/
INSERT INTO tipo_documento(id, descripcion) 
    VALUES(1, 'DNI')
GO

INSERT INTO tipo_persona(id, descripcion) 
    VALUES(1, 'Fisica')
GO
INSERT INTO tipo_persona(id, descripcion) 
    VALUES(2, 'Juridica')
GO

insert into tipo_producto values (1,"Librería")

insert into tipo_producto values (2,"Juguetería")

insert into rol values(1,"Administrador")
GO
insert into rol values(2,"Vendedor")
GO

INSERT INTO cliente(apellido, domicilio, email, habilitado, nombre, nro_cuit, nro_documento) 
    VALUES('', '', '', 1, 'Consumidor Final', 11111111113, 0)
GO