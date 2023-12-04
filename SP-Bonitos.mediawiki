----------------- sp matricula 
--AGREGAR UNA MATRICULA ALTERADO
ALTER PROCEDURE AgregarMatricula
    @EstudianteID INT,
    @HorarioID INT
AS
BEGIN
	DECLARE @FechaMatricula DATE;
	SET @FechaMatricula=GETDATE()
	IF NOT EXISTS (SELECT 1 FROM Estudiante WHERE EstudianteID = @EstudianteID)
        BEGIN
  ---RAISEERROR('Inserción inválida. El ID de aula no existe.', 16, 1);
			PRINT('ID NO EXISTE')
            RETURN;
        END
		IF NOT EXISTS (SELECT 1 FROM Horario WHERE HorarioID = @HorarioID)
        BEGIN
  --RAISEERROR('Inserción inválida. El ID de aula no existe.', 16, 1);
			PRINT('ID NO EXISTE')
            RETURN;
        END
    INSERT INTO Matricula (EstudianteID, HorarioID, FechaMatricula)
    VALUES (@EstudianteID, @HorarioID, @FechaMatricula);
END;

-- Insertar una matrícula
EXEC AgregarMatricula @EstudianteID = 18, @HorarioID = 2;
select* from Matricula
---------------------------------tablas para mostrar cuando se ingrese una nueva matricula--------------
create procedure EstudianteMatriculaDatos
AS
BEGIN
	SELECT EstudianteID,Nombre
    FROM Estudiante;
END;
---------tabla al agregar matricula ----
create PROCEDURE HorarioMatriculaDatos
AS
BEGIN
    SELECT
        H.HorarioID,
        D.Nombre AS NombreDocente,
        A.AsignaturaNombre,
		A.Grado,
		A.Nivel,
        Au.Numero_de_Aula,
        CONCAT(CONVERT(NVARCHAR, H.Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, H.Hora_ClaseFin, 108)) AS Hora_Clase
    FROM Horario H
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    INNER JOIN Aula Au ON H.AulaID = Au.AulaID;
END;
exec HorarioMatriculaDatos
EXEC ObtenerHorariosClases
---------------------------- SP HORARIO---------------------------
---- sp INSERTAR HORARIO--------------------
create PROCEDURE InsertarHorario
    @DocenteID INT,
    @AsignaturaID INT,
    @AulaID INT
AS
BEGIN
    BEGIN TRY
        --Validar que los IDs de docente, asignatura y aula existen antes de la inserción
        IF NOT EXISTS (SELECT 1 FROM Docente WHERE DocenteID = @DocenteID)
        BEGIN
    --RAISEERROR('Inserción inválida. El ID de docente no existe.', 16, 1);
           PRINT('ID NO EXISTE')
		   RETURN;
        END

        IF NOT EXISTS (SELECT 1 FROM Asignatura WHERE AsignaturaID = @AsignaturaID)
        BEGIN
 --           RAISEERROR('Inserción inválida. El ID de asignatura no existe.', 16, 1);
			PRINT('ID NO EXISTE')
            RETURN;
        END

        IF NOT EXISTS (SELECT 1 FROM Aula WHERE AulaID = @AulaID)
        BEGIN
  --          RAISEERROR('Inserción inválida. El ID de aula no existe.', 16, 1);
			PRINT('ID NO EXISTE')
            RETURN;
        END

        -- Realizar la inserción
		DECLARE  @Hora_ClaseInicio DATETIME, @Hora_ClaseFin DATETIME;
		SET @Hora_ClaseInicio='2023-11-02 09:00:00.000'
		SET	 @Hora_ClaseFin='2023-11-02 10:00:00.000'
        INSERT INTO Horario (DocenteID, AsignaturaID, AulaID, Hora_ClaseInicio, Hora_ClaseFin)
        VALUES (@DocenteID, @AsignaturaID, @AulaID, @Hora_ClaseInicio, @Hora_ClaseFin);
        PRINT 'Horario insertado correctamente.';
    END TRY
    BEGIN CATCH
        -- Manejar el error y lanzar un mensaje
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
		DECLARE @ErrorState INT = ERROR_STATE();
		--RAISEERROR('Error: %s (Severidad: %d, Estado: %d'), @ErrorSeverity, @ErrorState, @ErrorMessage);  
	END CATCH
END;

Exec InsertarHorario 2,2,2
select*from Horario

-----------------tablas mostrar SP HORARIO cuando se ingrese horario--------------------------------------------

