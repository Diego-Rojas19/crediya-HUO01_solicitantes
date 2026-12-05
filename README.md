# CrediYa - Microservicio de AutenticaciÃ³n

## DescripciÃ³n

Microservicio desarrollado para la GuÃ­a 286, correspondiente a la HU-001: Registro de solicitantes.

Permite registrar solicitantes mediante un endpoint REST, validar la informaciÃ³n recibida y almacenar los datos en una base de datos H2.

## TecnologÃ­as utilizadas

- Java 21
- Spring Boot 4.2.0
- Maven
- Spring Data JPA
- Hibernate
- Base de datos H2
- Git y GitHub

## Arquitectura

El proyecto utiliza arquitectura hexagonal, organizada de la siguiente manera:

- `domain/model`: contiene el modelo de dominio.
- `domain/port`: define los contratos de persistencia.
- `domain/usecase`: contiene la lÃ³gica del caso de uso.
- `infrastructure/configuration`: configuraciÃ³n de dependencias.
- `infrastructure/drivenadapter`: implementaciÃ³n de persistencia con JPA.
- `infrastructure/entrypoint/controller`: controladores REST y manejo de excepciones.
- `infrastructure/entrypoint/dto`: objetos para recibir las solicitudes.

## Funcionalidad implementada

**HU-001: Registro de solicitantes**

Endpoint:

`POST /api/v1/usuarios`

Permite registrar los siguientes datos:

- Nombres
- Apellidos
- Fecha de nacimiento
- DirecciÃ³n
- TelÃ©fono
- Correo electrÃ³nico
- Salario base

## Validaciones

- Nombres y apellidos obligatorios.
- Correo electrÃ³nico obligatorio y con formato vÃ¡lido.
- No se permiten correos electrÃ³nicos duplicados.
- Salario obligatorio.
- Salario mÃ­nimo: 0.
- Salario mÃ¡ximo: 15.000.000.

## Ejemplo de solicitud

```json
{
  "nombres": "Carlos Andres",
  "apellidos": "Rodriguez Perez",
  "fechaNacimiento": "1998-05-15",
  "direccion": "Calle 10 # 20-30",
  "telefono": "3001234567",
  "correoElectronico": "carlos.rodriguez@gmail.com",
  "salarioBase": 2500000
}
```

## Respuestas HTTP

- `201 Created`: solicitante registrado correctamente.
- `400 Bad Request`: informaciÃ³n invÃ¡lida o campos obligatorios faltantes.
- `409 Conflict`: correo electrÃ³nico duplicado.
- `500 Internal Server Error`: error interno del servidor.

## ConfiguraciÃ³n y ejecuciÃ³n

Requisitos:
- Java 21 instalado.

Desde la raÃ­z del proyecto, ejecutar en PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

El microservicio se ejecuta en:

`http://localhost:8081`

## Base de datos

Se utiliza H2 en modo archivo para conservar los registros entre reinicios.

Consola H2:

`http://localhost:8081/h2-console`

ConfiguraciÃ³n:

- JDBC URL: `jdbc:h2:file:./data/crediya_db`
- Usuario: `sa`
- ContraseÃ±a: vacÃ­a.

## Pruebas realizadas

- Registro correcto de solicitantes.
- ValidaciÃ³n de campos obligatorios.
- ValidaciÃ³n del formato del correo.
- DetecciÃ³n de correos duplicados.
- ValidaciÃ³n del salario mÃ­nimo y mÃ¡ximo.
- Rechazo de salarios negativos.
- VerificaciÃ³n de respuestas HTTP.
- Consulta de registros en H2.
- VerificaciÃ³n de persistencia despuÃ©s de reiniciar el microservicio.

## Repositorio

https://github.com/Diego-Rojas19/crediya-autenticacion-diego

**Proyecto:** CrediYa - Registro de solicitantes  
**Historia de usuario:** HU-001  
**GuÃ­a:** 286