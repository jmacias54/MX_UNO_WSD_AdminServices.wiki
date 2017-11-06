items


[get_list_items]

Request :

POST: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/items/get_list_items


```json
{
    "type": "imagen",
    "id": "",
    "status": "",
    "limit": 10,
    "page": 2
}



```


response : 


```json

   [
    {
        "id": "d84b97a2-d458-4f75-bfba-5f9cfe13e444",
        "title": "Shelly Island, la isla que se formó frente a Carolina del Norte",
        "description": "La primera vez que fue vista era sólo una pequeña loma de arena.",
        "date": "2017-06-30 07:35:29.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "internacional",
        "descCategories": "Internacional",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "fcde95e6-dc75-4717-a307-3b1b78a2a059",
        "title": "Alemania legaliza el matrimonio homosexual",
        "description": "Se unirá así a los 20 países occidentales que ya legalizaron el matrimonio entre personas del mismo sexo.",
        "date": "2017-06-30 04:33:43.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "internacional",
        "descCategories": "Internacional",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "45f14d86-5b81-4be0-9a9b-2c2e507121a3",
        "title": "JLo revela portada de su nuevo sencillo \"Ni tú ni yo\"",
        "description": "La cantante de 47 años dio a conocer a través de sus redes sociales la imagen.",
        "date": "2017-06-30 03:28:45.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "entretenimiento",
        "descCategories": "Entretenimiento",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "a498432e-4222-414d-a893-618dcfc7e66b",
        "title": "Lindsay Lohan desea festejar su cumple con Britney y Paris",
        "description": "Celebrará sus 31 años en  la isla griega Mykonos.",
        "date": "2017-06-30 02:51:01.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "entretenimiento",
        "descCategories": "Entretenimiento",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "520cd085-79d7-404c-9ae2-bbe2d971196f",
        "title": "Signo positivo la próxima reunión Peña-Trump: Luis Videgaray",
        "description": "Aseguró que será una reunión en la que se revisarán los distintos aspectos de la relación.",
        "date": "2017-06-30 01:53:15.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "nacional",
        "descCategories": "Nacional",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "56c77462-3cda-46ca-8b7b-b1e9bc6bebd5",
        "title": "Niegan alerta epidemiológica por virus coxsackie",
        "description": "Reportan 5 brotes de coxsackie en Querétaro.",
        "date": "2017-06-30 01:42:11.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "nacional",
        "descCategories": "Nacional",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "d00fbb5d-f1ff-46c4-96e6-e7bf802924e7",
        "title": "Lluvias dejan socavón en colonia Granada",
        "description": "Reducen carriles en Laguna de Términos y Mariano Escobedo.",
        "date": "2017-06-30 01:17:20.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "estados",
        "idCategories": "distrito-federal",
        "descCategories": "Ciudad de México",
        "descSection": "Estados",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "902a37a4-e012-44e3-bf5a-9555c3e6fce2",
        "title": "Eduardo Peñalosa Castro rector general de la UAM",
        "description": "Cuenta con el nombramiento de Investigador Nacional del Sistema Nacional de Investigadores.",
        "date": "2017-06-30 00:38:13.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "estados",
        "idCategories": "distrito-federal",
        "descCategories": "Ciudad de México",
        "descSection": "Estados",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "79963d2b-4076-4139-86c2-413497955ea9",
        "title": "Caos e inundaciones otra vez en CDMX por lluvia",
        "description": "Por segundo día consecutivo la capital sufre por encharcamientos.",
        "date": "2017-06-29 18:46:15.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "estados",
        "idCategories": "distrito-federal",
        "descCategories": "Ciudad de México",
        "descSection": "Estados",
        "urlItem": null,
        "status": 0
    },
    {
        "id": "5c2590a6-087c-4a3a-9211-1d073ed518d9",
        "title": "Republicanos aprueban paquete de leyes antiinmigrantes",
        "description": "Se espera que ambos proyectos de ley sean opuestos por los demócratas en el Senado",
        "date": "2017-06-29 18:36:17.0",
        "typeItem": "imagen",
        "image": null,
        "idSection": "noticias",
        "idCategories": "internacional",
        "descCategories": "Internacional",
        "descSection": "Noticias",
        "urlItem": null,
        "status": 0
    }
]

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
