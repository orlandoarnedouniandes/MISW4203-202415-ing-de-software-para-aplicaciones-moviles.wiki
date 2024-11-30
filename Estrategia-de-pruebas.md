
[Estrategia de pruebas Álbumes de Música.pdf](https://github.com/user-attachments/files/17966477/Estrategia.de.pruebas.Albumes.de.Musica.pdf)




# Plan de Estrategia de Pruebas para la App de Álbumes de Música en Android
**Versión**: 1.0

---

## 1. Descripción General
Este documento describe la estrategia de pruebas para la App de Álbumes de Música en Android. El enfoque principal estará en validaciones via pruebas integrales End-to-End (E2E) para todos los flujos principales del usuario, combinando pruebas manuales para escenarios complejos y pruebas automatizadas con Espresso para verificaciones rutinarias. El objetivo es validar tanto la funcionalidad como la usabilidad, manteniendo una cobertura eficiente de pruebas de regresión.

## 2. Objetivos
- Verificar que la experiencia del usuario es de alta calidad mediante la validación de los flujos principales de la aplicación, incluyendo la gestión de álbumes, artistas, coleccionistas, capacidades offline y comunicación de red.
- Identificar y corregir defectos antes del lanzamiento mediante pruebas rigurosas y re-pruebas.
- Facilitar una cobertura sostenible de pruebas automatizadas con Espresso para manejar verificaciones de regresión en funcionalidades centrales.

## 3. Alcance de las Pruebas
### Componentes a Probar:
- **Pruebas Manuales E2E:** Funcionalidades principales de la aplicación, como agregar y mostrar álbumes, artistas y coleccionistas, operaciones CRUD en colecciones de álbumes, manejo de datos en modo offline y online, manejo de errores de red, consistencia de UI/UX.
- **Pruebas Automatizadas (Espresso):** Verificación de componentes UI, navegación, visualización de datos de API y flujos de trabajo básicos.

## 4. Enfoque de Pruebas
### 4.1 Pruebas Manuales E2E
- **Tipos de Pruebas:** Funcionales, UI, UX, Localización, y Exploratorias.
- **Alcance:**
  - **Gestión de Álbumes/Artistas/Coleccionistas:** Validar la adición, edición, eliminación y recuperación de álbumes, artistas y coleccionistas.
  - **Pruebas en Modo Offline:** Verificar que el comportamiento de la app sea como se espera cuando esté offline, incluyendo tentativamente el guardado de datos localmente y la sincronización con el servidor al volver a estar online.
  - **Sincronización de Datos:** Probar la consistencia entre los datos locales y del servidor en todas las pantallas y escenarios.
  - **Manejo de Errores:** Validar los mensajes de error para problemas de red y estados vacíos.
  - **Flujos de Navegación:** Comprobar las transiciones fluidas entre los fragmentos, como `AlbumsFragment`, `ArtistsFragment` y `CollectionistsFragment`.
- **Escenarios:**
  - **Escenarios de Happy path:** Enfocarse en los recorridos típicos del usuario, como agregar un álbum, crear un álbum, adicionar una canción a un álbum, ver el catálogo de artistas y gestionar coleccionistas.
  - **Casos Límite:** Caídas de red en medio de una operación, sincronización de datos en conflicto, cargas de imágenes grandes y entradas de datos no válidas.

### 4.2 Pruebas Automatizadas con Espresso
- **Tipos de Pruebas:** Pruebas de UI e Integración.
- **Alcance:** Automatizar los flujos de UI para acciones de uso frecuente y funcionalidades CRUD básicas de álbumes, artistas y coleccionistas para facilitar una regresión rápida.
  - **Interacciones de UI:** Verificar que los botones, campos de texto, listas e imágenes se muestren correctamente y respondan como se espera.
  - **Respuestas de API:** Verificar las actualizaciones de UI basadas en las respuestas de API, manejando casos de éxito y de error.
  - **Navegación:** Automatizar la prueba de navegación entre fragmentos (por ejemplo, de `AlbumsFragment` a `ArtistsFragment`).
  - **Comportamiento Offline y Online:** Implementar pruebas para validar la persistencia de datos en modo offline y la sincronización de datos cuando haya red disponible.

## 5. Entornos de Prueba
- **Tipos de Dispositivos:** Usar una combinación de dispositivos reales y emuladores.
- **Versiones del Sistema Operativo:** 
  - Probar en niveles de API de Android 21 (Lollipop) hasta Android 24 (Nougat) para verificar la cobertura en diferentes versiones de Android y compatibilidad.
- **Condiciones de Red:**
  - Probar en diversas condiciones de red, incluyendo sin red, red lenta (p. ej., 2G/3G) y red estable.

## 6. Plan de Ejecución de Pruebas

| Caso de Prueba                              | Técnica      | Nivel          | Tipo          | Entorno                     | Herramienta/Método | Frecuencia       | Responsabilidad |
|--------------------------------------------|--------------|----------------|---------------|-----------------------------|--------------------|------------------|-----------------|
| Operaciones CRUD de Álbum/Artista/Coleccionista | Manual       | Integración    | Funcional     | Dispositivos reales y emuladores | Manual             | Cada lanzamiento | Dev team        |
| Sincronización de datos offline            | Manual       | Sistema        | Funcional     | Dispositivo real            | Manual             | Cada lanzamiento | QA              |
| Navegación entre Fragmentos                | Automatizada | Integración    | UI            | Emulador                    | Espresso           | Regresión        | Dev team        |
| Manejo de Respuestas de API                | Automatizada | Integración    | Integración   | Emulador                    | Espresso           | Regresión        | Dev team        |
| Verificación de consistencia de UI         | Automatizada | Integración    | UI            | Emulador                    | Espresso           | Regresión        | Dev team        |

---

## 6.1 Objetivos de los Casos de Prueba

| Caso de Prueba                              | Objetivo                                                                                      |
|--------------------------------------------|----------------------------------------------------------------------------------------------|
| Operaciones CRUD de Álbum/Artista/Coleccionista | Verificar que las operaciones de creación, lectura, actualización y eliminación funcionen correctamente para álbumes, artistas y coleccionistas. |
| Sincronización de datos offline            | Asegurar que los datos se guarden en modo offline y se sincronicen correctamente al restaurar la conexión. |
| Navegación entre Fragmentos                | Confirmar que la navegación entre diferentes fragmentos de la app es fluida y sin errores.    |
| Manejo de Respuestas de API                | Verificar que la aplicación maneja correctamente las respuestas de la API, incluyendo casos de éxito y error. |
| Verificación de consistencia de UI         | Asegurar que la interfaz de usuario se muestre consistentemente según el diseño definido y sin errores visuales. |

---

## 7. Roles y Responsabilidades

- **Dev team:**  
  - Ejecutar pruebas E2E manuales, validar correcciones de errores y mantener actualizada la documentación de pruebas.  
  - Implementar y mantener las pruebas con Espresso, crear pipelines de CI/CD para la ejecución automatizada de pruebas y reportar resultados.

---

## 8. Datos de Prueba
- **Detalles de Álbum/Artista/Coleccionista:** Población de datos ficticios de álbumes, artistas y coleccionistas.  
- **Datos Edge:** Incluir campos vacíos, nombres largos y caracteres especiales para validar el manejo de errores.

---

## 9. Criterios de Entrada y Salida
- **Criterios de Entrada:**  
  - Desarrollo completo para la funcionalidad.  
  - Entornos de prueba configurados con el código más reciente.  

- **Criterios de Salida:**  
  - No quedan errores críticos o mayores.  
  - Todos los casos de prueba planeados están ejecutados.  
  - Las pruebas automatizadas pasan en el pipeline de CI/CD con una tasa de éxito del 100%.

---

## 10. Riesgos y Mitigación
- **Riesgo:** Cobertura de prueba limitada debido al enfoque en pruebas E2E manuales.  
  - **Mitigación:** Priorizar escenarios de alto impacto para pruebas manuales; usar Espresso para regresión.  

- **Riesgo:** Fragmentación de dispositivos y sistemas operativos.  
  - **Mitigación:** Probar en múltiples versiones de sistema operativo y usar emuladores para cubrir una gama más amplia de dispositivos.

---

## 11. Reportes y Métricas
- **Reportes de errores:** Informes detallados con pasos de reproducción, capturas de pantalla y registros.  
- **Cobertura de pruebas:** Porcentaje de escenarios cubiertos por pruebas manuales y automatizadas.  
- **Tasa de Éxito de Ejecución de Pruebas:** Rastrear las tasas de éxito/fallo de pruebas automatizadas en el pipeline de CI.

---

## 12. Herramientas
- **Pruebas Manuales:** Android Studio, APK instalada en dispositivo.  
- **Pruebas Automatizadas:** Android Studio con Espresso.

---

## 13. Plan de Análisis de Desempeño
Para asegurar que la App de Álbumes de Música en Android funcione de manera óptima en diferentes condiciones de uso y en una variedad de dispositivos, se implementará un análisis de desempeño que cubre los siguientes aspectos clave:

### Objetivos del Análisis de Desempeño:
- Verificar que la aplicación mantenga un rendimiento adecuado bajo diferentes cargas de uso.  
- Identificar posibles cuellos de botella en las interacciones de red, el manejo de datos en modo offline y el tiempo de respuesta de la UI.  
- Asegurar que el uso de memoria y CPU sea adecuado y dentro de los límites esperados en dispositivos de gama media.

### Áreas de Enfoque:
- **Tiempo de Carga de la Aplicación:** Medir el tiempo necesario para iniciar la aplicación y cargar datos iniciales desde el servidor.  
- **Rendimiento de Interacciones de Usuario:** Evaluar el tiempo de respuesta de acciones comunes, como navegar entre fragmentos (`AlbumsFragment`, `ArtistsFragment`, `CollectorFragment`) y realizar operaciones CRUD.  
- **Sincronización de Datos:** Comprobar el rendimiento de la sincronización de datos cuando la app vuelve a estar online, especialmente en condiciones de red lenta o inestable.  
- **Consumo de Recursos (CPU y Memoria):** Monitorear el uso de CPU y memoria durante escenarios típicos y bajo carga máxima.  
- **Comportamiento Offline y Online:** Verificar que la transición entre estados offline y online sea fluida y no impacte negativamente el rendimiento.

### Herramientas y Métodos de Prueba:
- **Android Profiler en Android Studio:** Para monitorear el uso de memoria, CPU y red en tiempo real mientras la aplicación se ejecuta.  
- **Pruebas Automatizadas de Carga:** Emplear herramientas como JMeter para simular múltiples peticiones al backend, validando la capacidad del servidor para manejar el tráfico esperado.

### Criterios de Aceptación:
- La app debe cargar en menos de 3 segundos en dispositivos de gama media.  
- Las operaciones CRUD y la navegación entre fragmentos no deben superar los 2 segundos de tiempo de respuesta.  
- La sincronización de datos offline debe completarse en menos de 5 segundos después de restaurar la conexión.  
- El consumo de CPU no debe exceder el 70% y el uso de memoria debe mantenerse dentro de los límites especificados para evitar cierres forzados.

### Frecuencia del Análisis:
El análisis de desempeño se realizará en cada versión importante de la aplicación y antes del lanzamiento final.

---

## 14. Pruebas de Accesibilidad
Para verificar el cumplimiento de las normas de accesibilidad, como las del estándar WCAG (Web Content Accessibility Guidelines). Se incluye en esta estrategia los siguientes puntos:

### Validaciones Clave de Accesibilidad:
- Contraste de colores en textos y fondos.  
- Navegación en dispositivos móviles.  
- Descripción de imágenes a través de etiquetas.  
- Compatibilidad con lectores de pantalla (TalkBack).

### Casos de Prueba de Accesibilidad:
- Verificar que todos los elementos interactivos tienen etiquetas descriptivas.  
- Probar que la navegación es intuitiva.  
- Validar que los mensajes de error son claros y audibles en lectores de pantalla.

### Herramientas Sugeridas:
- **Accessibility Scanner (Google):** Herramienta oficial de Google para Android que detecta problemas comunes de accesibilidad, como contraste de colores, etiquetado de elementos y tamaños de texto.  
- **TalkBack:** Lector de pantalla integrado en Android para probar la interacción sin visión, verificando navegación y descripciones de elementos.  
- **VoiceOver (iOS):** Lector de pantalla para dispositivos iOS que puede ser utilizado para pruebas en aplicaciones multiplataforma o comparativas.  
- **Perfecto Mobile:** Herramienta para pruebas de accesibilidad en dispositivos reales y emulados.  
- **Espresso con Accessibility Checks:** Framework de pruebas automatizadas de Google que incluye validaciones de accesibilidad al ejecutar pruebas de UI.  
- **axe for Android:** Biblioteca de Deque Systems que se integra con Espresso para pruebas automatizadas de accesibilidad.  
- **Lighthouse Mobile:** Extensión de Lighthouse que permite auditorías de accesibilidad específicas para apps móviles desde un navegador vinculado.


