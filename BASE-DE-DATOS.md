```sql 
use Academia;

-- Crear la tabla "Colaborador"
CREATE TABLE Colaborador (
    ColaboradorID INT IDENTITY(1,1) PRIMARY KEY,
    Nombre NVARCHAR(50),
    Edad INT,
    Correo NVARCHAR(100),
    Cedula NVARCHAR(20)
);

USE Academia;
GO

-- Insertar un nuevo colaborador
INSERT INTO Colaborador (Nombre, Edad, Correo, Cedula)
VALUES ('Juan Pérez', 28, 'juan.perez01@academiaone.com', '4011609962078U');
select * from Colaborador

-- Crear procedimiento almacenado para agregar un colaborador
create PROCEDURE AgregarColaborador
    @Nombre NVARCHAR(50),
    @Edad INT,
    @Correo NVARCHAR(100),
    @Cedula NVARCHAR(20)
AS
BEGIN
    BEGIN TRY
        -- Validar que no exista una cédula igual en la base de datos
        IF NOT EXISTS (SELECT 1 FROM Colaborador WHERE Cedula = @Cedula)
        BEGIN
            INSERT INTO Colaborador (Nombre, Edad, Correo, Cedula)
            VALUES (@Nombre, @Edad, @Correo, @Cedula);
        END
        ELSE
        BEGIN
            -- Cédula duplicada, lanzar una excepción
            THROW 51000, 'La cédula ya existe en la base de datos.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción como desees (puedes registrarla, enviar un mensaje, etc.)
        PRINT ERROR_MESSAGE();
    END CATCH
END;


USE Academia;
GO

-- Llamar al procedimiento almacenado AgregarColaborador
EXEC AgregarColaborador
    @Nombre = 'María García',
    @Edad = 25,
    @Correo = 'maria@example.com',
    @Cedula = '9876543210';

USE Academia;
GO

-- Crear procedimiento almacenado para editar un colaborador
CREATE PROCEDURE EditarColaborador
    @ColaboradorID INT,
    @Nombre NVARCHAR(50),
    @Edad INT,
    @Correo NVARCHAR(100),
    @Cedula NVARCHAR(20)
AS
BEGIN
    -- Validar que el ColaboradorID exista en la tabla
    IF EXISTS (SELECT 1 FROM Colaborador WHERE ColaboradorID = @ColaboradorID)
    BEGIN
        -- Validar que no exista una cédula igual en otro colaborador
        IF NOT EXISTS (SELECT 1 FROM Colaborador WHERE Cedula = @Cedula AND ColaboradorID != @ColaboradorID)
        BEGIN
            UPDATE Colaborador
            SET Nombre = @Nombre, Edad = @Edad, Correo = @Correo, Cedula = @Cedula
            WHERE ColaboradorID = @ColaboradorID;
        END
        ELSE
        BEGIN

            THROW 51001, 'La cédula ya está registrada en otro colaborador.', 1;
        END
    END
    ELSE
    BEGIN

        THROW 51002, 'El colaborador no existe en la tabla.', 1;
    END
END;


-- Llamar al procedimiento almacenado EditarColaborador
EXEC EditarColaborador
    @ColaboradorID = 1, -- Reemplaza con el ID del colaborador que deseas editar
    @Nombre = 'Mario Hernandez',
    @Edad = 35,
    @Correo = 'mario.hernandez@academiaone.com',
    @Cedula = '0012306972065E'; -- Nueva cédula
USE Academia;
GO

-- Crear una tabla llamada "Docente"
CREATE TABLE Docente (
    DocenteID INT IDENTITY(1,1) PRIMARY KEY,
    Nombre NVARCHAR(50),
    Edad INT,
    Celular NVARCHAR(15),
    Correo NVARCHAR(100),
    Direccion NVARCHAR(255),
    Cedula NVARCHAR(20)
);

-- Crear procedimiento almacenado para agregar un docente
CREATE PROCEDURE AgregarDocente
    @Nombre NVARCHAR(50),
    @Edad INT,
    @Celular NVARCHAR(15),
    @Correo NVARCHAR(100),
    @Direccion NVARCHAR(255),
    @Cedula NVARCHAR(20)
AS
BEGIN
    BEGIN TRY
        -- Validar que no exista una cédula igual en la base de datos
        IF NOT EXISTS (SELECT 1 FROM Docente WHERE Cedula = @Cedula)
        BEGIN
            -- Validar que el correo sea válido
            IF CHARINDEX('@', @Correo) > 0
            BEGIN
                -- Validar que el número de celular tenga exactamente 8 dígitos
                IF LEN(@Celular) = 8 AND @Celular NOT LIKE '%[^0-9]%'
                BEGIN
                    INSERT INTO Docente (Nombre, Edad, Celular, Correo, Direccion, Cedula)
                    VALUES (@Nombre, @Edad, @Celular, @Correo, @Direccion, @Cedula);
                END
                ELSE
                BEGIN
                    -- Número de celular no válido, lanzar excepción
                    THROW 51001, 'El número de celular debe tener 8 dígitos.', 1;
                END
            END
            ELSE
            BEGIN
                -- Correo no válido, lanzar excepción
                THROW 51002, 'La dirección de correo no es válida.', 1;
            END
        END
        ELSE
        BEGIN
            -- Cédula duplicada, lanzar excepción
            THROW 51003, 'La cédula ya está registrada en otro docente.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción y proporcionar mensajes de error personalizados
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        THROW @ErrorNumber, @ErrorMessage, 1;
    END CATCH
END;

-- Llamar al procedimiento almacenado AgregarDocente
EXEC AgregarDocente
    @Nombre = 'Juan Pérez',
    @Edad = 35,
    @Celular = '12345678',
    @Correo = 'juan@example.com',
    @Direccion = '456 Calle Secundaria',
    @Cedula = '1234567890';

select * from Docente

-- Crear procedimiento almacenado para editar un docente
CREATE PROCEDURE EditarDocente
    @DocenteID INT,
    @Nombre NVARCHAR(50),
    @Edad INT,
    @Celular NVARCHAR(15),
    @Correo NVARCHAR(100),
    @Direccion NVARCHAR(255),
    @Cedula NVARCHAR(20)
AS
BEGIN
    BEGIN TRY
        -- Validar que el DocenteID exista en la tabla
        IF EXISTS (SELECT 1 FROM Docente WHERE DocenteID = @DocenteID)
        BEGIN
            -- Validar que no exista una cédula igual en otro docente
            IF NOT EXISTS (SELECT 1 FROM Docente WHERE Cedula = @Cedula AND DocenteID != @DocenteID)
            BEGIN
                -- Validar que el correo sea válido
                IF CHARINDEX('@', @Correo) > 0
                BEGIN
                    -- Validar que el número de celular tenga exactamente 8 dígitos
                    IF LEN(@Celular) = 8 AND @Celular NOT LIKE '%[^0-9]%'
                    BEGIN
                        UPDATE Docente
                        SET Nombre = @Nombre, Edad = @Edad, Celular = @Celular, Correo = @Correo, Direccion = @Direccion, Cedula = @Cedula
                        WHERE DocenteID = @DocenteID;
                    END
                    ELSE
                    BEGIN
                        -- Número de celular no válido, lanzar excepción
                        THROW 51004, 'El número de celular debe tener 8 dígitos.', 1;
                    END
                END
                ELSE
                BEGIN
                    -- Correo no válido, lanzar excepción
                    THROW 51005, 'La dirección de correo no es válida.', 1;
                END
            END
            ELSE
            BEGIN
                -- Cédula duplicada, lanzar excepción
                THROW 51006, 'La cédula ya está registrada en otro docente.', 1;
            END
        END
        ELSE
        BEGIN
            -- El DocenteID no existe en la tabla, lanzar excepción
            THROW 51007, 'El docente que intenta editar no existe en la tabla.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción y proporcionar mensajes de error personalizados
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        THROW @ErrorNumber, @ErrorMessage, 1;
    END CATCH
END;

-- Llamar al procedimiento almacenado EditarDocente para editar al maestro
EXEC EditarDocente
    @DocenteID = 1,
    @Nombre = 'Juan Pérez Modificado',
    @Edad = 42,
    @Celular = '98765432', 
    @Correo = 'juan.modificado@example.com',
    @Direccion = '123 Nueva Calle',
    @Cedula = '9876543210';

select * from Docente

-- Crear una tabla llamada "Estudiante"
CREATE TABLE Estudiante (
    EstudianteID INT IDENTITY(1,1) PRIMARY KEY,
    Nombre NVARCHAR(50),
    Edad INT,
    Direccion NVARCHAR(255),
    Celular NVARCHAR(15),
    Correo NVARCHAR(100),
    Cedula NVARCHAR(20)
);


-- Crear procedimiento almacenado para agregar un estudiante
CREATE PROCEDURE AgregarEstudiante
    @Nombre NVARCHAR(50),
    @Edad INT,
    @Direccion NVARCHAR(255),
    @Celular NVARCHAR(15),
    @Correo NVARCHAR(100),
    @Cedula NVARCHAR(20)
AS
BEGIN
    BEGIN TRY
        -- Validar que no exista una cédula igual en la base de datos
        IF NOT EXISTS (SELECT 1 FROM Estudiante WHERE Cedula = @Cedula)
        BEGIN
            -- Validar que el correo sea válido
            IF CHARINDEX('@', @Correo) > 0
            BEGIN
                -- Validar que el número de celular tenga exactamente 8 dígitos
                IF LEN(@Celular) = 8 AND @Celular NOT LIKE '%[^0-9]%'
                BEGIN
                    INSERT INTO Estudiante (Nombre, Edad, Direccion, Celular, Correo, Cedula)
                    VALUES (@Nombre, @Edad, @Direccion, @Celular, @Correo, @Cedula);
                END
                ELSE
                BEGIN
                    -- Número de celular no válido, lanzar excepción
                    THROW 52001, 'El número de celular debe tener 8 dígitos.', 1;
                END
            END
            ELSE
            BEGIN
                -- Correo no válido, lanzar excepción
                THROW 52002, 'La dirección de correo no es válida.', 1;
            END
        END
        ELSE
        BEGIN
            -- Cédula duplicada, lanzar excepción
            THROW 52003, 'La cédula ya está registrada en otro estudiante.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción y proporcionar mensajes de error personalizados
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        THROW @ErrorNumber, @ErrorMessage, 1;
    END CATCH
END;



-- Llamar al procedimiento almacenado AgregarEstudiante
EXEC AgregarEstudiante
    @Nombre = 'María García',
    @Edad = 20,
    @Direccion = '789 Calle Principal',
    @Celular = '12345678',
    @Correo = 'maria@example.com',
    @Cedula = '1234567890';

select * from Estudiante

-- Crear procedimiento almacenado para editar un estudiante
CREATE PROCEDURE EditarEstudiante
    @EstudianteID INT,
    @Nombre NVARCHAR(50),
    @Edad INT,
    @Direccion NVARCHAR(255),
    @Celular NVARCHAR(15),
    @Correo NVARCHAR(100),
    @Cedula NVARCHAR(20)
AS
BEGIN
    BEGIN TRY
        -- Validar que el EstudianteID exista en la tabla
        IF EXISTS (SELECT 1 FROM Estudiante WHERE EstudianteID = @EstudianteID)
        BEGIN
            -- Validar que no exista una cédula igual en otro estudiante
            IF NOT EXISTS (SELECT 1 FROM Estudiante WHERE Cedula = @Cedula AND EstudianteID != @EstudianteID)
            BEGIN
                -- Validar que el correo sea válido
                IF CHARINDEX('@', @Correo) > 0
                BEGIN
                    -- Validar que el número de celular tenga exactamente 8 dígitos
                    IF LEN(@Celular) = 8 AND @Celular NOT LIKE '%[^0-9]%'
                    BEGIN
                        UPDATE Estudiante
                        SET Nombre = @Nombre, Edad = @Edad, Direccion = @Direccion, Celular = @Celular, Correo = @Correo, Cedula = @Cedula
                        WHERE EstudianteID = @EstudianteID;
                    END
                    ELSE
                    BEGIN
                        -- Número de celular no válido, lanzar excepción
                        THROW 52004, 'El número de celular debe tener 8 dígitos.', 1;
                    END
                END
                ELSE
                BEGIN
                    -- Correo no válido, lanzar excepción
                    THROW 52005, 'La dirección de correo no es válida.', 1;
                END
            END
            ELSE
            BEGIN
                -- Cédula duplicada, lanzar excepción
                THROW 52006, 'La cédula ya está registrada en otro estudiante.', 1;
            END
        END
        ELSE
        BEGIN
            -- El EstudianteID no existe en la tabla, lanzar excepción
            THROW 52007, 'El estudiante que intenta editar no existe en la tabla.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción y proporcionar mensajes de error personalizados
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        THROW @ErrorNumber, @ErrorMessage, 1;
    END CATCH
END;

-- Llamar al procedimiento almacenado EditarEstudiante para editar el estudiante
EXEC EditarEstudiante
    @EstudianteID = 1, -- Reemplaza con el ID del estudiante que deseas editar
    @Nombre = 'María García Modificada',
    @Edad = 21, -- Nueva edad
    @Direccion = '456 Nueva Calle', -- Nueva dirección
    @Celular = '98765432', -- Nuevo número de celular
    @Correo = 'maria.modificada@example.com', -- Nueva dirección de correo
    @Cedula = '9876543210'; -- Nueva cédula


select * from Estudiante

-- Crear una tabla llamada "Asignatura"
CREATE TABLE Asignatura (
    AsignaturaID INT IDENTITY(1,1) PRIMARY KEY,
    AsignaturaNombre NVARCHAR(100) NOT NULL,
    Nivel INT NOT NULL,
    Grado INT NOT NULL
);
select * from Asignatura
-- Crear procedimiento almacenado para agregar una asignatura
CREATE PROCEDURE AgregarAsignatura
    @AsignaturaNombre NVARCHAR(100),
    @Nivel INT,
    @Grado INT
AS
BEGIN
    BEGIN TRY
        -- Validar que la asignatura no existe con el mismo nombre en el mismo nivel y grado
        IF NOT EXISTS (SELECT 1 FROM Asignatura WHERE AsignaturaNombre = @AsignaturaNombre AND Nivel = @Nivel AND Grado = @Grado)
        BEGIN
            INSERT INTO Asignatura (AsignaturaNombre, Nivel, Grado)
            VALUES (@AsignaturaNombre, @Nivel, @Grado);
        END
        ELSE
        BEGIN
            -- Asignatura duplicada, lanzar excepción
            THROW 53001, 'La asignatura ya existe en el mismo nivel y grado.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción y proporcionar mensajes de error personalizados
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        THROW @ErrorNumber, @ErrorMessage, 1;
    END CATCH
END;

-- Crear procedimiento almacenado para editar una asignatura
CREATE PROCEDURE EditarAsignatura
    @AsignaturaID INT,
    @AsignaturaNombre NVARCHAR(100),
    @Nivel INT,
    @Grado INT
AS
BEGIN
    BEGIN TRY
        -- Validar que la AsignaturaID exista en la tabla
        IF EXISTS (SELECT 1 FROM Asignatura WHERE AsignaturaID = @AsignaturaID)
        BEGIN
            -- Validar que no exista una asignatura con el mismo nombre en el mismo nivel y grado, excluyendo la actual
            IF NOT EXISTS (SELECT 1 FROM Asignatura WHERE AsignaturaNombre = @AsignaturaNombre AND Nivel = @Nivel AND Grado = @Grado AND AsignaturaID != @AsignaturaID)
            BEGIN
                UPDATE Asignatura
                SET AsignaturaNombre = @AsignaturaNombre, Nivel = @Nivel, Grado = @Grado
                WHERE AsignaturaID = @AsignaturaID;
            END
            ELSE
            BEGIN
                -- Asignatura duplicada, lanzar excepción
                THROW 53002, 'La asignatura ya existe en el mismo nivel y grado.', 1;
            END
        END
        ELSE
        BEGIN
            -- La AsignaturaID no existe en la tabla, lanzar excepción
            THROW 53003, 'La asignatura que intenta editar no existe en la tabla.', 1;
        END
    END TRY
    BEGIN CATCH
        -- Manejar la excepción y proporcionar mensajes de error personalizados
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        THROW @ErrorNumber, @ErrorMessage, 1;
    END CATCH
END;

-- Llamar al procedimiento almacenado AgregarAsignatura
EXEC AgregarAsignatura
    @AsignaturaNombre = 'Ingles',
    @Nivel = 1,
    @Grado = 9;

select * from Asignatura
-- Llamar al procedimiento almacenado EditarAsignatura
EXEC EditarAsignatura
    @AsignaturaID = 1, -- Reemplaza con el ID de la asignatura que deseas editar
    @AsignaturaNombre = 'Ingles Modificadas',
    @Nivel = 2, -- Nuevo nivel
    @Grado = 10; -- Nuevo grado


-- Creamos la tabla Aula con hora de inicio y fin de clase
CREATE TABLE Aula (
    AulaID INT IDENTITY(1,1) PRIMARY KEY,
    Hora_ClaseInicio DATETIME NOT NULL,
    Hora_ClaseFin DATETIME NOT NULL,
    Numero_de_Aula INT NOT NULL,
    Estado NVARCHAR(50) NOT NULL
);

-- Crear procedimiento almacenado para agregar un registro en la tabla "Aula"
CREATE PROCEDURE AgregarAula
    @Hora_ClaseInicio DATETIME,
    @Hora_ClaseFin DATETIME,
    @Numero_de_Aula INT,
    @Estado NVARCHAR(50)
AS
BEGIN
    INSERT INTO Aula (Hora_ClaseInicio, Hora_ClaseFin, Numero_de_Aula, Estado)
    VALUES (@Hora_ClaseInicio, @Hora_ClaseFin, @Numero_de_Aula, @Estado);
END;

-- Llamar al procedimiento almacenado AgregarAula para agregar un registro
EXEC AgregarAula
    @Hora_ClaseInicio = '2023-11-02 10:00:00.000', -- Hora de inicio de la clase
    @Hora_ClaseFin = '2023-11-02 11:00:00.000', -- Hora de fin de la clase
    @Numero_de_Aula = 101,
    @Estado = 'Disponible';

select * from Aula


--Creacion de un solo registro de inicio y fin del periodo de clases
USE Academia;
GO

-- Crear procedimiento almacenado para obtener registros de "Hora_Clase" y "Estado" del aula según el ID del aula
CREATE PROCEDURE ObtenerRegistroAulaPorID
    @AulaID INT
AS
BEGIN
    SELECT
        CONCAT(CONVERT(NVARCHAR, Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, Hora_ClaseFin, 108)) AS Hora_Clase,
        Estado
    FROM Aula
    WHERE AulaID = @AulaID;
END;

-- Llamar al procedimiento almacenado ObtenerRegistroAulaPorID con el ID del aula deseado
EXEC ObtenerRegistroAulaPorID @AulaID = 1; -- Reemplaza con el ID del aula que deseas consultar

-- Crear procedimiento almacenado para editar el horario y el estado de un aula
CREATE PROCEDURE EditarAula
    @AulaID INT,
    @Hora_ClaseInicio DATETIME,
    @Hora_ClaseFin DATETIME,
    @Estado NVARCHAR(50)
AS
BEGIN
    UPDATE Aula
    SET
        Hora_ClaseInicio = @Hora_ClaseInicio,
        Hora_ClaseFin = @Hora_ClaseFin,
        Estado = @Estado
    WHERE AulaID = @AulaID;
END;

-- Llamar al procedimiento almacenado EditarAula para editar un aula
EXEC EditarAula
    @AulaID = 1, -- Reemplaza con el ID del aula que deseas editar
    @Hora_ClaseInicio = '2023-11-02 13:00:00.000', -- Nueva hora de inicio de clase
    @Hora_ClaseFin = '2023-11-02 14:00:00.000', -- Nueva hora de fin de clase
    @Estado = 'Disponible'; -- Nuevo estado

Select * from Aula

-- Crear la tabla "Horario" para registrar horarios de clases
CREATE TABLE Horario (
    HorarioID INT IDENTITY(1,1) PRIMARY KEY,
    DocenteID INT, -- Clave externa para relacionar con la tabla "Docente"
    AsignaturaID INT, -- Clave externa para relacionar con la tabla "Asignatura"
    AulaID INT, -- Clave externa para relacionar con la tabla "Aula"
    Hora_ClaseInicio DATETIME NOT NULL,
    Hora_ClaseFin DATETIME NOT NULL
);

-- Definir las restricciones de clave externa para relacionar las tablas
ALTER TABLE Horario
ADD CONSTRAINT FK_Horario_Docente
FOREIGN KEY (DocenteID)
REFERENCES Docente (DocenteID);

ALTER TABLE Horario
ADD CONSTRAINT FK_Horario_Asignatura
FOREIGN KEY (AsignaturaID)
REFERENCES Asignatura (AsignaturaID);

ALTER TABLE Horario
ADD CONSTRAINT FK_Horario_Aula
FOREIGN KEY (AulaID)
REFERENCES Aula (AulaID);


-- Insertar un registro en la tabla "Horario"
INSERT INTO Horario (DocenteID, AsignaturaID, AulaID, Hora_ClaseInicio, Hora_ClaseFin)
VALUES (1, 1, 1, '2023-11-02 09:00:00.000', '2023-11-02 10:00:00.000');

select * from Horario

-- Crear un trigger que cambie el estado del aula de "Disponible" a "Ocupado" después de la inserción de un horario
CREATE TRIGGER CambiarEstadoAula
ON Horario
AFTER INSERT
AS
BEGIN
    -- Actualizar el estado del aula a "Ocupado" para el aula correspondiente en la tabla "Aula"
    UPDATE Aula
    SET Estado = 'Ocupada'
    FROM Aula
    INNER JOIN inserted ON Aula.AulaID = inserted.AulaID;
END;

-- Crear un procedimiento almacenado para mostrar datos de horarios de clases
CREATE PROCEDURE ObtenerHorariosClases
AS
BEGIN
    SELECT
        H.HorarioID,
        D.Nombre AS NombreDocente,
        A.AsignaturaNombre,
        Au.Numero_de_Aula,
        CONCAT(CONVERT(NVARCHAR, H.Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, H.Hora_ClaseFin, 108)) AS Hora_Clase
    FROM Horario H
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    INNER JOIN Aula Au ON H.AulaID = Au.AulaID;
END;


-- Llamar al procedimiento almacenado ObtenerHorariosClases
EXEC ObtenerHorariosClases;


-- crear el procedimiento almacenado para obtener horarios de clases por número de aula
create PROCEDURE ObtenerHorariosClasesPorAula
    @NumeroAula NVARCHAR(100)
AS
BEGIN
    SELECT
        H.HorarioID,
        D.Nombre AS NombreDocente,
        A.AsignaturaNombre,
        Au.Numero_de_Aula,
        CONCAT(CONVERT(NVARCHAR, H.Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, H.Hora_ClaseFin, 108)) AS Hora_Clase
    FROM Horario H
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    INNER JOIN Aula Au ON H.AulaID = Au.AulaID
    WHERE Au.Numero_de_Aula = @NumeroAula;
END;

-- Obtener horarios de clases por número de aula
EXEC ObtenerHorariosClasesPorAula @NumeroAula = '101';




-- Crear la tabla "Matricula" para registrar la matrícula de estudiantes en horarios de clases
CREATE TABLE Matricula (
    MatriculaID INT IDENTITY(1,1) PRIMARY KEY,
    EstudianteID INT, -- Clave externa para relacionar con la tabla "Estudiante"
    HorarioID INT, -- Clave externa para relacionar con la tabla "Horario"
    FechaMatricula DATE
);

-- Definir las restricciones de clave externa para relacionar las tablas
ALTER TABLE Matricula
ADD CONSTRAINT FK_Matricula_Estudiante
FOREIGN KEY (EstudianteID)
REFERENCES Estudiante (EstudianteID);

ALTER TABLE Matricula
ADD CONSTRAINT FK_Matricula_Horario
FOREIGN KEY (HorarioID)
REFERENCES Horario (HorarioID);



-- Procedimiento almacenado para agregar una matrícula
CREATE PROCEDURE AgregarMatricula
    @EstudianteID INT,
    @HorarioID INT,
    @FechaMatricula DATE
AS
BEGIN
    INSERT INTO Matricula (EstudianteID, HorarioID, FechaMatricula)
    VALUES (@EstudianteID, @HorarioID, @FechaMatricula);
END;


-- Insertar una matrícula
EXEC AgregarMatricula @EstudianteID = 1, @HorarioID = 1, @FechaMatricula = '2023-11-02';

select * from Matricula

-- Obtener información detallada de aula, docente, estudiante, horario de clase y nivel
EXEC ObtenerInformacionDetalladaClases;

Select * From Matricula

-- Modificar el procedimiento almacenado para mostrar el nombre de la asignatura de la tabla "Horario"
ALTER PROCEDURE ObtenerInformacionDetalladaClases
AS
BEGIN
    SELECT
        A.Numero_de_Aula AS Aula,
        D.Nombre AS Docente,
        E.Nombre AS Estudiante,
        Asig.AsignaturaNombre AS Asignatura,
        Asig.Nivel,
		 CONCAT(CONVERT(NVARCHAR, H.Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, H.Hora_ClaseFin, 108)) AS Horario_Clase
    FROM Matricula M
    INNER JOIN Horario H ON M.HorarioID = H.HorarioID
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Estudiante E ON M.EstudianteID = E.EstudianteID
    INNER JOIN Aula A ON H.AulaID = A.AulaID
    INNER JOIN Asignatura Asig ON H.AsignaturaID = Asig.AsignaturaID;
END;


--Procedimiento almacenado para obtener información detallada de aula, docente, estudiante, asignatura, horario de clase y nivel, filtrando por nivel
CREATE PROCEDURE ObtenerInformacionDetalladaClasesPorNivel
    @Nivel NVARCHAR(50)
AS
BEGIN
    SELECT
        A.Numero_de_Aula AS Aula,
        D.Nombre AS Docente,
        E.Nombre AS Estudiante,
        Asig.AsignaturaNombre AS Asignatura,
        Asig.Nivel,
        CONCAT(CONVERT(NVARCHAR, H.Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, H.Hora_ClaseFin, 108)) AS Horario_Clase
    FROM Matricula M
    INNER JOIN Horario H ON M.HorarioID = H.HorarioID
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Estudiante E ON M.EstudianteID = E.EstudianteID
    INNER JOIN Aula A ON H.AulaID = A.AulaID
    INNER JOIN Asignatura Asig ON H.AsignaturaID = Asig.AsignaturaID
    WHERE Asig.Nivel = @Nivel;
END;

-- Obtener información detallada de aula, docente, estudiante, asignatura, horario de clase y nivel, filtrando por nivel
EXEC ObtenerInformacionDetalladaClasesPorNivel @Nivel = '2';

-- Crear la tabla "Nota" para registrar las notas de los estudiantes
CREATE TABLE Nota (
    NotaID INT IDENTITY(1,1) PRIMARY KEY,
    MatriculaID INT, -- Clave externa para relacionar con la tabla "Matricula"
    Calificacion DECIMAL(5, 2),
);

-- Definir la restricción de clave externa para relacionar con la tabla "Matricula"
ALTER TABLE Nota
ADD CONSTRAINT FK_Nota_Matricula
FOREIGN KEY (MatriculaID)
REFERENCES Matricula (MatriculaID);


-- Procedimiento almacenado para agregar una nota
CREATE PROCEDURE AgregarNota
    @MatriculaID INT,
    @Calificacion DECIMAL(5, 2)
AS
BEGIN
    INSERT INTO Nota (MatriculaID, Calificacion)
    VALUES (@MatriculaID, @Calificacion);
END;

-- Insertar una nota
EXEC AgregarNota @MatriculaID= 4, @Calificacion = 60;

select * From Nota

-- Procedimiento almacenado para editar una nota
CREATE PROCEDURE EditarNota
    @NotaID INT,
    @Calificacion DECIMAL(5, 2)
AS
BEGIN
    UPDATE Nota
    SET Calificacion = @Calificacion
    WHERE NotaID = @NotaID;
END;

-- Procedimiento almacenado para buscar una nota por NotaID
CREATE PROCEDURE BuscarNotaPorID
    @NotaID INT
AS
BEGIN
    SELECT *
    FROM Nota
    WHERE NotaID = @NotaID;
END;

-- Procedimiento almacenado para buscar notas por MatriculaID
CREATE PROCEDURE BuscarNotasPorMatricula
    @MatriculaID INT
AS
BEGIN
    SELECT *
    FROM Nota
    WHERE MatriculaID = @MatriculaID;
END;

Exec BuscarNotasPorMatricula @MatriculaID=4;

-- Obtener el número de matrícula, nombre de asignatura, nivel y nota de un estudiante filtrado por su ID
EXEC ObtenerNotasPorEstudiante @EstudianteID = 1; 



-- Modificar el procedimiento almacenado para obtener el número de matrícula, nombre de asignatura, nivel, nombre del estudiante y nota de un estudiante filtrado por su ID
ALTER PROCEDURE ObtenerNotasPorEstudiante
    @EstudianteID INT
AS
BEGIN
    SELECT M.MatriculaID AS 'Número de Matrícula',
           A.AsignaturaNombre AS 'Nombre de Asignatura',
           A.Nivel AS 'Nivel',
           E.Nombre AS 'Nombre del Estudiante',
           N.Calificacion AS 'Nota'
    FROM Matricula M
    INNER JOIN Horario H ON M.HorarioID = H.HorarioID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    INNER JOIN Estudiante E ON M.EstudianteID = E.EstudianteID
    LEFT JOIN Nota N ON M.MatriculaID = N.MatriculaID
    WHERE M.EstudianteID = @EstudianteID;
END;

Select * from Matricula

```