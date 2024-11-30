[Reporte de Buenas Prácticas.pdf](https://github.com/user-attachments/files/17966517/Reporte.de.Buenas.Practicas.pdf)


# Reporte de Buenas Prácticas

## 1. Consumo de Memoria

### Buenas Prácticas:

- **Uso de Room para manejo de bases de datos:**
  - Los archivos como `AlbumDatabase.kt`, `ArtistDatabase.kt`, y `CollectorDatabase.kt` muestran el uso de Room, que es eficiente en términos de memoria y facilita la gestión del ciclo de vida de las consultas.

- **Separación de responsabilidades en repositorios:**
  - La existencia de repositorios como `AlbumRepository`, `ArtistRepository`, y `CollectorRepository` fomenta un diseño limpio y evita cargar lógica de datos directamente en los ViewModels o Fragments.

- **Uso de Retrofit para la comunicación con la API:**
  - El archivo `RetrofitClient.kt` muestra que se está utilizando Retrofit, que es ligero y eficiente para manejar llamadas de red.

---

## 2. Evitar ANRs (Application Not Responding)

### Buenas Prácticas:

- **Uso de Retrofit con manejo asíncrono:**
  - El uso de Retrofit garantiza que las llamadas a la red no bloqueen el hilo principal, reduciendo las posibilidades de ANRs.

- **MVVM (Model-View-ViewModel):**
  - La arquitectura del proyecto sigue el patrón MVVM, que separa la lógica de negocios de la UI, favoreciendo una experiencia más fluida.

---

## 3. Mejorar Accesibilidad

### Buenas Prácticas:

- **Uso de RecyclerViews para mostrar listas:**
  - Esto permite manejar la UI de manera accesible, especialmente al usar adaptadores bien estructurados.

- **Separación de lógica en Adapters y Repositorios:**
  - Facilita la implementación de pruebas y herramientas de accesibilidad como TalkBack.
