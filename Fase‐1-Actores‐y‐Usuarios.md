## Análisis de actores y usuarios

Dentro del sistema que vamos a planear encontramos diferentes actores:

- Nadadores  
- Jueces  
- Público  
- Equipos  
- Cronómetro electrónico  

### **Nadadores**  
Estos son aquellos que compiten y hacen el tiempo.

### **Jueces**  
Son aquellos que verifican que el nadador no haya cometido ninguna falta descalificatoria o no se haya presentado. Además, tienen un respaldo del tiempo. En lugares donde no existe el cronómetro electrónico, son quienes toman el tiempo final.

### **Público**  
El público puede incluir nadadores que no están compitiendo. Son los que van a ver los resultados, analizarlos o incluso reclamar sobre ellos.

### **Equipos**  
Son grupos de nadadores que tienen al menos un entrenador. En casi todas las competencias pueden obtener puntos. Todo nadador pertenece a un equipo y todo equipo tiene al menos un nadador.

### **Cronómetro electrónico**  
Es la herramienta que permite medir el tiempo de forma muy precisa en una competencia de un grupo de *k* nadadores. Este resultado se conecta directamente con


## Analísis de actores
## Cronómetro Electrónico

*   **Dispositivo:** Sistema de cronometraje automático con sensores táctiles (pads) en cada carril/calle.
*   **Envío de Datos:** Transmite los tiempos de cada nadador, idealmente en tiempo real, mediante:
    *   API REST (formato `JSON`).
    *   Archivo de importación (formato `CSV` o `JSON`) generado al finalizar cada serie/prueba.
*   **Recepción y Validación:** El sistema recibe los datos, valida la coherencia (ej: coincidencia de número de carril y nadador inscrito) y marca el tiempo como "oficial" si la validación es exitosa.
*   **Contingencia:** En caso de fallo del sistema electrónico o pérdida de conexión, se debe recurrir al registro manual realizado por los jueces como respaldo oficial.

---

## Matriz de Actores: Objetivos, Interacciones y Permisos

### Actor: Nadador

*   **Objetivos:**
    *   Consultar sus tiempos y posiciones en las pruebas en las que compitió.
    *   Visualizar su historial de competencias y progreso personal.
*   **Interacciones:**
    *   Acceso a un panel personal (ver perfil, foto, club, pruebas inscritas).
    *   Uso de filtros para buscar resultados y rankings específicos.
*   **Permisos:**
    *   Lectura de su propia información y resultados generales publicados.
    *   (Opcional) Posibilidad de enviar reclamaciones o reportar incidencias a través de un formulario.

### Actor: Juez / Oficial

*   **Objetivos:**
    *   Registrar faltas, infracciones y descalificaciones (`DQ`).
    *   Actuar como respaldo para registrar/corregir tiempos si el cronómetro electrónico falla o hay discrepancias.
    *   Validar y oficializar resultados.
*   **Interacciones:**
    *   Formulario para carga/corrección manual de tiempos y añadir observaciones.
    *   Interfaz para marcar nadadores como `DQ` (Descalificado) y especificar motivo.
    *   Panel de validación de resultados antes de la publicación.
*   **Permisos:**
    *   Crear/editar registros de tiempo (con auditoría).
    *   Registrar descalificaciones y faltas.
    *   Acceso al historial de pruebas y series para verificación.

### Actor: Cronómetro Electrónico (Sistema Externo)

*   **Objetivos:**
    *   Suministrar datos de tiempo precisos y oficiales de forma automática.
*   **Interacciones (con el sistema Ranking):**
    *   Envío de datos a un endpoint específico de la API del sistema Ranking.
    *   (Opcional) Envío de notificaciones o logs en caso de error de conexión o transmisión.
*   **Permisos:**
    *   Solo envío de datos (escritura) a través de la API designada. No tiene interfaz de usuario ni permisos de lectura o edición directa en el sistema Ranking.

### Actor: Equipo / Entrenador

*   **Objetivos:**
    *   Inscribir a los nadadores de su club en las diferentes pruebas de un evento.
    *   Consultar los resultados y el puntaje agregado obtenido por su equipo.
    *   Monitorear el rendimiento de sus nadadores.
*   **Interacciones:**
    *   Panel de gestión del equipo (ver lista de nadadores, gestionar inscripciones por evento, visualizar puntos acumulados).
    *   Realizar/editar inscripciones antes de la fecha límite establecida.
    *   Solicitar cambios o correcciones (sujeto a aprobación del administrador).
*   **Permisos:**
    *   Crear/editar inscripciones únicamente para los nadadores asociados a su club.
    *   Ver reportes agregados de rendimiento del club (posiblemente comparativos si se habilita).

### Actor: Público / Visitante

*   **Objetivos:**
    *   Consultar resultados y rankings de las competencias de forma fácil y rápida.
    *   Compartir enlaces a resultados o análisis básicos.
*   **Interacciones:**
    *   Navegación en la sección pública del sitio web/aplicación.
    *   Uso de filtros (por prueba, categoría, fecha, equipo) para encontrar información específica.
    *   (Opcional) Descarga de reportes públicos en formatos como `PDF` o `CSV`.
*   **Permisos:**
    *   Solo lectura de la información que ha sido marcada como "publicada" por el administrador u organizador.

### Actor: Organizador / Administrador del Sistema

*   **Objetivos:**
    *   Configurar y gestionar eventos (fechas, sedes, pruebas).
    *   Definir las reglas de puntuación y las categorías válidas.
    *   Administrar usuarios, roles y permisos dentro del sistema.
    *   Supervisar el correcto funcionamiento de la plataforma.
    *   Publicar resultados oficiales.
*   **Interacciones:**
    *   Panel de administración completo: gestión de eventos, usuarios, clubes, configuración de rankings, parámetros del sistema.
    *   Herramientas para importar/exportar datos (nadadores, inscripciones).
    *   Control sobre la publicación de resultados.
*   **Permisos:**
    *   Permisos totales (CRUD - Crear, Leer, Actualizar, Borrar) sobre prácticamente todos los módulos del sistema. Responsable de la configuración global.
