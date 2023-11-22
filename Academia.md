***Docente***
```csharp 
[Route("api/[controller]")]
[ApiController]
public class DocenteControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public DocenteControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Docente> lista = new List<Docente>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM DOCENTE", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Docente()
                        {
                            DocenteID = Convert.ToInt32(rd["DocenteID"]),
                            Nombre = rd["Nombre"].ToString(),
                            Edad = Convert.ToInt32(rd["Edad"]),
                            Direccion = rd["Direccion"].ToString(),
                            Celular = rd["Celular"].ToString(),
                            Correo = rd["Correo"].ToString(),
                            Cedula = rd["Cedula"].ToString()
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
	
	[HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Docente nuevoDocente)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO DOCENTE (Nombre, Edad, Direccion, Celular, Correo, Cedula) VALUES (@Nombre, @Edad, @Direccion, @Celular, @Correo, @Cedula)", conexion);

                cmd.Parameters.AddWithValue("@Nombre", nuevoDocente.Nombre);
                cmd.Parameters.AddWithValue("@Edad", nuevoDocente.Edad);
                cmd.Parameters.AddWithValue("@Direccion", nuevoDocente.Direccion);
                cmd.Parameters.AddWithValue("@Celular", nuevoDocente.Celular);
                cmd.Parameters.AddWithValue("@Correo", nuevoDocente.Correo);
                cmd.Parameters.AddWithValue("@Cedula", nuevoDocente.Cedula);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Docente agregado exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
	
	[HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Docente docenteActualizado)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE DOCENTE SET Nombre = @Nombre, Edad = @Edad, Direccion = @Direccion, Celular = @Celular, Correo = @Correo, Cedula = @Cedula WHERE DocenteID = @DocenteID", conexion);

                cmd.Parameters.AddWithValue("@DocenteID", id);
                cmd.Parameters.AddWithValue("@Nombre", docenteActualizado.Nombre);
                cmd.Parameters.AddWithValue("@Edad", docenteActualizado.Edad);
                cmd.Parameters.AddWithValue("@Direccion", docenteActualizado.Direccion);
                cmd.Parameters.AddWithValue("@Celular", docenteActualizado.Celular);
                cmd.Parameters.AddWithValue("@Correo", docenteActualizado.Correo);
                cmd.Parameters.AddWithValue("@Cedula", docenteActualizado.Cedula);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Docente actualizado exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Docente no encontrado" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```

***Colaborador***

```csharp 
[Route("api/[controller]")]
[ApiController]
public class ColaboradorControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public ColaboradorControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Colaborador> lista = new List<Colaborador>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM COLABORADOR", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Colaborador()
                        {
                            ColaboradorID = Convert.ToInt32(rd["ColaboradorID"]),
                            Nombre = rd["Nombre"].ToString(),
                            Edad = Convert.ToInt32(rd["Edad"]),
                            Correo = rd["Correo"].ToString(),
                            Cedula = rd["Cedula"].ToString()
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Colaborador nuevoColaborador)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO COLABORADOR (Nombre, Edad, Correo, Cedula) VALUES (@Nombre, @Edad, @Correo, @Cedula)", conexion);

                cmd.Parameters.AddWithValue("@Nombre", nuevoColaborador.Nombre);
                cmd.Parameters.AddWithValue("@Edad", nuevoColaborador.Edad);
                cmd.Parameters.AddWithValue("@Correo", nuevoColaborador.Correo);
                cmd.Parameters.AddWithValue("@Cedula", nuevoColaborador.Cedula);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Colaborador agregado exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Colaborador colaboradorActualizado)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE COLABORADOR SET Nombre = @Nombre, Edad = @Edad, Correo = @Correo, Cedula = @Cedula WHERE ColaboradorID = @ColaboradorID", conexion);

                cmd.Parameters.AddWithValue("@ColaboradorID", id);
                cmd.Parameters.AddWithValue("@Nombre", colaboradorActualizado.Nombre);
                cmd.Parameters.AddWithValue("@Edad", colaboradorActualizado.Edad);
                cmd.Parameters.AddWithValue("@Correo", colaboradorActualizado.Correo);
                cmd.Parameters.AddWithValue("@Cedula", colaboradorActualizado.Cedula);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Colaborador actualizado exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Colaborador no encontrado" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```
