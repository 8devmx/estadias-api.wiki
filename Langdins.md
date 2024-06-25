[/Home](Home)

### API Langdins

**[GET] `/Langdins`**

#### Response 200

```
{
    "Landings": [
        {
            "id": 1,
            "hero": "Bienvenido a nuestra empresa. Descubre nuestros servicios líderes en la industria.",
            "services": "Consultoría, Desarrollo de Software, Soporte Técnico",
            "packages": "Básico, Premium, Enterprise",
            "company_id": "1",
            "created_at": "2024-06-24T01:18:48.000000Z",
            "updated_at": "2024-06-24T01:18:48.000000Z"
        },
        {
            "id": 2,
            "hero": "Bienvenido a nuestra empresa. Descubre nuestros servicios líderes en la industria.",
            "services": "Consultoría, Desarrollo de Software, Soporte Técnico",
            "packages": "Básico, Premium, Enterprise",
            "company_id": "1",
            "created_at": "2024-06-24T01:23:43.000000Z",
            "updated_at": "2024-06-24T01:23:43.000000Z"
        },
        {
            "id": 3,
            "hero": "Bienvenido a nuestra empresa. Descubre nuestros servicios líderes en la industria.",
            "services": "Consultoría, Desarrollo de Software, Soporte Técnico",
            "packages": "Básico, Premium, Enterprise",
            "company_id": "1",
            "created_at": "2024-06-24T01:24:32.000000Z",
            "updated_at": "2024-06-24T01:24:32.000000Z"
        },
    ]
}
```

**[POST] `/Langdins`**

Payload:

```
[POST]/landings
Payload:
{
    "hero": "Bienvenido a nuestra empresa. Descubre nuestros servicios líderes en la industria.",
    "services": "Consultoría, Desarrollo de Software, Soporte Técnico",
    "packages": "Básico, Premium, Enterprise",
    "company_id": "1"
}
```

#### Response 201:

```
{
    "message": "Landing created succesfully",
    "landing": {
        "hero": "Bienvenido a nuestra empresa. Descubre nuestros servicios líderes en la industria.",
        "services": "Consultoría, Desarrollo de Software, Soporte Técnico",
        "packages": "Básico, Premium, Enterprise",
        "company_id": "1",
        "updated_at": "2024-06-24T05:11:46.000000Z",
        "created_at": "2024-06-24T05:11:46.000000Z",
        "id": 14
    }
}
```

**[DELETE] `/Langdins`**

Payload:
```
DELETE: http://localhost:8000/landings/14
```
#### Response:
```
{
    "data": "landing with id 14 deleted successfully"
}
```

**[PUT] `/landings`**
```
PUT: http://localhost:8000/landings/2
```

#### Response 201:
```
{
    "data": "Updated successfully",
    "landing": {
        "id": 2,
        "hero": "Bienvenido a nuestra empresa. Descubre nuestros servicios líderes en la industria.",
        "services": "Consultoría, Desarrollo de Software, Soporte Técnico",
        "packages": "Básico, Premium, Enterprise",
        "company_id": "3",
        "created_at": "2024-06-24T01:23:43.000000Z",
        "updated_at": "2024-06-25T22:51:11.000000Z"
    }
}
```