[/Home](Home)

### API Leads

**[GET] `/Candidates`**
### Descripción

Descripción Esta API se genera para el proyecto de estadías de la Universidad UNID. Los endpoints disponibles son:

#### Response 200
```
{
    "Candidates": [
        {
            "id": 1,
            "name": "ñaul",
            "phone": "9221285523",
            "email": "prueba@hotmail.com",
            "address": "machupichu",
            "created_at": "2024-06-23T01:31:22.000000Z",
            "updated_at": "2024-06-23T01:31:22.000000Z"
        }
    ]
}
```
**[POST] `/Candidates`**

Payload:

```
{
"name":"raul",
"phone":"9221285523",
"email":"prueba@hotmail.com",
"address":"machupichu"
}
```
#### Response 200

```
{
    "message": "Candidate created successfully",
    "Candidates": {
        "name": "raul",
        "phone": "9221285523",
        "email": "prueba@hotmail.com",
        "address": "machupichu",
        "updated_at": "2024-06-25T20:26:26.000000Z",
        "created_at": "2024-06-25T20:26:26.000000Z",
        "id": 5
    }
}
```
#### Response 409 (cuando intentas ingresar un correo existente)


```
{
	"message": "El correo ya está registrado"
}
```
**[DELETE] `/Candidates`**

Payload:

```
http://localhost:8000/candidates/1 <-el id del que se desea eliminar
```

#### Response 200 (si existe el id)

```
{
    "data": "Candidate 1 deleted successfully"
}
```

#### Response 200 (si no existe el id)

```
{
	"error": "Usuario no encontrado"
}
```

**[PUT] `/Candidates`**

Payload:

```
{
    "message": "Candidate created successfully",
    "Candidates": {
        "name": "raul",
        "phone": "9221285523",
        "email": "prueba2@hotmail.com",
        "address": "machupichu",
        "updated_at": "2024-06-25T22:52:56.000000Z",
        "created_at": "2024-06-25T22:52:56.000000Z",
        "id": 14
    }
}
```

#### Response 200

```
{
	"message": "Se actualizó correctamente"
}
```