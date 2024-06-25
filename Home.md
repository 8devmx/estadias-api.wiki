Welcome to the estadias-api wiki!


### Descripción

Esta API se genera para el proyecto de estadías de la Universidad UNID. Los endpoints disponibles son:

1. /users
2. /leads
3. /errores


### API Leads

**[GET] `/leads`**

#### Response 200

```
{
    "leads": [
        {
          "id": 1,
          "name": "Kaworu",
          "phone": "54468",
          "mail": "KAWORU@gmail.com",
          "state": "cancun",
          "city": "squintanaroo",
          "source": "Facebook",
          "interest": "Vacantes",
          "message": "lol",
          "status": 1,
          "company_id": 5,
          "created_at": "2024-06-05T01:23:27.000000Z",
          "updated_at": "2024-06-25T08:19:28.000000Z"
        }
    ]
}
```

**[POST] `/leads`**

Payload:

```
{
    "name": "Abraham Pech Prueba",
    "phone": "9981442341",
    "mail": "abraham@unid.mx",
    "state": "Quintana Roo",
    "city": "Cancún",
    "source": "Facebook",
    "interest": "Vacantes",
    "message": "Este es un mensaje de prueba",
    "status": "1",
    "company_id": "1"
}
```

#### Response 200

```
{
  "message": "Lead se creo exitosamente",
  "lead": {
	"name": "dadyy",
	"phone": "123456789",
	"mail": "dadyy1@gmail.com",
	"state": "cancun quintanarroo",
	"city": "squintanaroo",
	"source": "Facebook",
	"interest": "Vacantes",
	"message": "hello word",
	"status": "1",
	"company_id": "5",
	"updated_at": "2024-06-25T09:17:15.000000Z",
	"created_at": "2024-06-25T09:17:15.000000Z",
	"id": 21
}
```
#### Response 409 (cuando intentas ingresar un correo existente)


```
{
	"message": "El correo ya está registrado"
}
```
**[DELETE] `/leads`**

Payload:

```
http://localhost:8000/leads/20 <-el id del que se desea eliminar
```

#### Response 200 (si existe el id)

```
{
	"message": "El usuario 20 se ha eliminado exitosamente"
}
```

#### Response 200 (si no existe el id)

```
{
	"error": "Usuario no encontrado"
}
```

**[PUT] `/leads`**

Payload:

```
{
	"name": "Kaworu",
	"thone": "54468",
	"mail": "KAWORU@gmail.com",
	"state": "cancun",
	"city": "squintanaroo",
	"source": "Facebook",
	"interest": "Vacantes",
	"message": "lol",
	"status": "1",
	"company_id": "5"
}
```
**Advertencia:**
no he cambiado thone por phone en el metodo PUT

#### Response 200

```
{
	"message": "Se actualizó correctamente"
}
```