CREATE PROCEDURE AulaDatosHorario
AS
BEGIN
    SELECT AulaID, Numero_de_Aula,CONCAT(CONVERT(NVARCHAR,Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR,Hora_ClaseFin, 108)) AS Horario_Clase
    FROM Aula;
END;

CREATE PROCEDURE DocenteDatosHorario
AS
BEGIN
	SELECT DocenteID, Nombre
    FROM Docente;
END;
-- Mostrar informacion asignatura es igual a AsignaturaDatosHorario
CREATE PROCEDURE AsignaturaDatosHorario
AS
BEGIN
	SELECT *
    FROM Asignatura;
END;

exec AulaDatosHorario

exec DocenteDatosHorario

exec AsignaturaDatosHorario
---------------------------tablas PRINCIPAL MOSTRAR HORARIO----------------------
alter PROCEDURE ObtenerHorariosClases
AS
BEGIN
    SELECT
        H.HorarioID,
        D.Nombre AS NombreDocente,
        A.AsignaturaNombre,
		A.Grado,
		A.Nivel,
        Au.Numero_de_Aula,
        CONCAT(CONVERT(NVARCHAR, H.Hora_ClaseInicio, 108), ' a ', CONVERT(NVARCHAR, H.Hora_ClaseFin, 108)) AS Hora_Clase
    FROM Horario H
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    INNER JOIN Aula Au ON H.AulaID = Au.AulaID;
END;
EXEC ObtenerHorariosClases

------------------------------------- Agregar Nota----------------------------------

exec AgregarNota 8,79
--------------------------- TABLA MOSTRAR NOTAS ESTUDIANTE ROL ESTUDIANTE-------------------------
ALTER PROCEDURE ObtenerNotasPorEstudiante
    @EstudianteID INT
AS
BEGIN
    SELECT 
        M.MatriculaID AS 'NúmeroMatrícula',
        A.AsignaturaNombre AS 'NombreAsignatura',
        A.Grado AS 'Grado',
        A.Nivel AS 'Nivel',
        D.Nombre AS 'NombreDocente',
        N.Calificacion AS 'Nota'
    FROM Matricula M
    INNER JOIN Horario H ON M.HorarioID = H.HorarioID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    LEFT JOIN Nota N ON M.MatriculaID = N.MatriculaID
    WHERE M.EstudianteID = @EstudianteID;
END;
-- sp rol de estudiante

exec ObtenerNotasPorEstudiante 15

------------------------------- SP TABLA MOSTRAR ESTUDIANTE PERTENECIENTE MAESTRO ROL MAESTRO-----------------
--Para mostrar en la parte del docente cuando trate de ingresar una nota se le muestre todos los estudiantes que llevan la clase con el maestro 

EXEC ObtenerAlumnosPorMaestro @DocenteID = 2;

ALTER PROCEDURE ObtenerAlumnosPorMaestro
    @DocenteID INT
AS
BEGIN
    SELECT 
		M.MatriculaID,
		E.EstudianteID, 
        E.Nombre AS 'NombreEstudiante',
        A.Numero_de_Aula AS 'NúmeroAula',
        N.AsignaturaNombre,
        N.Grado,
		N.Nivel
    FROM Matricula M
    INNER JOIN Horario H ON M.HorarioID = H.HorarioID
    INNER JOIN Docente D ON H.DocenteID = D.DocenteID
    INNER JOIN Estudiante E ON M.EstudianteID = E.EstudianteID
    INNER JOIN Aula A ON H.AulaID = A.AulaID
    INNER JOIN Asignatura N ON H.AsignaturaID = N.AsignaturaID
    WHERE D.DocenteID = @DocenteID;
END;

-- datos para la pantalla principal rol maestro-----
alter PROCEDURE MostrarNotasEstudianteMaestro
    @DocenteID INT
AS
BEGIN
    SELECT 
        N.NotaID AS 'IDNota',
        E.Nombre AS 'NombreEstudiante',
        A.AsignaturaNombre AS 'NombreAsignatura',
        A.Grado,
        A.Nivel,
        N.Calificacion AS 'NotaEstudiante'
    FROM Nota N
    INNER JOIN Matricula M ON N.MatriculaID = M.MatriculaID
    INNER JOIN Horario H ON M.HorarioID = H.HorarioID
    INNER JOIN Estudiante E ON M.EstudianteID = E.EstudianteID
    INNER JOIN Asignatura A ON H.AsignaturaID = A.AsignaturaID
    WHERE H.DocenteID = @DocenteID;
END;
EXEC MostrarNotasEstudianteMaestro @DocenteID = 2; -- Reemplaza 1 con el ID del docente deseado
------------- NOTA: Agregar SP Llamado editar notas ya esta creado en la base de datos 