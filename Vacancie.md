[/Home](Home)

### API Leads

*[GET] /Vacancies*
### Descripción

Descripción Esta API se genera para el proyecto de estadías de la Universidad UNID. Los endpoints disponibles son:

#### Response 200
```
{
    "vacancies": [
        {
            "id": 2,
            "state": "Quintana Roo",
            "category": "Atención al Cliente",
            "title": "UNID",
            "company_id": "1",
            "description": "Esta es una descripción de prueba",
            "type": "Medio tiempo",
            "created_at": "2024-06-25T22:51:33.000000Z",
            "updated_at": "2024-06-25T22:51:33.000000Z"
        }
    ]
}
```
*[POST] /Vacancies*

Payload:

```
{
    "state": "Quintana Roo",
    "category": "Auxiliar Contable",
    "title": "UNID",
    "company_id": "2",
    "description": "Esta es una descripción de prueba",
    "type": "Tiempo completo"
}
```
#### Response 200
```

{
    "message": "Vacancie created successfully",
    "vacancies": {
        "state": "Quintana Roo",
        "category": "Auxiliar Contable",
        "title": "UNID",
        "company_id": "2",
        "description": "Esta es una descripción de prueba",
        "type": "Tiempo Completo",
        "updated_at": "2024-06-25T23:06:46.000000Z",
        "created_at": "2024-06-25T23:06:46.000000Z",
        "id": 4
    }
}
```
#### Response 409 (cuando intentas ingresar un correo existente)

```

{
	"message": "El correo ya está registrado"
}
```
*[DELETE] /Vacancies*

Payload:

```
http://localhost:8000/Vacancies/1 <-el id del que se desea eliminar
```

#### Response 200 (si existe el id)
```

{
    "data": "Vacancies 1 deleted successfully"
}

```
#### Response 200 (si no existe el id)
```

{
	"error": "Usuario no encontrado"
}

```
*[PUT] /Vacancie*

Payload:
```

{
    "message": "Vacancie created successfully",
    "vacancies": {
        "state": "Quintana Roo",
        "category": "Auxiliar Contable",
        "title": "UNID",
        "company_id": "2",
        "description": "Esta es una descripción de prueba",
        "type": "Tiempo Completo",
        "updated_at": "2024-06-25T23:06:46.000000Z",
        "created_at": "2024-06-25T23:06:46.000000Z",
        "id": 4
    }
}

```
#### Response 200
```

{
	"message": "Se actualizó correctamente"
}
```