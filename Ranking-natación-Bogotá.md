En esta wiki encontrara todo el proceso de desarrollo de la aplicación de Ranking de natacion Bogotá. Este se desarrollara por "Fases" donde cada una representa un paso distinto para llegar al objetivo. Las fases se dividen de tal manera:

### Fase 1 - Descubrimiento y definición de requerimientos - 

a) Identificar actores y usuarios
 • Administrador nacional/regional
 • Cronometradores oficiales
 • Clubes y entrenadores
 • Nadadores
 • Público (consulta resultados)

b) Recoger requerimientos funcionales
• Gestión de eventos (fecha, lugar, pruebas, categorías).
• Registro de participantes (nadadores, clubes, categorías por edad/género).
• Captura de tiempos: manual, importación de CSV/Excel o integración con sistema de cronometraje.
• Cálculo automático de puntajes y posiciones según reglas FINA / COLDEPORTES.
• Generación de rankings (por prueba, general, club, categoría, rango temporal).
• Reportes y dashboards (históricos, comparativos, estadísticas).
• Roles y permisos (quién edita, quién publica resultados).

c) Requerimientos no funcionales
• Usabilidad web responsiva (móvil y escritorio).
• Disponibilidad / performance (consultas en tiempo real).
• Seguridad (autenticación, cifrado de datos, backups).
• Escalabilidad (más eventos, más nadadores).

### Fase 2 - Diseño de solución -

a) Arquitectura propuesta (3 capas)
• Front-end: SPA en React, Angular o Vue.js
• Back-end / API: Node.js + Express, Django/Flask o .NET Core Web API
• Base de datos relacional: PostgreSQL (por integridad de datos y consultas complejas)
• Cache: Redis (para dashboards en tiempo real)
• Almacenamiento de archivos: S3-compatible (logos, documentos, CSV) 

b) Modelo de datos 
• (ejemplo simplificado)
• Nadador(id, nombre, fecha_nac, género, club_id)
• Club(id, nombre, región, contacto) 
• Evento(id, nombre, fecha, lugar) 
• Prueba(id, evento_id, estilo, distancia, categoría_edad)
• Inscripción(id, nadador_id, prueba_id) 
• Tiempo(id, inscripción_id, cronometrador_id, tiempo_oficial, timestamp) 
• Cronometrador(id, nombre, credencial) • ConfigRanking(prueba, fórmula_puntos, factores) 
• Ranking(prueba_id, nadador_id, posición, puntos) 

c) Diagrama de flujo de datos
El administrador crea evento y pruebas.
Clubes/entrenadores inscriben nadadores.
Durante la competencia, los cronometradores envían tiempos.
El motor de ranking calcula posiciones y puntos.
El front-end muestra resultados y rankings.

### Fase 3 - Plan de desarrollo agíl -

a) Historias de usuario (ejemplos)
• Como administrador, quiero crear/editar un evento para definir lugar y fecha.
• Como cronometra­dor, quiero subir un CSV de tiempos para una prueba.
• Como nadador, quiero ver mi posición y puntos en cada prueba.
• Como público, quiero filtrar resultados por club y categoría.

b) MVP (versión mínima viable)
Gestión de eventos y pruebas
Registro de nadadores y clubes
Captura manual de tiempos y cálculo de posiciones
Visualización básica de resultados 

c) Sprint Planning (2-3 semanas cada uno) 
• Sprint 1: Infraestructura, base de datos, user stories gestión de eventos. 
• Sprint 2: Inscripciones, modelo nadador/club, UI básica. 
• Sprint 3: Captura tiempos + lógica de ranking, API endpoints. 
• Sprint 4: Front-end de resultados, filtros, seguridad básica. 
• Sprint 5+: Reportes avanzados, roles/permisos, optimizaciones.

### Fase 4 - infraestructura y DevOps - 

a) Control de versiones: GitHub/GitLab con ramas feature/master/release

b) Integración continua: GitHub Actions / GitLab CI – tests unitarios y de integración

c) Deliv­ery / Deployment: contenedores Docker + Kubernetes o Docker Compose

d) Entorno de hosting:
• Cloud (AWS, GCP, Azure) o VPS (DigitalOcean)
• Base de datos administrada (RDS, Cloud SQL)

e) Monitoreo y logs: Prometheus + Grafana o ELK stack

### Fase 5 - Pruebas, validación y lanzamiento -

a) Pruebas unitarias y de integración (back-end y front-end)

b) Pruebas de carga (simular múltiples consultas simultáneas)

c) Pruebas de usuario (cronometrajes reales en una competencia pilotos)

d) Corrección de bugs y mejoras de usabilidad

e) Capacitación a usuarios finales (manuales y videos cortos)

f) Go-live y seguimiento post-lanzamiento (soporte 1er mes)

Por ahora la fecha que se escribe esto las tecnologías a usar son variables y muchas partes de las fases son solamente posibilidades y tienen un 90% de probabilidad de tener un cambio, en ultimas es un **roadmap**

Todos los usuarios que lean esto son libres de colaborar con el proyecto con bugs, mejoras de rendimiento, documentación, etc... 
