# Perfilamiento de la Aplicación

## Perfilamiento CPU

### Flame Graph

![image](https://github.com/user-attachments/assets/3aa56e6e-2e5f-4306-9d4b-eb06e2e3e76b)


###  Análisis de resultados:

* No se nota fuerte carga de procesamiento en inicialización de objetos, lo que supone que estos se inaicializan de forma estatica en el boostrap de la misma, y no por cada llamado a métodos.

* Se nota que la mayor parte de la carga de CPU se da en la carga de elementos nativos como lo puede ser subprocesos propios de android y la carga de interfaces graficas.

* A nivel de código propio de la aplicación es notorio que hay dos elementos que son hotspots para el rendimiento percibido de la aplicación y se puede ver en el flamegraph que son: Las llamadas o peticiones a través de la libreria `okhttp `y la renderización de imágenes con `Picasso`. Estas dos operaciones son esperadas que tengan un fuerte impacto en el rendimiento dado que son tareas `IO`.

- Como optimización de llamados HTTP se puede aplicar ciertos patrones para evitar el thread locking, como por ejemplo, establecer una caché en memoria para objetos repetitivos como main objects de las principales vistas: álbumes, artistas, coleccionistas.
- Para optimizar la renderización de imagenes, se podría hacer pruebas con otras librerías que ofrezcan un mejor rendimiento para las mismas operaciones.

* En general, la aplicación tiene un buen diseño y estructura. Lo que permite evitar en su mayoría procesos pesados que resten fluidez.