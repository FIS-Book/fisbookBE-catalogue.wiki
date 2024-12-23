# Tabla de Contenidos
1. [Endpoints para la Gestión de Libros](#endpoints-para-la-gestión-de-libros-en-la-biblioteca)
   - [Libro por ISBN](##libro-por-isbn)
   - [Libros con Filtros Opcionales](##libros-con-filtro-opcional)
   - [Libros Destacados](##libros-destacados)
   - [Libros Recientes](##libros-recientes)
   - [Estadísticas](##estadísticas)
   - [Actualizar Total de Descargas](##actualizar-total-de-descargas)
   - [Actualizar Total de Listas de Lectura](##actualizar-total-de-listas-de-lecturas)
2. [Endpoints para Usuarios Administradores](##endpoints-para-usuarios-con-rol-de-administrador)
   - [Crear Libro](##crear-libro)
   - [Actualizar Libro](##actualizar-libro)
   - [Borrar Libro](##borrar-libro)

# Endpoints para la gestión de libros en la biblioteca
## **Libro por ISBN**: Endpoint para buscar un libro por su ISBN.
```
GET /api/v1/books/isbn/{isbn}

Parámetros : ISBN del libro en formato ISBN-10 o ISBN-13.

Respuesta:
{
   "isbn": "9788491293552",
   "title": "El cuco de cristal",
   "author": "Javier Castillo",
   "publicationYear": 2024,
    "description": "Nueva York, 2017. Cora Merlo, médico residente de primer año, sufre un infarto fulminante que la obliga a un trasplante de corazón. Aún convaleciente la joven recibe la visita de una extraña mujer con una enigmática oferta: pasar unos días en Steelville, un pequeño pueblo de interior, para conocer la vida de su hijo Charles, el donante de su corazón. Cora se adentra así en un hogar lleno de secretos, en un misterio que se extiende durante veinte años y en un pueblo hermético en el que, justo el día de su llegada, desaparece un bebé en un parque público.",
    "language": "es",
    "totalPages": 488,
    "categories": [
        "Thrillers",
        "Suspense"
    ],
    "featuredType": "bestSeller",
    "downloadCount": 2,
    "totalRating": 0,
    "totalReviews": 10,
    "inReadingLists": 2,
    "coverImage": "https://covers.openlibrary.org/b/isbn/9788491293552-L.jpg"
}
```

### _Errores comunes_
```
400 
{
    "error": "Invalid ISBN format. Must be ISBN-10 or ISBN-13."
}
```
```
404 
{
    "error": "Book not found"
}
```
```
500 
{
    "error": "Unexpected server error occurred"
}
```

## **Libros con filtro opcional**: Endpoint para buscar libros con filtros opcionales. Puede filtrar por título, autor, año de publicación, categoría, idioma y tipo destacado.
```
GET /api/v1/books?author=bebi

Parámetros : title, author, publicationYear, category, language, featuredType

Respuesta:
 {
        "isbn": "9788408194453",
        "title": "Memorias de una salvaje",
        "author": "Bebi Fernández",
        "publicationYear": 2018,
        "description": "España. Año 2017. Tras el asesinato de su padre, una chica de diecinueve años es obligada a compaginar sus estudios universitarios con el trabajo en la recepción de un club de alterne clandestino y a internarse en una de las mayores organizaciones criminales de Europa. La necesidad de defenderse la llevará hasta el club de boxeo de un joven al que la violencia de género también le ha marcado la vida. Pronto las luces de neón comenzarán a parpadear dentro de una historia donde nada es lo que parece.",
        "language": "es",
        "totalPages": 464,
        "categories": [
            "Crime novels",
            "Contemporary romance "
        ],
        "featuredType": "none",
        "downloadCount": 0,
        "totalRating": 0,
        "totalReviews": 0,
        "inReadingLists": 0,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788408194453-L.jpg"
    }
```
### _Errores comunes_
```
400 
{
    "error": "Invalid query parameters provided."
}
```
```
404 
{
    "error": "No results found for the given search criteria"
}
```
```
500 
{
    "error": "Unexpected error while performing search"
}
```

## **Libros destacados**: Endpoint para obtener todos los libros destacados cuyo tipo no sea «ninguno».
```
GET /api/v1/books/featured

Respuesta:
{
        "isbn": "9788408227120",
        "title": "La vida desnuda",
        "author": "Mónica Carrillo",
        "publicationYear": 2020,
        "description": "Una llamada de teléfono lo cambió todo. Cuando Gala emprende el viaje para despedirse de su abuela Rosario no puede imaginar que pronto descubrirá que nada es lo que parece en su familia: a pesar de las apariencias, o precisamente por ellas, todos tienen una vida pública que muestran al mundo, una vida privada reservada para unos pocos y una vida secreta que permanece oculta para todos. Poco a poco, Gala irá destapando las distintas capas que envuelven a sus padres, a su hermano Mauro y a su tía Julia. Y en la cima de tantos descubrimientos hallará aquello que siempre buscó y que se le resistía: el amor sin condiciones.",
        "language": "es",
        "totalPages": 288,
        "categories": [
            "Fiction"
        ],
        "featuredType": "awardWinner",
        "downloadCount": 0,
        "totalRating": 0,
        "totalReviews": 0,
        "inReadingLists": 0,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788408227120-L.jpg"
}
```
### _Errores comunes_
```
400 
{
    "error": "No featured books found."
}
```
```
500 
{
    "error": "Unexpected error while fetching featured books"
}
```

## **Libros recientes**: Endpoint para obtener los 10 libros más recientes, ordenados por año de publicación en orden descendente.
```
GET /api/v1/books/latest

Respuesta:
{
        "isbn": "9788491293552",
        "title": "El cuco de cristal",
        "author": "Javier Castillo",
        "publicationYear": 2024,
        "description": "Nueva York, 2017. Cora Merlo, médico residente de primer año, sufre un infarto fulminante que la obliga a un trasplante de corazón. Aún convaleciente la joven recibe la visita de una extraña mujer con una enigmática oferta: pasar unos días en Steelville, un pequeño pueblo de interior, para conocer la vida de su hijo Charles, el donante de su corazón. Cora se adentra así en un hogar lleno de secretos, en un misterio que se extiende durante veinte años y en un pueblo hermético en el que, justo el día de su llegada, desaparece un bebé en un parque público.",
        "language": "es",
        "totalPages": 488,
        "categories": [
            "Thrillers",
            "Suspense"
        ],
        "featuredType": "bestSeller",
        "downloadCount": 2,
        "totalRating": 0,
        "totalReviews": 10,
        "inReadingLists": 2,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788491293552-L.jpg"
}
```
### _Errores comunes_
```
404 
{
    "error": "No books found."
}
```
```
500 
{
    "error": "Internal server error. Please try again later."
}
```

## **Estadísticas**: Endpoint para obtener estadísticas sobre la colección de libros, incluido el total de libros, el número de autores, el género más popular y el autor más prolífico.
```
GET /api/v1/books/stats

Respuesta:
{
    "success": true,
    "data": {
        "totalBooks": 40,
        "authors": 25,
        "mostPopularGenre": "Fiction",
        "mostProlificAuthor": "Ken Follett"
    }
}

```
### _Errores comunes_
```
500 
{
    "error": "Error fetching book stats."
}
```

## **Actualizar total de descargas**: Endpoint para actualizar el recuento de descargas de un libro específico identificado por su ISBN.
```
PATCH /api/v1/books/{isbn}/downloads

Body : 
{
    "downloadCount": 2
}

Respuesta:
{
    "message": "Book download count updated successfully.",
    "book": {
        "isbn": "9788491293552",
        "title": "El cuco de cristal",
        "author": "Javier Castillo",
        "publicationYear": 2024,
        "description": "Nueva York, 2017. Cora Merlo, médico residente de primer año, sufre un infarto fulminante que la obliga a un trasplante de corazón. Aún convaleciente la joven recibe la visita de una extraña mujer con una enigmática oferta: pasar unos días en Steelville, un pequeño pueblo de interior, para conocer la vida de su hijo Charles, el donante de su corazón. Cora se adentra así en un hogar lleno de secretos, en un misterio que se extiende durante veinte años y en un pueblo hermético en el que, justo el día de su llegada, desaparece un bebé en un parque público.",
        "language": "es",
        "totalPages": 488,
        "categories": [
            "Thrillers",
            "Suspense"
        ],
        "featuredType": "bestSeller",
        "downloadCount": 2,
        "totalRating": 0,
        "totalReviews": 10,
        "inReadingLists": 2,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788491293552-L.jpg"
    }
}
```
### _Errores comunes_
```
400
{
    "error": "Invalid ISBN format. Must be ISBN-10 or ISBN-13."
}
```
```
404
{
    "error": "Book not found."
}
```
```
500 
{
    "error": "Unexpected error while updating download count."
}
```

## **Actualizar total de listas de lecturas**: Endpoint para actualizar el recuento total de listas de lectura de un libro específico identificado por su ISBN.
```
PATCH /api/v1/books/{isbn}/readingLists

Body : 
{
    "inReadingLists": 2
}

Respuesta:
{
    "message": "Book total reading lists updated successfully.",
    "book": {
        "isbn": "9788491293552",
        "title": "El cuco de cristal",
        "author": "Javier Castillo",
        "publicationYear": 2024,
        "description": "Nueva York, 2017. Cora Merlo, médico residente de primer año, sufre un infarto fulminante que la obliga a un trasplante de corazón. Aún convaleciente la joven recibe la visita de una extraña mujer con una enigmática oferta: pasar unos días en Steelville, un pequeño pueblo de interior, para conocer la vida de su hijo Charles, el donante de su corazón. Cora se adentra así en un hogar lleno de secretos, en un misterio que se extiende durante veinte años y en un pueblo hermético en el que, justo el día de su llegada, desaparece un bebé en un parque público.",
        "language": "es",
        "totalPages": 488,
        "categories": [
            "Thrillers",
            "Suspense"
        ],
        "featuredType": "bestSeller",
        "downloadCount": 2,
        "totalRating": 0,
        "totalReviews": 10,
        "inReadingLists": 2,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788491293552-L.jpg"
    }
}
```
### _Errores comunes_
```
400
{
    "error": "Invalid ISBN format. Must be ISBN-10 or ISBN-13."
}
```
```
404
{
    "error": "Book not found."
}
```
```
500 
{
    "error": "Unexpected error while total reading lists."
}
```

# Endpoints para usuarios con rol de administrador
## **Crear libro**: Endpoint para añadir un nuevo libro al catálogo.
```
POST /api/v1/books

Body : 
{
    "isbn": 9788408114512,
    "title": "¡Buenos días, princesa!",
    "author": "Blue Jeans",
    "publicationYear": "2016",
    "description": "Han pasado algo más de dos años en la vida de los chicos que forman “el club de los incomprendidos”. Sin embargo, hasta el momento, su amistad ha podido con todo y con todos. Raúl, se ha convertido en un atractivo joven y en un líder nato; Valeria, derrocha simpatía por donde pisa, aunque no ha vencido del todo a su timidez; Eli, es la que más se ha transformado de todos y se los lleva de calle; María, vigila y sueña tras sus gafas de pasta de color azul; Bruno, no consigue olvidar lo que siente y en lo más profundo de su corazón espera ser correspondido; y Ester, es la nuera que toda madre querría tener aunque no es tan inocente como todos piensan.",
    "language": "es",
    "totalPages": 544,
    "categories": [
        "Romance",
        "Contemporary fiction "
    ],
    "featuredType": "bestSeller"
}

Respuesta:
{
    "message": "Book created successfully",
    "book": {
        "isbn": "9788408114512",
        "title": "¡Buenos días, princesa!",
        "author": "Blue Jeans",
        "publicationYear": 2016,
        "description": "Han pasado algo más de dos años en la vida de los chicos que forman “el club de los incomprendidos”. Sin embargo, hasta el momento, su amistad ha podido con todo y con todos. Raúl, se ha convertido en un atractivo joven y en un líder nato; Valeria, derrocha simpatía por donde pisa, aunque no ha vencido del todo a su timidez; Eli, es la que más se ha transformado de todos y se los lleva de calle; María, vigila y sueña tras sus gafas de pasta de color azul; Bruno, no consigue olvidar lo que siente y en lo más profundo de su corazón espera ser correspondido; y Ester, es la nuera que toda madre querría tener aunque no es tan inocente como todos piensan.",
        "language": "es",
        "totalPages": 544,
        "categories": [
            "Romance",
            "Contemporary fiction "
        ],
        "featuredType": "bestSeller",
        "downloadCount": 0,
        "totalRating": 0,
        "totalReviews": 0,
        "inReadingLists": 0,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788408114512-L.jpg"
    }
}
```
### _Errores comunes_
```
400
{
    "error": "Validation failed. Check the provided data.",
    "details": {
        "isbn": {
            "name": "ValidatorError",
            "message": "Invalid ISBN format. Must be ISBN-10 or ISBN-13.",
            "properties": {
                "message": "Invalid ISBN format. Must be ISBN-10 or ISBN-13.",
                "type": "regexp",
                "regexp": {},
                "path": "isbn",
                "value": "978840811451"
            },
            "kind": "regexp",
            "path": "isbn",
            "value": "978840811451"
        }
    }
}
```
```
409
{
    "error": "Duplicate ISBN: a book with this ISBN already exists."
}
```
```
500 
{
    "error": "Unexpected server error occurred."
}
```

## **Borrar libro**: Endpoint para eliminar un libro del catálogo.
```
DELETE /api/v1/books/{isbn}

Parámetros : ISBN

Respuesta:
{
    "message": "Book deleted successfully"
}
```
### _Errores comunes_
```
400
{
    "error": "Invalid ISBN format. Must be ISBN-10 or ISBN-13."
}
```
```
404
{
    "error": "Book not found for deletion."
}
```
```
500 
{
    "error": "Unexpected server error occurred."
}
```


## **Actualizar libro**: Endpoint para actualizar los datos de un libro por ISBN.
```
PUT /api/v1/books/{isbn}

Parámetros : ISBN

Body : 

{
    "isbn": 9788408114512,
    "title": "¡Buenos días, princesa!",
    "author": "Blue Jeans",
    "publicationYear": "2016",
    "description": "Han pasado algo más de dos años en la vida de los chicos que forman “el club de los incomprendidos”. Sin embargo, hasta el momento, su amistad ha podido con todo y con todos. Raúl, se ha convertido en un atractivo joven y en un líder nato; Valeria, derrocha simpatía por donde pisa, aunque no ha vencido del todo a su timidez; Eli, es la que más se ha transformado de todos y se los lleva de calle; María, vigila y sueña tras sus gafas de pasta de color azul; Bruno, no consigue olvidar lo que siente y en lo más profundo de su corazón espera ser correspondido; y Ester, es la nuera que toda madre querría tener aunque no es tan inocente como todos piensan.",
    "language": "es",
    "totalPages": 594,
    "categories": [
        "Romance"
    ],
    "featuredType": "none"
}

Respuesta:
{
    "message": "Book updated successfully",
    "book": {
        "isbn": "9788408114512",
        "title": "¡Buenos días, princesa!",
        "author": "Blue Jeans",
        "publicationYear": 2016,
        "description": "Han pasado algo más de dos años en la vida de los chicos que forman “el club de los incomprendidos”. Sin embargo, hasta el momento, su amistad ha podido con todo y con todos. Raúl, se ha convertido en un atractivo joven y en un líder nato; Valeria, derrocha simpatía por donde pisa, aunque no ha vencido del todo a su timidez; Eli, es la que más se ha transformado de todos y se los lleva de calle; María, vigila y sueña tras sus gafas de pasta de color azul; Bruno, no consigue olvidar lo que siente y en lo más profundo de su corazón espera ser correspondido; y Ester, es la nuera que toda madre querría tener aunque no es tan inocente como todos piensan.",
        "language": "es",
        "totalPages": 594,
        "categories": [
            "Romance"
        ],
        "featuredType": "none",
        "downloadCount": 0,
        "totalRating": 0,
        "totalReviews": 0,
        "inReadingLists": 0,
        "coverImage": "https://covers.openlibrary.org/b/isbn/9788408114512-L.jpg"
    }
}
```

### _Errores comunes_
```
400
{
    "error": "Validation failed. Check the provided data.",
    "details": {
        "isbn": {
            "name": "ValidatorError",
            "message": "Invalid ISBN format. Must be ISBN-10 or ISBN-13.",
            "properties": {
                "message": "Invalid ISBN format. Must be ISBN-10 or ISBN-13.",
                "type": "regexp",
                "regexp": {},
                "path": "isbn",
                "fullPath": "isbn",
                "value": "97884081513"
            },
            "kind": "regexp",
            "path": "isbn",
            "value": "97884081513"
        }
    }
}
```
```
404
{
    "error": "Book not found for updating."
}
```
```
500 
{
    "error": "Unexpected server error occurred."
}
```
