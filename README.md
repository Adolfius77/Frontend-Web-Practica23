# Preguntas

### ¿Qué diferencia hay entre un signal y un Observable?

Un signal siempre tiene un valor que puedes leer en cualquier momento, y Angular actualiza solo lo que lo usa cuando cambia. Un Observable es más bien un flujo de valores que van llegando con el tiempo, no hace nada hasta que alguien se suscribe y se puede cancelar. Por eso usé RxJS para controlar cuándo se busca y toSignal para que la plantilla lea el resultado fácil.

### ¿Qué problema evita switchMap y qué pasaría con mergeMap?

switchMap cancela la petición anterior cuando escribo algo nuevo, así que solo cuenta la última búsqueda. Con mergeMap todas las peticiones seguirían vivas y se pintaría la que llegue al final, aunque sea vieja, y podría escribir yoga y ver los resultados de yo.

### ¿Qué pasa si se quita catchError y la API se apaga?

El error mata el tubo de búsqueda completo y la página se rompe. Aunque la API vuelva a prender, ya no se hacen más búsquedas hasta recargar la página. Con catchError el error solo afecta a esa petición, se muestra un mensaje y la siguiente búsqueda funciona normal.

