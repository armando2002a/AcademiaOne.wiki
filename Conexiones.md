*Docentes*

```csharp 
public class DocenteConexion : Conexion, IDocenteServices
{
    private string selectAll;
    private string insert;
    private string update;
	
	public DocenteConexion()
	{
		selectAll = "SELECT * FROM Docente"
		insert = "INSERT INTO Docente (Nombre, Edad, Celular, Correo, Direccion, Cedula) VALUES (@Nombre, @Edad, @Celular, @Correo, @Direccion, @Cedula);"
		update = "UPDATE Docente SET Nombre = @Nombre, Edad = @Edad, Celular = @Celular, Correo = @Correo, Direccion = @Direccion, Cedula = @Cedula WHERE DocenteID = @DocenteID;"
	}
	
	public int Add(Docente entity)
	{
	parameters = new List<SqlParameter>();
        parameters.Add(new SqlParameter("@Nombre", entity.Nombre));
        parameters.Add(new SqlParameter("@Edad", entity.Edad));
	parameters.Add(new SqlParameter("@Celular", entity.Celular));
        parameters.Add(new SqlParameter("@Correo", entity.Correo));
	parameters.Add(new SqlParameter("@Direccion", entity.Direccion));
        parameters.Add(new SqlParameter("@Cedula", entity.Cedula));

        return ExecuteNonQuery(insert);
	}
	
	public IEnumerable<Docente> GetAll()
    {
		var tableResult = ExecuteReader(selectAll);
        var listDocente = new List<Docente>();
		foreach (DataRow item in tableResult.Rows)
        {
			listDocente.Add(new Colaborador
			{
				DocenteID = Convert.ToInt32(item[0]),
				Nombre = item[1].ToString(),
				Edad = Convert.ToInt32(item [2]),
				Celular = item[3].ToString(),
				Correo = item[4].ToString(),
				Direccion = item[5].ToString(),
				Cedula = item[6].ToString()
			});
		}
		
		return listDocente;
	}
	
	public int Update(Docente entity)
    {
        parameters = new List<SqlParameter>();
        parameters.Add(new SqlParameter("@DocenteID", entity.DocenteID));
        parameters.Add(new SqlParameter("@Nombre", entity.Nombre));
        parameters.Add(new SqlParameter("@Edad", entity.Edad));
	parameters.Add(new SqlParameter("@Celular", entity.Celular));
        parameters.Add(new SqlParameter("@Correo", entity.Correo));
	parameters.Add(new SqlParameter("@Direccion", entity.Direccion));
        parameters.Add(new SqlParameter("@Cedula", entity.Cedula));

        return ExecuteNonQuery(update);
    }
	
}
```
*Asignatura*
```csharp
public class AsignaturaConexion : Conexion, IAsignaturaServices
{
	private string selectAll;
    private string insert;
    private string update;
	
	public AsignaturaConexion()
	{
		selectAll = "SELECT * FROM Asignatura"
		insert = "INSERT INTO Asignatura (AsignaturaNombre, Nivel, Grado) VALUES (@AsignaturaNombre, @Nivel, @Grado);"
		update = "UPDATE Asignatura SET AsignaturaNombre = @AsignaturaNombre, Nivel = @Nivel, Grado = @Grado WHERE AsignaturaID = @AsignaturaID;"
	}
	
	public int Add(Asignatura entity)
	{
	parameters = new List<SqlParameter>();
        parameters.Add(new SqlParameter("@AsignaturaNombre", entity.Nombre));
        parameters.Add(new SqlParameter("@Nivel", entity.Nivel));
	parameters.Add(new SqlParameter("@Grado", entity.Grado));

        return ExecuteNonQuery(insert);
	}
	
	public IEnumerable<Asignatura> GetAll()
    {
		var tableResult = ExecuteReader(selectAll);
        var listAsignatura = new List<Asignatura>();
		foreach (DataRow item in tableResult.Rows)
        {
			listDocente.Add(new Asignatura
			{
				AsignaturaID = Convert.ToInt32(item[0]),
				AsignaturaNombre = item[1].ToString(),
				Nivel = Convert.ToInt32(item [2]),
				Grado = item[3].ToString()
				
			});
		}
		
		return listAsignatura;
	}
	
	public int Update(Asignatura entity)
    {
        parameters = new List<SqlParameter>();
        parameters.Add(new SqlParameter("@AsignaturaID", entity.AsignaturaID));
        parameters.Add(new SqlParameter("@Nivel", entity.Nivel));
        parameters.Add(new SqlParameter("@Grado", entity.Grado));

        return ExecuteNonQuery(update);
    }
}
```

***Matricula***

```csharp
public class MatriculaConexion : Conexion, IMatriculaServices
{
    private string selectAll;
    private string insert;
    private string update;
	
	public AsignaturaConexion()
	{
		selectAll = "SELECT * FROM Matricula"
		insert = "INSERT INTO Matricula (EstudianteID, HorarioID, FechaMatricula) VALUES (@EstudianteID, @HorarioID, @FechaMatricula);"
	}
	
	public int Add(Matricula entity)
	{
	parameters = new List<SqlParameter>();
        parameters.Add(new SqlParameter("@HorarioID", entity.HorarioID));
        parameters.Add(new SqlParameter("@FechaMatricula", entity.FechaMatricula));

        return ExecuteNonQuery(insert);
	}
	
	public IEnumerable<Matricula> GetAll()
    {
	var tableResult = ExecuteReader(selectAll);
        var listMatricula = new List<Matricula>();
		foreach (DataRow item in tableResult.Rows)
        {
			listMatricula.Add(new Matricula
			{
				MatriculaID = Convert.ToInt32(item[0]),
				HorarioID = item[1].ToString(),
				FechaMatricula = Convert.ToInt32(item [2])
				
			});
		}
		
		return listMatricula;
	}
}
```
***Models***

```csharp 

public class EstudianteModels
    {
        private int EstudianteID;
        private string Nombre;
        private int Edad;
        private string Direccion;
        private string Celular;
        private string Correo;
        private string Cedula;

        private EstudianteConexion estudianteConexion;

        private List<EstudianteModels> listEstudiantes;

        public Estado State {  private get; set; }

        public int EstudianteID { get => estudianteId; set => estudianteId = value;}
        public string Nombre { get => nombre; set => nombre = value;}
        public int Edad { get => suppliersId; set => suppliersId = value;}
        public string Direccion {  get => categoryId; set => categoryId = value;}
        public string Celular { get => miligram; set => miligram = value;}
        public string Correo { get => uniteprice; set => uniteprice = value;}
        public string Cedula { get => supplierPrice; set => supplierPrice = value;}
       

        public EstudianteModels()
        {
            estudianteConexion = new EstudianteConexion();
        }
}
```