***Asignatura***
```csharp 
[Route("api/[controller]")]
[ApiController]
public class AsignaturaControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public AsignaturaControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Asignatura> lista = new List<Asignatura>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM ASIGNATURA", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Asignatura()
                        {
                            AsignaturaID = Convert.ToInt32(rd["AsignaturaID"]),
                            AsignaturaNombre = rd["AsignaturaNombre"].ToString(),
                            Nivel = Convert.ToInt32(rd["Nivel"]),
                            Grado = Convert.ToInt32(rd["Grado"])
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Asignatura nuevaAsignatura)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO ASIGNATURA (AsignaturaNombre, Nivel, Grado) VALUES (@AsignaturaNombre, @Nivel, @Grado)", conexion);

                cmd.Parameters.AddWithValue("@AsignaturaNombre", nuevaAsignatura.AsignaturaNombre);
                cmd.Parameters.AddWithValue("@Nivel", nuevaAsignatura.Nivel);
                cmd.Parameters.AddWithValue("@Grado", nuevaAsignatura.Grado);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Asignatura agregada exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Asignatura asignaturaActualizada)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE ASIGNATURA SET AsignaturaNombre = @AsignaturaNombre, Nivel = @Nivel, Grado = @Grado WHERE AsignaturaID = @AsignaturaID", conexion);

                cmd.Parameters.AddWithValue("@AsignaturaID", id);
                cmd.Parameters.AddWithValue("@AsignaturaNombre", asignaturaActualizada.AsignaturaNombre);
                cmd.Parameters.AddWithValue("@Nivel", asignaturaActualizada.Nivel);
                cmd.Parameters.AddWithValue("@Grado", asignaturaActualizada.Grado);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Asignatura actualizada exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Asignatura no encontrada" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```
***Aula***
```csharp
[Route("api/[controller]")]
[ApiController]
public class AulaControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public AulaControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Aula> lista = new List<Aula>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM AULA", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Aula()
                        {
                            AulaID = Convert.ToInt32(rd["AulaID"]),
                            Hora_ClaseInicio = Convert.ToDateTime(rd["Hora_ClaseInicio"]),
                            Numero_de_Aula = Convert.ToInt32(rd["Numero_de_Aula"]),
                            Estado = rd["Estado"].ToString()
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Aula nuevaAula)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO AULA (Hora_ClaseInicio, Numero_de_Aula, Estado) VALUES (@Hora_ClaseInicio, @Numero_de_Aula, @Estado)", conexion);

                cmd.Parameters.AddWithValue("@Hora_ClaseInicio", nuevaAula.Hora_ClaseInicio);
                cmd.Parameters.AddWithValue("@Numero_de_Aula", nuevaAula.Numero_de_Aula);
                cmd.Parameters.AddWithValue("@Estado", nuevaAula.Estado);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Aula agregada exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Aula aulaActualizada)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE AULA SET Hora_ClaseInicio = @Hora_ClaseInicio, Numero_de_Aula = @Numero_de_Aula, Estado = @Estado WHERE AulaID = @AulaID", conexion);

                cmd.Parameters.AddWithValue("@AulaID", id);
                cmd.Parameters.AddWithValue("@Hora_ClaseInicio", aulaActualizada.Hora_ClaseInicio);
                cmd.Parameters.AddWithValue("@Numero_de_Aula", aulaActualizada.Numero_de_Aula);
                cmd.Parameters.AddWithValue("@Estado", aulaActualizada.Estado);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Aula actualizada exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Aula no encontrada" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```

***Horario***
```csharp
[Route("api/[controller]")]
[ApiController]
public class HorarioControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public HorarioControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Horario> lista = new List<Horario>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM HORARIO", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Horario()
                        {
                            HorarioID = Convert.ToInt32(rd["HorarioID"]),
                            DocenteID = Convert.ToInt32(rd["DocenteID"]),
                            AsignaturaID = Convert.ToInt32(rd["AsignaturaID"]),
                            AulaID = Convert.ToInt32(rd["AulaID"]),
                            Hora_ClaseInicio = Convert.ToDateTime(rd["Hora_ClaseInicio"]),
                            Hora_ClaseFin = Convert.ToDateTime(rd["Hora_ClaseFin"])
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Horario nuevoHorario)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO HORARIO (DocenteID, AsignaturaID, AulaID, Hora_ClaseInicio, Hora_ClaseFin) VALUES (@DocenteID, @AsignaturaID, @AulaID, @Hora_ClaseInicio, @Hora_ClaseFin)", conexion);

                cmd.Parameters.AddWithValue("@DocenteID", nuevoHorario.DocenteID);
                cmd.Parameters.AddWithValue("@AsignaturaID", nuevoHorario.AsignaturaID);
                cmd.Parameters.AddWithValue("@AulaID", nuevoHorario.AulaID);
                cmd.Parameters.AddWithValue("@Hora_ClaseInicio", nuevoHorario.Hora_ClaseInicio);
                cmd.Parameters.AddWithValue("@Hora_ClaseFin", nuevoHorario.Hora_ClaseFin);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Horario agregado exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Horario horarioActualizado)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE HORARIO SET DocenteID = @DocenteID, AsignaturaID = @AsignaturaID, AulaID = @AulaID, Hora_ClaseInicio = @Hora_ClaseInicio, Hora_ClaseFin = @Hora_ClaseFin WHERE HorarioID = @HorarioID", conexion);

                cmd.Parameters.AddWithValue("@HorarioID", id);
                cmd.Parameters.AddWithValue("@DocenteID", horarioActualizado.DocenteID);
                cmd.Parameters.AddWithValue("@AsignaturaID", horarioActualizado.AsignaturaID);
                cmd.Parameters.AddWithValue("@AulaID", horarioActualizado.AulaID);
                cmd.Parameters.AddWithValue("@Hora_ClaseInicio", horarioActualizado.Hora_ClaseInicio);
                cmd.Parameters.AddWithValue("@Hora_ClaseFin", horarioActualizado.Hora_ClaseFin);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Horario actualizado exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Horario no encontrado" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```

