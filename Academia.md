Ejemplo de conexiones

```csharp 
 public class ColaboradorConexion : Conexion, IColaboradorServices
 {

     private string selectAll;
     private string insert;
     private string update;

     public ColaboradorConexion()
     {
         selectAll = "SELECT * FROM Colaborador";
         insert = "INSERT INTO Colaborador (Nombre, Edad, Correo, Cedula) VALUES (@Nombre, @Edad, @Correo, @Cedula);";
         update = "UPDATE Colaborador SET Nombre = @Nombre, Edad = @Edad, Correo = @Correo, Cedula = @Cedula WHERE ColaboradorID = @ColaboradorID;";
     }

     public int Add(Colaborador entity)
     {
         parameters = new List<SqlParameter>();
         parameters.Add(new SqlParameter("@Nombre", entity.Nombre));
         parameters.Add(new SqlParameter("@Edad", entity.Edad));
         parameters.Add(new SqlParameter("@Correo", entity.Correo));
         parameters.Add(new SqlParameter("@Cedula", entity.Cedula));

         return ExecuteNonQuery(update);
     }

     public IEnumerable<Colaborador> GetAll()
     {
         var tableResult = ExecuteReader(selectAll);
         var listColaborador = new List<Colaborador>();
         foreach (DataRow item in tableResult.Rows)
         {
             listColaborador.Add(new Colaborador
             {
                 ColaboradorID = Convert.ToInt32(item[0]),
                 Nombre = item[1].ToString(),
                 Edad = Convert.ToInt32(item[2]),
                 Correo = item[5].ToString(),
                 Cedula = item[6].ToString()

             });
         }

         return listColaborador;
     }

     public int Update(Colaborador entity)
     {
         parameters = new List<SqlParameter>();
         parameters.Add(new SqlParameter("@ColaboradorID", entity.ColaboradorID));
         parameters.Add(new SqlParameter("@Nombre", entity.Nombre));
         parameters.Add(new SqlParameter("@Edad", entity.Edad));
         parameters.Add(new SqlParameter("@Correo", entity.Correo));
         parameters.Add(new SqlParameter("@Cedula", entity.Cedula));

         return ExecuteNonQuery(update);
     }
 }
```
Ejemplo de los models 

```csharp
public class ProductsModel
    {
        private int productId;
        private string productName;
        private int suppliersId;
        private int categoryId;
        private string miligram;
        private decimal uniteprice;
        private decimal supplierPrice;
        private int quantity;
        private DateTime discontinued;
        private int stockCritical;

        private ProductsRepository productsRepository;

        private List<ProductsModel> listProducts;

        public EntityState State {  private get; set; }

        public int ProductId { get => productId; set => productId = value;}
        public string ProductName { get => productName; set => productName = value;}
        public int SuppliersId { get => suppliersId; set => suppliersId = value;}
        public int CategoryId {  get => categoryId; set => categoryId = value;}
        public string Miligrams { get => miligram; set => miligram = value;}
        public decimal UnitePrice { get => uniteprice; set => uniteprice = value;}
        public decimal SupplierPrice { get => supplierPrice; set => supplierPrice = value;}
        public int Quantity { get => quantity; set => quantity = value; }
        public DateTime Discontinued { get => discontinued; set => discontinued = value; }
        public int StockCritical { get => stockCritical; set => stockCritical = value; } 

        public ProductsModel()
        {
            productsRepository = new ProductsRepository();
        }

        public string SaveChanges()
        {
            string message = null;

            try
            {
                var productsDataModel = new Products();

                productsDataModel.productId = productId;
                productsDataModel.productName = productName;
                productsDataModel.suppliersId = suppliersId;
                productsDataModel.categoryId = categoryId;
                productsDataModel.miligrams = miligram;
                productsDataModel.uniteprice = uniteprice;
                productsDataModel.supplierPrice = supplierPrice;
                productsDataModel.quantity = quantity;
                productsDataModel.discontinued = discontinued;
                productsDataModel.stocktCritical = stockCritical;

                switch (State)
                {
                    case EntityState.Added:
                        //Ejecutar Reglas comerciales / Calculos
                        productsRepository.Add(productsDataModel);
                        message = "Guardado Correctamente";
                        break;
                    case EntityState.Modified:
                        productsRepository.Adit(productsDataModel);
                        message = "Editado Correctamente";
                        break;
                    case EntityState.Deleted:
                        productsRepository.Remove(productId);
                        message = "Eliminado Correctamente";
                        break;
                }
            } catch ( Exception e)
            {
                System.Data.SqlClient.SqlException sqlEx = e as System.Data.SqlClient.SqlException;
                if (sqlEx != null && sqlEx.Number == 2267)
                    message = "Registro Duplicado";
                else
                    message = e.ToString();
            }

            return message;
        }

        public List<ProductsModel> GetAll()
        {
            var productsDataModel = productsRepository.GetAll();
            listProducts = new List<ProductsModel>();
            foreach (Products item in productsDataModel)
            {
                listProducts.Add(new ProductsModel
                {
                    productId = item.productId,
                    productName = item.productName,
                    suppliersId = item.suppliersId,
                    categoryId = item.categoryId,
                    miligram = item.miligrams,
                    uniteprice = item.uniteprice,
                    supplierPrice = item.supplierPrice,
                    quantity = item.quantity,
                    discontinued = item.discontinued,
                    stockCritical = item.stocktCritical

                });
            }
            return listProducts;
        }
    }
```

Consultas para los métodos Docentes

```sql 
INSERT INTO Docente (Nombre, Edad, Celular, Correo, Direccion, Cedula)
                    VALUES (@Nombre, @Edad, @Celular, @Correo, @Direccion, @Cedula);

UPDATE Docente
                        SET Nombre = @Nombre, Edad = @Edad, Celular = @Celular, Correo = @Correo, Direccion = @Direccion, Cedula = @Cedula
                        WHERE DocenteID = @DocenteID;
```
Consultas para los métodos Asignatura

```sql

INSERT INTO Asignatura (AsignaturaNombre, Nivel, Grado)
            VALUES (@AsignaturaNombre, @Nivel, @Grado);

UPDATE Asignatura
                SET AsignaturaNombre = @AsignaturaNombre, Nivel = @Nivel, Grado = @Grado
                WHERE AsignaturaID = @AsignaturaID;
```
Consultas para los métodos Aula

```sql 

INSERT INTO Aula (Hora_ClaseInicio, Hora_ClaseFin, Numero_de_Aula, Estado)
    VALUES (@Hora_ClaseInicio, @Hora_ClaseFin, @Numero_de_Aula, @Estado);

UPDATE Aula
    SET
        Hora_ClaseInicio = @Hora_ClaseInicio,
        Hora_ClaseFin = @Hora_ClaseFin,
        Estado = @Estado
    WHERE AulaID = @AulaID;

```
Consultas para los métodos Matricula 

```sql
INSERT INTO Matricula (EstudianteID, HorarioID, FechaMatricula)
    VALUES (@EstudianteID, @HorarioID, @FechaMatricula);
```

Consultas para los métodos Nota 
```sql 
INSERT INTO Nota (MatriculaID, Calificacion)
    VALUES (@MatriculaID, @Calificacion);
```
