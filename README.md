Errores detectados y soluciones aplicadas
1. Conexión a la base de datos PostgreSQL
Problema: Las dependencias estaban incorrectas, lo que impedía la conexión.
Solución: Se corrigieron las dependencias en el proyecto y se configuró el archivo application.properties de Spring Boot, especificando cada campo necesario para la conexión a la base de datos.
2. Clase Usuario
Error	Solución
@Entit incompleto	Cambiar por @Entity.
@GeneratedValue(strategy = GenerationType.) incompleto	Definir estrategia: @GeneratedValue(strategy = GenerationType.IDENTITY).
@Colun mal escrito	Corregir a @Column.
Campo contraseña con carácter especial	Cambiar nombre del atributo a 'contrasena' y ajustar getters, setters y constructor.
Faltan getters y setters	Generar métodos de acceso para todos los atributos.
enum TipoUsuario no encontrado	Crear el enum o importarlo si ya existe.
3. Clase Curso
Error	Solución
@I incompleto	Cambiar por @Id.
@Ge(strategy = IDENTITY) incompleto	Corregir a @GeneratedValue(strategy = GenerationType.IDENTITY).
Falta punto y coma en private String nombre	Agregar ';' al final de la línea.
@JoinColumn con punto y coma en la misma línea	Retirar el ';' y colocarlo en la siguiente línea después de la anotación.
Campo Docente docente sin modificador y sin punto y coma	Declarar correctamente: private Docente docente;
Faltan getters y setters	Generar métodos de acceso para todos los atributos.
Falta constructor vacío y con parámetros	Crear ambos constructores para facilitar la instanciación.
Faltan imports	Importar las anotaciones necesarias: import jakarta.persistence.*;