***Matricula***
```csharp 
[Route("api/[controller]")]
[ApiController]
public class MatriculaControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public MatriculaControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Matricula> lista = new List<Matricula>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM MATRICULA", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Matricula()
                        {
                            MatriculaID = Convert.ToInt32(rd["MatriculaID"]),
                            EstudianteID = Convert.ToInt32(rd["EstudianteID"]),
                            HorarioID = Convert.ToInt32(rd["HorarioID"]),
                            FechaMatricula = Convert.ToDateTime(rd["FechaMatricula"])
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Matricula nuevaMatricula)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO MATRICULA (EstudianteID, HorarioID, FechaMatricula) VALUES (@EstudianteID, @HorarioID, @FechaMatricula)", conexion);

                cmd.Parameters.AddWithValue("@EstudianteID", nuevaMatricula.EstudianteID);
                cmd.Parameters.AddWithValue("@HorarioID", nuevaMatricula.HorarioID);
                cmd.Parameters.AddWithValue("@FechaMatricula", nuevaMatricula.FechaMatricula);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Matrícula agregada exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Matricula matriculaActualizada)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE MATRICULA SET EstudianteID = @EstudianteID, HorarioID = @HorarioID, FechaMatricula = @FechaMatricula WHERE MatriculaID = @MatriculaID", conexion);

                cmd.Parameters.AddWithValue("@MatriculaID", id);
                cmd.Parameters.AddWithValue("@EstudianteID", matriculaActualizada.EstudianteID);
                cmd.Parameters.AddWithValue("@HorarioID", matriculaActualizada.HorarioID);
                cmd.Parameters.AddWithValue("@FechaMatricula", matriculaActualizada.FechaMatricula);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Matrícula actualizada exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Matrícula no encontrada" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```

***Nota***
```csharp
[Route("api/[controller]")]
[ApiController]
public class NotaControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public NotaControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Nota> lista = new List<Nota>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM NOTA", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Nota()
                        {
                            NotaID = Convert.ToInt32(rd["NotaID"]),
                            MatriculaID = Convert.ToInt32(rd["MatriculaID"]),
                            Calificacion = Convert.ToDecimal(rd["Calificacion"])
                        });
                    }
                }
            }

            return StatusCode(StatusCodes.Status200OK, new { response = lista });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPost]
    [Route("Agregar")]
    public IActionResult Agregar([FromBody] Nota nuevaNota)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("INSERT INTO NOTA (MatriculaID, Calificacion) VALUES (@MatriculaID, @Calificacion)", conexion);

                cmd.Parameters.AddWithValue("@MatriculaID", nuevaNota.MatriculaID);
                cmd.Parameters.AddWithValue("@Calificacion", nuevaNota.Calificacion);

                cmd.ExecuteNonQuery();
            }

            return StatusCode(StatusCodes.Status201Created, new { mensaje = "Nota agregada exitosamente" });
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }

    [HttpPut]
    [Route("Actualizar/{id}")]
    public IActionResult Actualizar(int id, [FromBody] Nota notaActualizada)
    {
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();

                var cmd = new SqlCommand("UPDATE NOTA SET MatriculaID = @MatriculaID, Calificacion = @Calificacion WHERE NotaID = @NotaID", conexion);

                cmd.Parameters.AddWithValue("@NotaID", id);
                cmd.Parameters.AddWithValue("@MatriculaID", notaActualizada.MatriculaID);
                cmd.Parameters.AddWithValue("@Calificacion", notaActualizada.Calificacion);

                int filasAfectadas = cmd.ExecuteNonQuery();

                if (filasAfectadas > 0)
                {
                    return StatusCode(StatusCodes.Status200OK, new { mensaje = "Nota actualizada exitosamente" });
                }
                else
                {
                    return StatusCode(StatusCodes.Status404NotFound, new { mensaje = "Nota no encontrada" });
                }
            }
        }
        catch (Exception error)
        {
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = error.Message });
        }
    }
}
```