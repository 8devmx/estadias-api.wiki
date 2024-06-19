Welcome to the estadias-api wiki!


### Descripción

Esta API se genera para el proyecto de estadías de la Universidad UNID. Los endpoints disponibles son:

1. /users
2. /leads


### API Leads

**[GET] `/leads`**

#### Response 200

```
{
    "leads": [
        {
            "id": 1,
            "name": "Abraham Pech",
            "thone": "9981442341",
            "mail": "abraham@unid.mx",
            "state_id": "Quintana Roo",
            "city": "Cancún",
            "sources_id": "Facebook",
            "interest_id": "Vacantes",
            "message": "Este es un mensaje de prueba",
            "status_id": "active",
            "company_id": "1",
            "created_at": "2024-06-19T00:15:46.000000Z",
            "updated_at": "2024-06-19T00:15:46.000000Z"
        },
        {
            "id": 2,
            "name": "Abraham Pech Prueba",
            "thone": "9981442341",
            "mail": "abraham@unid.mx",
            "state_id": "Quintana Roo",
            "city": "Cancún",
            "sources_id": "Facebook",
            "interest_id": "Vacantes",
            "message": "Este es un mensaje de prueba",
            "status_id": "active",
            "company_id": "1",
            "created_at": "2024-06-19T00:23:46.000000Z",
            "updated_at": "2024-06-19T00:23:46.000000Z"
        },
        {
            "id": 3,
            "name": "Abraham Pech Prueba",
            "thone": "9981442341",
            "mail": "abraham@unid.mx",
            "state_id": "Quintana Roo",
            "city": "Cancún",
            "sources_id": "Facebook",
            "interest_id": "Vacantes",
            "message": "Este es un mensaje de prueba",
            "status_id": "active",
            "company_id": "1",
            "created_at": "2024-06-19T00:31:40.000000Z",
            "updated_at": "2024-06-19T00:31:40.000000Z"
        }
    ]
}
```

**[POST] `/leads`**

Payload:

```
{
    "name": "Abraham Pech Prueba",
    "thone": "9981442341",
    "mail": "abraham@unid.mx",
    "state_id": "Quintana Roo",
    "city": "Cancún",
    "sources_id": "Facebook",
    "interest_id": "Vacantes",
    "message": "Este es un mensaje de prueba",
    "status_id": "active",
    "company_id": "1"
}
```

#### Response 200

```
{
    "message": "Lead created successfully",
    "leads": {
        "name": "Abraham Pech Prueba",
        "thone": "9981442341",
        "mail": "abraham@unid.mx",
        "state_id": "Quintana Roo",
        "city": "Cancún",
        "sources_id": "Facebook",
        "interest_id": "Vacantes",
        "message": "Este es un mensaje de prueba",
        "status_id": "active",
        "company_id": "1",
        "updated_at": "2024-06-19T00:31:40.000000Z",
        "created_at": "2024-06-19T00:31:40.000000Z",
        "id": 3
    }
}

```
