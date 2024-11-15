[Estrategia de pruebas Álbumes de Música.pdf](https://github.com/user-attachments/files/17759737/Estrategia.de.pruebas.Albumes.de.Musica.pdf)


# Plan de Estrategia de Pruebas para la App de Álbumes de Música en Android
**Versión**: 1.0

---

## 1. Descripción General
Este documento describe la estrategia de pruebas para la App de Álbumes de Música en Android. El enfoque principal estará en validaciones vía pruebas integrales End-to-End (E2E) para todos los flujos principales del usuario, combinando pruebas manuales para escenarios complejos y pruebas automatizadas con Espresso para verificaciones rutinarias. El objetivo es validar tanto la funcionalidad como la usabilidad, manteniendo una cobertura eficiente de pruebas de regresión.

## 2. Objetivos
- Verificar que la experiencia del usuario es de alta calidad mediante la validación de los flujos principales de la aplicación, incluyendo la gestión de álbumes y artistas, capacidades offline, y comunicación de red.
- Identificar y corregir defectos antes del lanzamiento mediante pruebas rigurosas y re-pruebas.
- Facilitar una cobertura sostenible de pruebas automatizadas con Espresso para manejar verificaciones de regresión en funcionalidades centrales.

## 3. Alcance de las Pruebas
### Componentes a Probar:
- **Pruebas Manuales E2E**: Funcionalidades principales como agregar y mostrar álbumes y artistas, operaciones CRUD en colecciones de álbumes, manejo de datos en modo offline y online, manejo de errores de red, consistencia de UI/UX.
- **Pruebas Automatizadas (Espresso)**: Verificación de componentes UI, navegación, visualización de datos de API y flujos de trabajo básicos.

## 4. Enfoque de Pruebas
### 4.1 Pruebas Manuales E2E
- **Tipos de Pruebas**: Funcionales, UI, UX, Localización, y Exploratorias.
- **Alcance**:
  - **Gestión de Álbumes/Artistas**: Validar adición, edición, eliminación y recuperación de álbumes y artistas.
  - **Pruebas en Modo Offline**: Verificar el comportamiento de la app cuando esté offline, incluyendo guardado de datos y sincronización al volver online.
  - **Sincronización de Datos**: Probar la consistencia entre datos locales y del servidor.
  - **Manejo de Errores**: Validar mensajes de error para problemas de red y estados vacíos.
  - **Flujos de Navegación**: Transiciones fluidas entre fragmentos como AlbumsFragment, ArtistsFragment y CollectionistsFragment.
- **Escenarios**:
  - **Escenarios de Happy Path**: Enfocarse en recorridos típicos, como agregar un álbum, ver catálogo de artistas, gestionar colecciones.
  - **Casos Límite**: Caídas de red en medio de una operación, sincronización de datos en conflicto, cargas de imágenes grandes y entradas de datos no válidas.

### 4.2 Pruebas Automatizadas con Espresso
- **Tipos de Pruebas**: UI e Integración.
- **Alcance**: Automatizar flujos de UI para acciones frecuentes y funcionalidades CRUD básicas.
  - **Interacciones de UI**: Verificar que botones, campos de texto, listas e imágenes se muestren correctamente y respondan como se espera.
  - **Respuestas de API**: Verificar actualizaciones de UI basadas en respuestas de API, manejando casos de éxito y error.
  - **Navegación**: Automatizar la prueba de navegación entre fragmentos.
  - **Comportamiento Offline y Online**: Validar persistencia de datos offline y sincronización de datos cuando haya red.

## 5. Entornos de Prueba
- **Tipos de dispositivos**: Combinación de dispositivos reales y emuladores.
- **Versiones del Sistema Operativo**: Android API 21 (Lollipop) hasta Android 24 (Nougat).
- **Condiciones de Red**: Sin red, red lenta (2G/3G), y red estable.

## 6. Plan de Ejecución de Pruebas

| Caso de Prueba                        | Técnica      | Nivel        | Tipo         | Entorno                  | Herramienta/Método | Frecuencia       | Responsabilidad |
|---------------------------------------|--------------|--------------|--------------|--------------------------|---------------------|------------------|-----------------|
| Operaciones CRUD de Álbum/Artista     | Manual       | Integración  | Funcional    | Dispositivos reales y emuladores | Manual              | Cada lanzamiento | Dev team        |
| Sincronización de datos offline       | Manual       | Sistema      | Funcional    | Dispositivo real         | Manual              | Cada lanzamiento | QA              |
| Navegación entre Fragmentos           | Automatizada | Integración  | UI           | Emulador                 | Espresso            | Regresión        | Dev team        |
| Manejo de Respuestas de API           | Automatizada | Integración  | Integración  | Emulador                 | Espresso            | Regresión        | Dev team        |
| Verificación de consistencia de UI    | Automatizada | Integración  | UI           | Emulador                 | Espresso            | Regresión        | Dev team        |

### 6.1 Objetivos de los Casos de Prueba

| Caso de Prueba                        | Objetivo                                                                 |
|---------------------------------------|-------------------------------------------------------------------------|
| Operaciones CRUD de Álbum/Artista     | Verificar que las operaciones de creación, lectura, actualización y eliminación funcionen correctamente para álbumes y artistas. |
| Sincronización de datos offline       | Asegurar que los datos se guarden en modo offline y se sincronicen correctamente al restaurar la conexión. |
| Navegación entre Fragmentos           | Confirmar que la navegación entre diferentes fragmentos de la app es fluida y sin errores. |
| Manejo de Respuestas de API           | Verificar que la aplicación maneja correctamente las respuestas de la API, incluyendo casos de éxito y error. |
| Verificación de consistencia de UI    | Asegurar que la interfaz de usuario se muestre consistentemente según el diseño definido y sin errores visuales. |

## 7. Roles y Responsabilidades
- **Dev team**: Ejecutar pruebas E2E manuales, validar correcciones de errores y mantener documentación de pruebas. Implementar y mantener pruebas con Espresso, crear pipelines de CI/CD y reportar resultados.

## 8. Datos de Prueba
- **Detalles de Álbum/Artista**: Datos ficticios de álbumes y artistas.
- **Datos Edge**: Campos vacíos, nombres largos, y caracteres especiales para validar manejo de errores.

## 9. Criterios de Entrada y Salida
- **Criterios de Entrada**:
  - Desarrollo completo para la funcionalidad.
  - Entornos de prueba configurados con el código más reciente.
- **Criterios de Salida**:
  - No quedan errores críticos o mayores.
  - Todos los casos de prueba planeados están ejecutados.
  - Las pruebas automatizadas pasan en el pipeline de CI/CD con una tasa de éxito del 100%.

## 10. Riesgos y Mitigación
- **Riesgo**: Cobertura de prueba limitada debido al enfoque en pruebas E2E manuales.
  - **Mitigación**: Priorizar escenarios de alto impacto y usar Espresso para regresión.
- **Riesgo**: Fragmentación de dispositivos y sistemas operativos.
  - **Mitigación**: Probar en múltiples versiones de SO y usar emuladores para mayor cobertura.

## 11. Reportes y Métricas
- **Reportes de errores**: Informes detallados con pasos de reproducción, capturas de pantalla, y registros.
- **Cobertura de pruebas**: Porcentaje de escenarios cubiertos.
- **Tasa de Éxito de Ejecución de Pruebas**: Rastrear tasas de éxito/fallo en el pipeline de CI.

## 12. Herramientas
- **Pruebas Manuales**: Android Studio, APK instalada en dispositivo.
- **Pruebas Automatizadas**: Android Studio con Espresso.

## 13. Plan de Análisis de Desempeño
Para asegurar que la App de Álbumes de Música funcione óptimamente en diferentes condiciones, el análisis de desempeño cubrirá los siguientes aspectos clave:

### Objetivos del Análisis de Desempeño
- Verificar rendimiento adecuado bajo diferentes cargas de uso.
- Identificar posibles cuellos de botella en interacciones de red, manejo de datos offline y respuesta de UI.
- Asegurar uso adecuado de memoria y CPU en dispositivos de gama media.

### Áreas de Enfoque
- **Tiempo de Carga de la Aplicación**: Medir tiempo para iniciar la aplicación y cargar datos desde el servidor.
- **Rendimiento de Interacciones de Usuario**: Evaluar tiempo de respuesta de acciones comunes, como navegar entre fragmentos y realizar operaciones CRUD.
- **Sincronización de Datos**: Comprobar rendimiento de sincronización de datos en red lenta o inestable.
- **Consumo de Recursos (CPU y Memoria)**: Monitorear uso de CPU y memoria durante escenarios típicos y carga máxima.
- **Comportamiento Offline y Online**: Verificar transición entre estados offline y online.

### Herramientas y Métodos de Prueba
- **Android Profiler en Android Studio**: Monitoreo de uso de memoria, CPU y red.
- **Pruebas Automatizadas de Carga**: Herramientas como JMeter para simular múltiples peticiones al backend.

### Criterios de Aceptación
- La app debe cargar en menos de 3 segundos en dispositivos de gama media.
- Operaciones CRUD y navegación no deben superar 2 segundos de tiempo de respuesta.
- Sincronización de datos offline debe completarse en menos de 5 segundos al restaurar conexión.
- Consumo de CPU no debe exceder 70% y uso de memoria debe estar dentro de límites especificados.

### Frecuencia del Análisis
El análisis de desempeño se realizará en cada versión importante y antes del lanzamiento final.
