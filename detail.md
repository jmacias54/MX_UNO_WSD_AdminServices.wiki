detail


[save_item]

obtiene la lista de notas que se encuentran en la tabla  H_Nota


Request :

PUT: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/detail/get_item


response : 
```json
{
    "fcIdContenido": "contenido1",
    "clGaleria": "galeria",
    "clRtfContenido": null,
    "fcAlternativeTextOoyala": "textOoyala",
    "fcContentIdOoyala": null,
    "fcDescripcion": "Insert Test",
    "fcDurationOoyala": null,
    "fcEscribio": "JAMB",
    "fcFileSizeOoyala": null,
    "fcFriendlyUrl": null,
    "fcFuente": null,
    "fcIdCategoria": "aguascalientes",
    "fcIdEstatus": "estatus1",
    "fcIdPcode": "code1",
    "fcIdTipoNota": "nota1",
    "fcIdUsuario": "user1",
    "fcImagen": null,
    "fcKeywords": null,
    "fcLugar": null,
    "fcPlayerIdOoyala": "",
    "fcSourceOoyala": null,
    "fcTitulo": "test",
    "fcVideoYoutube": "https://www.youtube.com/watch?v=a9uAKNFh_Nc",
    "fdFechaModificacion": "2017/11/03 14:01:29",
    "fdFechaPublicacion": "2017/11/03 14:01:29",
    "fiBanInfinitoHome": 0,
    "fiBanMsn": 0,
    "fiBanOtros": 0
}
```








[save_item]

Se inserta la nota en las tablas de N_Nota y H_Nota


Request :

PUT: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/detail/save_item

```json
{
    "fcIdContenido": "contenido1",
    "clGaleria": "galeria",
    "clRtfContenido": null,
    "fcAlternativeTextOoyala": "textOoyala",
    "fcContentIdOoyala": null,
    "fcDescripcion": "Insert Test",
    "fcDurationOoyala": null,
    "fcEscribio": "JAMB",
    "fcFileSizeOoyala": null,
    "fcFriendlyUrl": null,
    "fcFuente": null,
    "fcIdCategoria": "aguascalientes",
    "fcIdEstatus": "estatus1",
    "fcIdPcode": "code1",
    "fcIdTipoNota": "nota1",
    "fcIdUsuario": "user1",
    "fcImagen": null,
    "fcKeywords": null,
    "fcLugar": null,
    "fcPlayerIdOoyala": "",
    "fcSourceOoyala": null,
    "fcTitulo": "test",
    "fcVideoYoutube": "https://www.youtube.com/watch?v=a9uAKNFh_Nc",
    "fdFechaModificacion": "2017/11/03 14:01:29",
    "fdFechaPublicacion": "2017/11/03 14:01:29",
    "fiBanInfinitoHome": 0,
    "fiBanMsn": 0,
    "fiBanOtros": 0
}
```



response : 

1 si se inserto



[/get_item/{idContenido}]

Se obtine un objeto tipo HNota por idContenido


Request :

POST: http://localhost:8080/MX_UNO_WSD_AdminServices/rest/detail/get_item/{idContenido}

response : 

```json
{
    "fcIdContenido": "contenido5",
    "clGaleria": "galeria",
    "clRtfContenido": null,
    "fcAlternativeTextOoyala": "textOoyala",
    "fcContentIdOoyala": null,
    "fcDescripcion": "Insert Test",
    "fcDurationOoyala": null,
    "fcEscribio": "JAMB",
    "fcFileSizeOoyala": null,
    "fcFriendlyUrl": null,
    "fcFuente": null,
    "fcIdCategoria": "aguascalientes",
    "fcIdEstatus": "estatus1",
    "fcIdPcode": "code1",
    "fcIdTipoNota": "nota1",
    "fcIdUsuario": "user1",
    "fcImagen": null,
    "fcKeywords": null,
    "fcLugar": null,
    "fcPlayerIdOoyala": "",
    "fcSourceOoyala": null,
    "fcTitulo": "test",
    "fcVideoYoutube": "https://www.youtube.com/watch?v=a9uAKNFh_Nc",
    "fdFechaModificacion": "2017/11/03 14:01:29",
    "fdFechaPublicacion": "2017/11/03 14:01:29",
    "fiBanInfinitoHome": 0,
    "fiBanMsn": 0,
    "fiBanOtros": 0
}


```






