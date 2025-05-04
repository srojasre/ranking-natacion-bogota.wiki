# Wiki - Ranking de Natación Bogotá

En esta wiki encontrará todo el proceso de desarrollo de la aplicación de Ranking de Natación Bogotá. Este proceso se desarrolla por "Fases", donde cada una representa un paso distinto para alcanzar el objetivo.

---

## Fase 1 - Descubrimiento y Definición de Requerimientos Inicio (04/05/2025) Final N/A

### a) Identificación de Actores y Usuarios

*   Administrador nacional/regional
*   Cronometradores oficiales
*   Clubes y entrenadores
*   Nadadores
*   Público (consulta de resultados)

### b) Requerimientos Funcionales

*   **Gestión de eventos:** Crear, editar, eliminar eventos (fecha, lugar, pruebas, categorías).
*   **Registro de participantes:** Inscripción de nadadores, asignación a clubes, categorías por edad/género.
*   **Captura de tiempos:**
    *   Entrada manual.
    *   Importación desde `CSV`/`Excel`.
    *   (Opcional) Integración con sistema de cronometraje electrónico.
*   **Cálculo de Ranking:** Automatización de puntajes y posiciones según reglas FINA / Liga de Bogotá / COLDEPORTES.
*   **Generación de Rankings:** Filtros por prueba, general, club, categoría, rango temporal.
*   **Reportes y Dashboards:** Visualización de históricos, comparativos, estadísticas clave.
*   **Roles y Permisos:** Definición de quién puede editar qué, quién publica resultados oficiales.

### c) Requerimientos No Funcionales

*   **Usabilidad:** Diseño web responsivo (adaptable a móvil y escritorio).
*   **Disponibilidad y Rendimiento:** Sistema accesible, consultas rápidas (especialmente en tiempo real durante eventos).
*   **Seguridad:** Autenticación segura, protección de datos (cifrado), backups regulares.
*   **Escalabilidad:** Capacidad de manejar un número creciente de eventos, nadadores y consultas.

---

## Fase 2 - Diseño de la Solución Inicio N/A

### a) Arquitectura Propuesta (Modelo 3 Capas)

*   **Front-end:** Single Page Application (SPA) - Posibles tecnologías: `React`, `Angular` o `Vue.js`.
*   **Back-end / API:** API RESTful - Posibles tecnologías: `Node.js` + `Express`, `Python` (`Django`/`Flask`) o `.NET Core Web API`.
*   **Base de Datos:** Relacional - `PostgreSQL` (preferida por integridad de datos y consultas complejas).
*   **Cache:** `Redis` (para acelerar dashboards y consultas frecuentes en tiempo real).
*   **Almacenamiento de Archivos:** Servicio compatible con `S3` (AWS S3, MinIO, DigitalOcean Spaces) para logos, documentos, CSVs importados/exportados.

### b) Modelo de Datos (Ejemplo Simplificado)

*   `Nadador` (`id`, `nombre`, `fecha_nac`, `genero`, `club_id`)
*   `Club` (`id`, `nombre`, `region`, `contacto`)
*   `Evento` (`id`, `nombre`, `fecha_inicio`, `fecha_fin`, `lugar`)
*   `Prueba` (`id`, `evento_id`, `estilo`, `distancia`, `categoria_edad`, `genero`)
*   `Inscripcion` (`id`, `nadador_id`, `prueba_id`, `sembrado_tiempo` (opcional))
*   `Tiempo` (`id`, `inscripcion_id`, `cronometrador_id` (opcional), `tiempo_oficial`, `descalificado`, `timestamp_registro`)
*   `Cronometrador` (`id`, `nombre`, `credencial`)
*   `ConfigRanking` (`id`, `nombre_regla`, `prueba_filtro`, `formula_puntos`, `factores_ponderacion`)
*   `RankingResultado` (`id`, `config_ranking_id`, `prueba_id`, `nadador_id`, `posicion`, `puntos`, `fecha_calculo`)

### c) Diagrama de Flujo de Datos (Simplificado)

1.  **Administrador:** Crea `Evento` y define las `Pruebas`.
2.  **Clubes/Entrenadores:** Realizan `Inscripciones` de `Nadadores` a las `Pruebas`.
3.  **Competencia:** Los `Cronometradores` registran los `Tiempos` (manual o sistema).
4.  **Sistema (Back-end):** El motor de ranking procesa los `Tiempos`, calcula posiciones y puntos según `ConfigRanking`, y genera `RankingResultado`.
5.  **Usuarios (Front-end):** Consultan resultados y rankings a través de la interfaz web.

