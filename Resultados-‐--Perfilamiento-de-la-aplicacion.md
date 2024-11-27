# Perfilamiento de la Aplicación

## Perfilamiento CPU

### Flame Graph

![image](https://github.com/user-attachments/assets/3aa56e6e-2e5f-4306-9d4b-eb06e2e3e76b)


###  Análisis de resultados:

* No se nota fuerte carga de procesamiento en inicialización de objetos, ya que estos inicializan de forma estática en el boostrap de la misma, y no por cada llamado a métodos.

* Se nota que la mayor parte de la carga de CPU se da en la carga de elementos nativos como lo puede ser subprocesos propios de android y la carga de interfaces graficas.

* A nivel de código propio de la aplicación es notorio que hay dos elementos que son hotspots para el rendimiento percibido de la aplicación y se puede ver en el flamegraph que son: Las llamadas o peticiones a través de la libreria `okhttp `y la renderización de imágenes con `Picasso`. Estas dos operaciones son esperadas que tengan un fuerte impacto en el rendimiento dado que son tareas `IO`.

   - Como optimización de llamados HTTP se puede aplicar ciertos patrones para evitar el thread locking, como por ejemplo, establecer una caché en memoria para objetos repetitivos como main objects de las principales vistas: álbumes, artistas, coleccionistas.
   - Para optimizar la renderización de imagenes, se podría hacer pruebas con otras librerías que ofrezcan un mejor rendimiento para las mismas operaciones.

* En general, la aplicación tiene un buen diseño y estructura. Lo que permite evitar en su mayoría procesos pesados que resten fluidez.

## Perfilamiento de memoria
![Screenshot_8](https://github.com/user-attachments/assets/0e3027c4-4a36-4bb0-a44a-49509e36cb58)

### Análisis de resultados:

Se capturó un perfil de memoria durante un escenario de uso típico, incluyendo:

* Transiciones entre pantallas principales.
* Carga inicial de imágenes.
* Período de inactividad de la aplicación.

**Consumo de Memoria:**
* El consumo total de memoria fue de 207.5 MB.

El desglose por componente fue el siguiente:

* **Java**: 16.4 MB

* **Native**: 130.5 MB

Aunque el nativo es alto no hay gran cosa que podamos hacer ya que es administrado por Android. Como micro optimizaciones se eliminaron librerías que no eran usadas dentro de las clases.

* **Gráficos**: No se detectó un consumo significativo de memoria gráfica, lo cual es esperable para una aplicación principalmente basada en UI.

* **Stack**: El consumo de memoria de la pila fue de 2.1 MB, lo cual indica un uso adecuado de la recursividad y el manejo de llamadas a métodos.

* **Code**: El consumo de código fue de 16.5 MB, lo que sugiere un tamaño de código moderado.

* **Otros**: Se utilizó un total de 42 MB para otros componentes, que podrían incluir buffers, cachés y otros recursos.

No se detectaron fugas de memoria significativas durante las transiciones entre pantallas.

Se observó un pequeño retraso en la carga inicial de imágenes, lo cual podría estar relacionado al peso de las imágenes.

La memoria se mantuvo estable durante los períodos de inactividad, lo cual indica una buena gestión de los recursos por parte de la aplicación.
