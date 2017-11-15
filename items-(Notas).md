items


[get_list_items]

Request :

POST: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/items/get_list_items


```json
{
  "type": "seccion",
  "id": "noticias",
  "status": "",
  "limit": 10,
  "page": 1
}



```


response : 


```json

   {
    "lista": [
        {
            "id": "001348e4-42b9-4caf-9eca-cd78ab0ef887",
            "title": "Test Nota 01",
            "description": "Descripción Test Nota 01",
            "date": "2017-11-15 12:36:23.0",
            "typeItem": "imagen",
            "image": "/imagenes/105316-Principal.jpg",
            "idSection": "noticias",
            "idCategories": "nacional",
            "descCategories": "Nacional",
            "descSection": "Noticias",
            "urlItem": "test-nota-01",
            "status": "PUB"
        },
        {
            "id": "002c9241-777f-45b9-b13d-de9502fe0528",
            "title": "Titulo de la nota test 5",
            "description": "Descripción de la nota 5",
            "date": "2017-11-15 12:36:23.0",
            "typeItem": "imagen",
            "image": "105370-Principal.jpg",
            "idSection": "noticias",
            "idCategories": "negocios",
            "descCategories": "Negocios",
            "descSection": "Noticias",
            "urlItem": "test-nota-5",
            "status": "PUB"
        }
    ]
}
```

[get_list_items_search]

Request :

POST: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/items/get_list_items_search


```json
{
    "type": "infografia",
    "id": "tlaxcala",
    "status": null,
    "title": "Tlaxcala facilita a migrantes ingreso al sistema educativo"
    "limit": 10,
    "page": 1
}

```


response : 


```json

   [
    {
        "id": "000ed99e-c939-43ab-9784-733daaa622bd",
        "title": "Mejorarán embarcaciones de pescadores en Tlaxcala",
        "description": "Con una inversión de 96 mil pesos.",
        "date": "2017-04-25 13:30:21.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "estados",
        "idCategories": "tlaxcala",
        "descCategories": "Tlaxcala",
        "descSection": "Estados",
        "urlItem": null,
        "status": 0
    }
]

```



[get_list_items_filter]

Request :

POST: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/items/get_list_items_filter


```json
{
    "type": "infografia",
    "id": "deportes",
    "status": null,
    "dateFrom": "2017-04-25",
    "dateTo": "2017-11-06",
    "limit": 15,
    "page": 3
}

```


response : 


```json

   [
    {
        "id": "000ed99e-c939-43ab-9784-733daaa622bd",
        "title": "Mejorarán embarcaciones de pescadores en Tlaxcala",
        "description": "Con una inversión de 96 mil pesos.",
        "date": "2017-04-25 13:30:21.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "estados",
        "idCategories": "tlaxcala",
        "descCategories": "Tlaxcala",
        "descSection": "Estados",
        "urlItem": null,
        "status": 0
    }
]

```
