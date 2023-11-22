```csharp
[Route("api/[controller]")]
[ApiController]
public class EstudianteControllers : ControllerBase
{
    private readonly string cadenaSQl;

    public EstudianteControllers(IConfiguration config)
    {
        cadenaSQl = config.GetConnectionString("DefaultConnection");
    }

    [HttpGet]
    [Route("Lista")]
    public IActionResult Lista()
    {
        List<Estudiante> lista = new List<Estudiante>();
        try
        {
            using (var conexion = new SqlConnection(cadenaSQl))
            {
                conexion.Open();
                var cmd = new SqlCommand("SELECT * FROM ESTUDIANTE", conexion);
                cmd.CommandType = CommandType.Text;

                using (var rd = cmd.ExecuteReader())
                {
                    while (rd.Read())
                    {
                        lista.Add(new Estudiante()
                        {
                            EstudianteID = Convert.ToInt32(rd["EstudianteID"]),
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
            return StatusCode(StatusCodes.Status500InternalServerError, new { respuesta = lista });
        }
    }
```