---

## Fase 3 - Plan de Desarrollo Ágil

### a) Historias de Usuario (Ejemplos)

*   **Como Administrador,** quiero crear y editar un evento para definir su nombre, lugar, fechas y pruebas.
*   **Como Cronometrador,** quiero subir un archivo `CSV` con los tiempos oficiales de una prueba para que se registren en el sistema.
*   **Como Nadador,** quiero ver mi posición y los puntos obtenidos en cada prueba en la que participé.
*   **Como Público,** quiero poder filtrar los resultados de un evento por club y categoría de edad/género.

### b) MVP (Producto Mínimo Viable)

*   Gestión básica de Eventos y Pruebas.
*   Registro simple de Nadadores y Clubes.
*   Captura manual de Tiempos.
*   Cálculo básico de posiciones (sin puntos complejos).
*   Visualización simple de resultados por prueba.

### c) Planificación de Sprints (Iteraciones de 2-3 semanas)

*   **Sprint 1:** Configuración de infraestructura base (repositorio, CI/CD inicial), diseño de base de datos, historias de usuario para gestión de Eventos.
*   **Sprint 2:** Desarrollo del modelo de Nadador/Club, funcionalidad de Inscripciones, UI básica de administración.
*   **Sprint 3:** Implementación de captura de Tiempos, lógica inicial de cálculo de ranking, desarrollo de endpoints API clave.
*   **Sprint 4:** Desarrollo del Front-end para visualización de resultados, implementación de filtros básicos, seguridad inicial (login).
*   **Sprint 5+:** Reportes avanzados, gestión de Roles/Permisos detallados, optimizaciones de rendimiento, importación CSV, etc.

---

## Fase 4 - Infraestructura y DevOps

*   **Control de Versiones:** `Git` (Plataformas: `GitHub` / `GitLab`). Estrategia de ramas (ej: GitFlow adaptado - `feature`/`develop`/`main`/`release`).
*   **Integración Continua (CI):** `GitHub Actions` / `GitLab CI`. Ejecución automática de tests unitarios y de integración en cada push/merge.
*   **Entrega/Despliegue Continuo (CD):** Contenerización con `Docker`. Orquestación con `Kubernetes` (para alta disponibilidad) o `Docker Compose` (para entornos más simples).
*   **Entorno de Hosting:**
    *   **Cloud:** `AWS`, `GCP`, `Azure` (ofrecen servicios administrados escalables).
    *   **VPS:** `DigitalOcean`, `Linode`, `Vultr` (mayor control, potencialmente menor costo inicial).
    *   **Base de Datos:** Servicio administrado (ej: `AWS RDS`, `Google Cloud SQL`) o instancia propia.
*   **Monitoreo y Logs:** `Prometheus` + `Grafana` para métricas, `ELK Stack` (Elasticsearch, Logstash, Kibana) o `Loki` + `Grafana` para logs centralizados.

---

## Fase 5 - Pruebas, Validación y Lanzamiento

*   **Pruebas Unitarias:** Verificar componentes individuales (funciones, módulos) en back-end y front-end.
*   **Pruebas de Integración:** Verificar la interacción entre diferentes partes del sistema (API + DB, Front + API).
*   **Pruebas de Carga:** Simular concurrencia de usuarios para evaluar rendimiento y detectar cuellos de botella (ej: usando `k6`, `JMeter`).
*   **Pruebas de Usuario (UAT):** Validación con usuarios reales (cronometradores, administradores) en un entorno de pre-producción o durante una competencia piloto.
*   **Corrección de Bugs:** Iterar sobre los errores encontrados en las fases de prueba.
*   **Mejoras de Usabilidad:** Ajustes basados en el feedback de UAT.
*   **Capacitación:** Preparar materiales (manuales, videos cortos) para los usuarios finales.
*   **Lanzamiento (Go-live):** Despliegue a producción.
*   **Seguimiento Post-Lanzamiento:** Monitoreo intensivo y soporte durante el primer mes de operación.

---

## Notas Adicionales

*   **Flexibilidad:** A la fecha de escritura, las tecnologías específicas y detalles de implementación son propuestas. **¡Existe una alta probabilidad (estimada en 90%) de que evolucionen o cambien durante el desarrollo!** Esto funciona como un *roadmap* o guía inicial.
*   **Colaboración:** Todos los interesados son bienvenidos a colaborar con el proyecto reportando bugs, sugiriendo mejoras (rendimiento, funcionalidad), aportando a la documentación, etc.
