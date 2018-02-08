# ¿Cómo agregar un producto?
- Crear un archivo .markdown en _products
- Crear un archivo .json en _data/products con el siguiente contenido
```
{
    "img": "acelga.png",
    "precio": {
        "01-02-2017": 2.12,
        "01-11-2016": 2.02,
        "01-05-2017": 2.04,
        "01-07-2017": 2.04,
        "01-08-2017": 2.05,
        "01-01-2017": 2.01,
        "01-06-2017": 2.04,
        "01-04-2017": 2.07,
        "01-10-2017": 2.08,
        "01-12-2016": 2.02,
        "01-03-2017": 2.09,
        "01-09-2017": 2.05
    },
    "time": 4,
    "category": "Verdura",
    "name": "Acelga",
    "description": "Se puede encontrar acelgas de varios colores (rosas, amarillas, blancas...) dependiendo de su variedad. La acelga se adapta bien a cualquier clima, por lo tanto se recolecta durante casi todo el a\u00f1o."
}

```
- Agregar el producto en data/aux/ID_name.csv
- Buscar información de importación/exportación y crear los documentos asociados en: data/products/<nombre_producto>
- Ejecutar el comando _scripts/visualizar17-calendario.py que genera el archivo compilado con la información de los productos en data/seasons/calendario.csv

