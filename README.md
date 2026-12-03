# Preguntas

### ¿Qué diferencia hay entre un signal y un Observable?

Un signal siempre tiene un valor que puedes leer en cualquier momento, y Angular actualiza solo lo que lo usa cuando cambia. Un Observable es más bien un flujo de valores que van llegando con el tiempo, no hace nada hasta que alguien se suscribe y se puede cancelar. Por eso usé RxJS para controlar cuándo se busca y toSignal para que la plantilla lea el resultado fácil.

### ¿Qué problema evita switchMap y qué pasaría con mergeMap?

switchMap cancela la petición anterior cuando escribo algo nuevo, así que solo cuenta la última búsqueda. Con mergeMap todas las peticiones seguirían vivas y se pintaría la que llegue al final, aunque sea vieja, y podría escribir yoga y ver los resultados de yo.

### ¿Qué pasa si se quita catchError y la API se apaga?

El error mata el tubo de búsqueda completo y la página se rompe. Aunque la API vuelva a prender, ya no se hacen más búsquedas hasta recargar la página. Con catchError el error solo afecta a esa petición, se muestra un mensaje y la siguiente búsqueda funciona normal.

# Evidencias

Se tomaron con el backend corriendo con `RETARDO_MS=600` en el `.env`, para que cada respuesta tarde 600 ms y se alcancen a ver las cancelaciones en la pestaña Red.

### Búsqueda con una sola petición

Al escribir «yoga» de corrido, `debounceTime(300)` espera a que deje de teclear y solo sale una petición `clases?q=yoga`.

![Una sola petición](evidencias/01-busqueda-una-sola-peticion.png)

### Peticiones canceladas

Al escribir «ciclismo» letra por letra con pausas un poco más largas que el debounce, cada letra nueva lanza una petición y `switchMap` cancela la anterior. Solo la última (`clases?q=ciclismo`) termina con 200.

![Peticiones canceladas](evidencias/02-peticiones-canceladas.png)

### Mensaje sin resultados

![Sin resultados](evidencias/03-mensaje-sin-resultados.png)

### Error NG0203

Para provocarlo se movió temporalmente la suscripción del constructor a `ngOnInit`. Ahí `takeUntilDestroyed()` ya no está dentro de un contexto de inyección y Angular lanza NG0203. Después se regresó al constructor.

![Error NG0203](evidencias/04-error-NG0203.png)

