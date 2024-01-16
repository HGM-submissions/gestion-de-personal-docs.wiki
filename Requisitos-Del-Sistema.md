Las Historias de Usuario, definen la base para el Product Backlog y por tanto los requisitos del sistema. El Product Backlog es una lista ordenada de todo lo que se necesita en el producto y es la única fuente de requisitos para cualquier cambio que se realice en el producto. 

### En esta página:

* [Visión del Producto](#Visión-del-Producto)
* [Stakeholders](#Stakeholders)
* [Historias de Usuario](#Historias-de-Usuario)
* [Estimación de Historias de Usuario](#Estimación-de-Historias-de-Usuario)
* [Priorización del Backlog](#Priorización-del-Backlog)
* [Refinado y Desgloce de Historias más Grandes](#Refinado-y-Desgloce-de-Historias-más-Grandes)
***

# **_Visión del Producto_**

*"Desarrollar un sistema integral y escalable de gestión de personal para hospitales, que permita una eficiente administración y verificación del personal médico y no médico. Este sistema deberá ser intuitivo y seguro, facilitando el registro y seguimiento de información relevante como certificaciones, títulos y asignaciones de turnos. Buscamos mejorar la operatividad del hospital, asegurando que el personal cuente con las credenciales necesarias y esté asignado eficientemente, cumpliendo con las regulaciones y políticas internas, y garantizando una atención médica de calidad para los pacientes."*


# **_Stakeholders_**

1. **Directivos del Hospital**: Son los encargados de tomar decisiones estratégicas y operativas. Buscarán un sistema que facilite la administración y la eficiencia en la gestión del personal.

2. **Personal de Recursos Humanos (RH)**: Se encargan de la contratación, registro, capacitación y gestión general del personal del hospital. Serán usuarios primarios del sistema y requerirán funcionalidades específicas relacionadas con sus tareas diarias.

3. **Médicos y Personal Médico**: Necesitan asegurarse de que sus certificaciones y títulos estén en orden. También usarán el sistema para verificar y ajustar sus turnos. 

4. **Personal Administrativo y No Médico**: Similar al personal médico, necesitarán verificar y ajustar turnos, y asegurarse de que cualquier certificación requerida esté en orden.

5. **Equipo de IT del Hospital**: Serán responsables del mantenimiento, soporte y posibles integraciones del sistema. Es crucial que estén involucrados para entender las especificaciones técnicas y asegurarse de que se ajusten a la infraestructura existente del hospital.

6. **Pacientes y Visitantes**: Aunque no serán usuarios directos del sistema, se beneficiarán indirectamente de una gestión eficiente del personal y de la garantía de que el personal médico tiene las certificaciones adecuadas.

7. **Entidades Reguladoras**: En muchos países, hay entidades que regulan la operación de los hospitales y la certificación del personal médico. Aunque no son usuarios directos, es crucial cumplir con sus regulaciones, por lo que el sistema debe estar diseñado considerando sus requerimientos.

8. **Proveedores Externos**: Estos pueden incluir a proveedores de software relacionado, integraciones con sistemas externos, y terceros que ofrecen capacitaciones o certificaciones que deben ser registradas en el sistema.


# **_Historias de Usuario_**
A continuación se presenta el backlog del producto por medio de las historias de usuario. Se presentan desglosadas en subtareas cuando las historias son muy grandes, priorizadas, y divididas por módulos. 

**Módulo de Registro de Personal**:
    

1. Como personal de RH, quiero registrar la información básica de un empleado para mantener la base de datos actualizada.
2. Como personal de RH, quiero subir documentos escaneados (como diplomas o certificados) para verificar la información proporcionada por un empleado.
3. Como empleado, quiero que mi información personal se mantenga privada y solo sea accesible por personal autorizado.
4. Como personal de RH, quiero asignar una categoría o especialidad al personal médico para una fácil identificación y clasificación.
5. Como personal de RH, quiero tener una opción para registrar a empleados temporales o de planta.
6. Como empleado, quiero poder subir mi foto de perfil para personalizar mi perfil.
7. Como empleado, quiero tener la opción de editar mi información personal en caso de que cambie algún dato (ej. dirección, número de teléfono).
8. Como personal de RH, quiero poder buscar a un empleado por nombre, especialidad o número de identificación.
9. Como administrador, quiero que haya un registro de auditoría cada vez que se realice un cambio en los datos de un empleado.
10. Como personal de RH, quiero poder desactivar temporalmente a un empleado en caso de licencias o ausencias.
11. Como empleado, quiero poder descargar una constancia de mi empleo y datos registrados.
12. Como personal de RH, quiero registrar fechas importantes, como la fecha de inicio y fecha de terminación del contrato de un empleado.
13. Como personal de RH, quiero tener una opción para marcar si un empleado ha pasado por un proceso de inducción o capacitación inicial.
14. Como empleado, quiero recibir una notificación cuando mi registro haya sido completado o modificado.
15. Como personal de RH, quiero poder agrupar a los empleados por departamentos o áreas.
16. Como personal de RH, quiero tener una vista rápida de todos los empleados recién registrados en el último mes.
17. Como administrador, quiero poder exportar la lista de empleados y sus detalles a formatos como Excel o PDF.
18. Como personal de RH, quiero poder registrar múltiples direcciones (ej. dirección personal y dirección para envío de correspondencia) para un empleado.
19. Como empleado, quiero poder registrar emergencias médicas o alergias en mi perfil para casos de emergencia.
20. Como personal de RH, quiero tener un histórico de los cambios de roles o posiciones de un empleado dentro del hospital.


**Módulo de Verificación de Información**:

1. Como personal de RH, quiero verificar la vigencia de las certificaciones y licencias para asegurarme de que todos los empleados cumplan con las normas.
2. Como administrador, quiero recibir alertas sobre certificaciones próximas a caducar para tomar medidas a tiempo.
3. Como empleado, quiero ser notificado antes de que mis certificaciones caduquen para poder renovarlas.
4. Como personal de RH, quiero poder asociar ciertas certificaciones o títulos a especialidades o roles específicos dentro del hospital.
5. Como administrador, quiero establecer periodos de validez predeterminados para diferentes tipos de certificaciones.
6. Como empleado, quiero poder subir evidencia o documentación cuando renuevo una certificación o título.
7. Como personal de RH, quiero contar con una vista rápida de todos los empleados que carecen de certificaciones requeridas.
8. Como administrador, quiero tener un registro de auditoría de todas las verificaciones y cambios realizados en el módulo.
9. Como empleado, quiero recibir confirmación cuando una certificación o título mío haya sido verificado y aprobado.
10. Como personal de RH, quiero tener la capacidad de rechazar ciertos documentos si no cumplen con los estándares o si son inválidos.
11. Como empleado, quiero saber el motivo de rechazo si uno de mis documentos es declinado.
12. Como personal de RH, quiero poder categorizar certificaciones por tipo, como certificados médicos, certificados de especialización, diplomas académicos, etc.
13. Como administrador, quiero establecer roles de verificación para limitar quién puede aprobar o rechazar ciertos documentos.
14. Como personal de RH, quiero poder realizar verificaciones masivas para grandes grupos de empleados simultáneamente.
15. Como administrador, quiero poder integrar bases de datos externas o instituciones de certificación para una verificación automática de algunos títulos o certificados.
16. Como empleado, quiero un área segura y encriptada donde se almacenen mis documentos para garantizar la privacidad.
17. Como personal de RH, quiero tener un historial de todas las certificaciones previas de un empleado, incluso si ya han caducado.
18. Como empleado, quiero poder visualizar todas mis certificaciones y títulos en orden cronológico.
19. Como administrador, quiero generar reportes sobre la verificación de certificaciones para auditorías o inspecciones internas.
20. Como personal de RH, quiero tener la opción de establecer recordatorios personalizados para ciertos empleados o certificaciones que requieran atención especial.


**Módulo de Cuadros de Turnos**:    

1. Como administrador, quiero crear turnos asignando fecha, hora de inicio y fin, y empleado para gestionar eficientemente el personal.
2. Como empleado, quiero visualizar mis turnos en un formato de calendario para planificar mi semana.
3. Como empleado, quiero solicitar cambios de turno en caso de conflictos personales o profesionales.
4. Como administrador, quiero aprobar o rechazar solicitudes de cambio de turno para mantener una operación fluida en el hospital.
5. Como administrador, quiero asignar turnos recurrentes para empleados que tengan horarios fijos.
6. Como empleado, quiero recibir notificaciones sobre cambios o asignaciones de turnos para estar siempre informado.
7. Como administrador, quiero visualizar un panorama general de todos los turnos para asegurar que todas las áreas estén cubiertas.
8. Como personal de RH, quiero poder definir turnos estándar (como turno matutino, vespertino, nocturno) para una asignación más rápida.
9. Como empleado, quiero poder intercambiar turnos con otro empleado a través de una solicitud mutua.
10. Como administrador, quiero recibir alertas de turnos no cubiertos o áreas con falta de personal.
11. Como personal de RH, quiero poder definir días festivos o fechas especiales donde los turnos puedan tener tarifas o duraciones diferentes.
12. Como empleado, quiero ver un histórico de todos mis turnos anteriores.
13. Como administrador, quiero establecer reglas para evitar asignar demasiadas horas seguidas a un mismo empleado.
14. Como empleado, quiero solicitar días libres o vacaciones y visualizar la aprobación o rechazo de estas solicitudes.
15. Como administrador, quiero tener un registro de auditoría de todos los cambios realizados en el módulo de turnos.
16. Como empleado, quiero tener la capacidad de marcar mi asistencia o inicio de turno en el sistema.
17. Como administrador, quiero ver estadísticas de cumplimiento de turnos, incluyendo retrasos o ausencias.
18. Como personal de RH, quiero poder asignar turnos de emergencia o de última hora cuando sea necesario.
19. Como administrador, quiero poder bloquear ciertos turnos o periodos donde no se permitan cambios o solicitudes.
20. Como empleado, quiero recibir recordatorios o alertas sobre mi próximo turno para prepararme adecuadamente.


**Módulo de Reportes**:
    

1. Como administrador, quiero generar un reporte mensual de las horas trabajadas por cada empleado para tener un seguimiento detallado.
2. Como personal de RH, quiero generar un reporte de empleados con certificaciones próximas a caducar para tomar medidas preventivas.
3. Como administrador, quiero visualizar estadísticas sobre la puntualidad y asistencia de los empleados para evaluar el desempeño.
4. Como empleado, quiero solicitar un reporte de mis horas trabajadas y turnos para mis registros personales.
5. Como administrador, quiero generar un reporte sobre las áreas o departamentos con mayor y menor carga de trabajo para redistribuir recursos si es necesario.
6. Como personal de RH, quiero crear un reporte de nuevos empleados registrados en un periodo determinado para llevar un seguimiento de las contrataciones.
7. Como administrador, quiero obtener un reporte de empleados con más solicitudes de cambio de turno para detectar posibles problemas o insatisfacciones.
8. Como personal de RH, quiero poder exportar reportes en formatos comunes como Excel, PDF o CSV.
9. Como administrador, quiero tener plantillas de reportes predefinidos para generarlos rápidamente.
10. Como empleado, quiero poder visualizar un resumen de mis evaluaciones de desempeño en un reporte consolidado.
11. Como administrador, quiero poder programar la generación automática de reportes periódicos y recibirlos por correo electrónico.
12. Como personal de RH, quiero un reporte de empleados que no han pasado por procesos de inducción o capacitaciones mandatorias.
13. Como administrador, quiero visualizar gráficos o visualizaciones de datos para entender rápidamente las tendencias y patrones.
14. Como personal de RH, quiero generar un reporte de empleados con días de vacaciones pendientes de usar.
15. Como empleado, quiero poder generar un reporte de mis logros y certificaciones obtenidas durante mi tiempo de servicio en el hospital.
16. Como administrador, quiero un reporte de incidencias o problemas reportados por los empleados relacionados con los turnos.
17. Como personal de RH, quiero un reporte de empleados que han sido promovidos o han cambiado de rol en el último año.
18. Como administrador, quiero un reporte de carga laboral por hora del día para identificar picos y valles de actividad.
19. Como personal de RH, quiero un reporte de feedback o comentarios de los empleados sobre el sistema o su ambiente laboral.
20. Como administrador, quiero tener acceso a un dashboard en tiempo real con métricas clave sobre el personal, turnos y desempeño.


**Módulo de Roles y Permisos**:    

1. Como administrador, quiero definir roles específicos (como enfermero, doctor, administrativo) y asignarles permisos específicos para mantener la estructura organizativa.
2. Como personal de RH, quiero asignar roles a empleados al momento de su registro o cuando cambian de posición.
3. Como administrador, quiero restringir el acceso a ciertas áreas o funciones del sistema basado en el rol del empleado para mantener la seguridad de la información.
4. Como empleado, quiero conocer los permisos asociados a mi rol para comprender mis capacidades en el sistema.
5. Como administrador, quiero modificar los permisos de un rol en tiempo real en caso de cambios organizativos o de políticas.
6. Como personal de RH, quiero tener un registro histórico de los cambios realizados en roles y permisos para auditorías.
7. Como administrador, quiero crear roles personalizados para adaptarlos a necesidades específicas de la institución.
8. Como empleado, quiero solicitar acceso a ciertas funciones o áreas si considero que es necesario para mi labor.
9. Como administrador, quiero aprobar o rechazar las solicitudes de acceso de los empleados para mantener el control de la información.
10. Como personal de RH, quiero asignar múltiples roles a un empleado si desempeña varias funciones.
11. Como administrador, quiero establecer roles temporales para empleados en prácticas o posiciones temporales.
12. Como empleado, quiero ser notificado si mi rol o permisos cambian.
13. Como administrador, quiero visualizar un informe de los empleados y sus roles para tener una visión clara de la estructura.
14. Como personal de RH, quiero tener plantillas de roles para agilizar el proceso de asignación para empleados de nuevo ingreso.
15. Como administrador, quiero poder restringir la creación o modificación de roles solo a usuarios con permisos específicos.
16. Como empleado, quiero poder ver una descripción detallada de mi rol y responsabilidades asociadas.
17. Como administrador, quiero tener una herramienta de búsqueda para encontrar rápidamente roles o permisos.
18. Como personal de RH, quiero poder copiar permisos de un rol a otro para agilizar la creación de roles similares.
19. Como administrador, quiero un registro de auditoría de quién ha accedido a áreas restringidas o ha intentado acceder sin permisos.
20. Como empleado, quiero poder solicitar cambios en mi rol si considero que no refleja adecuadamente mis responsabilidades actuales.


# **_Estimación de Historias de Usuario_**

Las estimaciones en Scrum a menudo se hacen utilizando puntos de historia (story points) en lugar de tiempo específico. Esto porque los puntos de historia se centran en la complejidad relativa y el esfuerzo requerido, más que en una medida exacta del tiempo. Para esta estimación, usaremos la secuencia de Fibonacci, que es una forma común de hacer estimaciones en Scrum: 1, 2, 3, 5, 8, 13, 21, etc. Cuanto mayor sea el número, más compleja o más tiempo se espera que tome la historia.

### Registro de Personal:

1. Registrar información básica: **3** - La funcionalidad básica pero esencial.
2. Subir documentos escaneados: **5** - Se necesita manejo de archivos y almacenamiento.
3. Privacidad de la información: **8** - Implica seguridad y roles de acceso.
4. Asignar categoría o especialidad: **2** - Básicamente es una etiqueta o categorización.
5. Registrar empleados temporales: **3** - Similar al registro, pero con diferenciadores.
6. Subir foto de perfil: **5** - Similar al manejo de documentos pero con imágenes.
7. Editar información personal: **3** - Una interfaz de edición básica.
8. Buscar empleado por datos: **5** - Requiere una buena función de búsqueda.
9. Registro de auditoría: **8** - Esencial para rastrear cambios.
10. Desactivar empleado temporalmente: **2** - Funcionalidad de cambio de estado.
11. Descargar constancia de empleo: **5** - Generación de un documento.
12. Registrar fechas importantes: **2** - Simplemente añadir campos de fecha.
13. Marcar proceso de inducción: **2** - Campo de verificación.
14. Notificación de registro/modificación: **5** - Sistema de notificaciones.
15. Agrupar empleados por departamento: **3** - Funcionalidad de agrupación y filtrado.
16. Vista de empleados recientes: **2** - Filtrado por fecha de registro.
17. Exportar lista de empleados: **5** - Funcionalidad de exportación.
18. Registrar múltiples direcciones: **3** - Más campos y posiblemente una estructura repetible.
19. Registrar emergencias médicas: **3** - Campos adicionales en el perfil.
20. Histórico de cambios de roles: **8** - Historial y seguimiento de cambios.

### Verificación de Requisitos:

1. Verificar vigencia de certificaciones: **5** - Requiere una función de verificación y fecha.
2. Recibir alertas de certificaciones a caducar: **8** - Sistema de alertas basado en fechas.
3. Notificación de certificaciones a caducar: **5** - Similar a la anterior, pero dirigida al empleado.
4. Asociar certificaciones a roles específicos: **5** - Funcionalidad de asociación y categorización.
5. Establecer periodos de validez predeterminados: **3** - Parámetros configurables de fecha.
6. Subir evidencia de renovación: **5** - Similar al manejo de documentos en el módulo anterior.
7. Vista rápida de empleados sin certificaciones: **5** - Filtrado y vista de datos.
8. Registro de auditoría en el módulo: **8** - Seguimiento de acciones y cambios.
9. Confirmación de verificación de certificación: **3** - Notificación tras una acción.
10. Rechazar documentos inválidos: **5** - Función de rechazo y feedback.
11. Saber motivo de rechazo de documento: **3** - Mensaje o notificación de feedback.
12. Categorizar certificaciones por tipo: **3** - Categorización y etiquetado.
13. Establecer roles de verificación: **8** - Roles y permisos específicos para acciones.
14. Verificaciones masivas: **8** - Funcionalidad que permite acciones en lote.
15. Integrar bases de datos externas: **13** - Requiere integraciones y compatibilidad.
16. Área segura y encriptada para documentos: **8** - Seguridad y encriptación de datos.
17. Historial de certificaciones previas: **5** - Historial y registro de datos antiguos.
18. Visualizar certificaciones en orden: **3** - Ordenamiento y visualización.
19. Reportes de verificación: **8** - Generación de reportes específicos.
20. Recordatorios personalizados: **5** - Configuración y envío de alertas personalizadas.

### Cuadros de Turnos:

1. Crear turnos asignando datos esenciales: **5** - Creación y asignación de turnos.
2. Visualizar turnos en formato de calendario: **8** - Integración con una vista de calendario.
3. Solicitar cambios de turno: **5** - Sistema de solicitud y respuesta.
4. Aprobar o rechazar solicitudes de cambio: **5** - Funcionalidad administrativa.
5. Asignar turnos recurrentes: **8** - Programación y repetición de turnos.
6. Recibir notificaciones sobre cambios de turno: **3** - Sistema de notificaciones.
7. Panorama general de todos los turnos: **5** - Visualización amplia y filtrada.
8. Definir turnos estándar: **3** - Creación y asignación estándar.
9. Intercambiar turnos con solicitud mutua: **5** - Sistema de intercambio y validación.
10. Alertas de turnos no cubiertos: **3** - Alertas basadas en vacíos de programación.
11. Definir días festivos o especiales: **5** - Calendario especial y tarifas.
12. Ver histórico de turnos anteriores: **5** - Registro histórico y visualización.
13. Establecer reglas de asignación: **5** - Parámetros y reglas de validación.
14. Solicitar días libres o vacaciones: **5** - Sistema de solicitud y aprobación.
15. Registro de auditoría de cambios: **8** - Registro detallado y rastreo.
16. Marcar asistencia o inicio de turno: **3** - Funcionalidad de check-in.
17. Estadísticas de cumplimiento de turnos: **8** - Análisis y reporte.
18. Asignar turnos de emergencia: **3** - Funcionalidad rápida de asignación.
19. Bloquear ciertos turnos: **5** - Reglas y bloqueo de slots de tiempo.
20. Recibir recordatorios sobre próximos turnos: **3** - Notificaciones pre-turno.






**Estimación de Historias de Usuario para el Módulo de Reportes:**

1. Reporte mensual de horas trabajadas: **8** - Extracción y presentación de datos detallados.
2. Reporte de certificaciones próximas a caducar: **5** - Filtrado y notificación.
3. Estadísticas sobre puntualidad y asistencia: **8** - Análisis y visualización.
4. Solicitud de reporte de horas y turnos por empleado: **5** - Extracción personalizada.
5. Reporte sobre carga de trabajo por área: **7** - Análisis y comparación.
6. Reporte de nuevos empleados registrados: **5** - Filtrado por periodo.
7. Reporte de solicitudes de cambio de turno: **5** - Extracción y análisis.
8. Exportar reportes en formatos comunes: **5** - Integración y exportación.
9. Plantillas de reportes predefinidos: **7** - Creación y aplicación de plantillas.
10. Resumen de evaluaciones de desempeño: **6** - Consolidación y presentación.
11. Generación automática de reportes periódicos: **8** - Programación y notificación.
12. Reporte de empleados sin inducción o capacitación: **5** - Filtrado y notificación.
13. Visualizaciones de datos en gráficos: **8** - Integración gráfica y análisis.
14. Reporte de días de vacaciones pendientes: **5** - Extracción y presentación.
15. Reporte de logros y certificaciones: **6** - Consolidación y presentación.
16. Reporte de incidencias sobre turnos: **6** - Extracción y análisis.
17. Reporte de cambios de rol o promociones: **5** - Filtrado por periodo y análisis.
18. Reporte de carga laboral por hora: **7** - Análisis por hora y visualización.
19. Reporte de feedback de empleados: **6** - Extracción y presentación.
20. Dashboard en tiempo real: **13** - Integración, actualización y visualización en tiempo real.

### Roles y Permisos:

1. Definir roles y asignar permisos: **8** - Diseño y estructura de roles con funcionalidades asociadas.
2. Asignar roles a empleados: **5** - Integración y asignación de roles a perfiles.
3. Restricción de acceso basada en roles: **9** - Implementación de seguridad y acceso condicional.
4. Conocer permisos por rol: **4** - Visualización de permisos para empleados.
5. Modificar permisos en tiempo real: **7** - Edición y actualización en tiempo real de permisos.
6. Registro histórico de cambios en roles: **6** - Implementación de historial y auditoría.
7. Crear roles personalizados: **6** - Personalización y creación de roles específicos.
8. Solicitud de acceso a funciones: **5** - Sistema de solicitudes y aprobaciones.
9. Aprobar o rechazar solicitudes de acceso: **5** - Gestión de solicitudes de acceso.
10. Asignar múltiples roles a un empleado: **6** - Flexibilidad en la asignación de roles.
11. Establecer roles temporales: **6** - Creación y asignación de roles con limitaciones de tiempo.
12. Notificación de cambios en roles: **4** - Sistema de notificaciones.
13. Informe de empleados y roles: **7** - Extracción, análisis y visualización de datos.
14. Plantillas de roles: **6** - Creación y uso de plantillas predefinidas.
15. Restringir modificación de roles: **5** - Implementación de seguridad y permisos de edición.
16. Descripción detallada de roles: **4** - Presentación y visualización de detalles.
17. Herramienta de búsqueda de roles: **5** - Implementación de búsqueda.
18. Copiar permisos de un rol a otro: **5** - Clonación y asignación de permisos.
19. Registro de auditoría de accesos: **7** - Auditoría de seguridad y reportes.
20. Solicitar cambios en roles: **5** - Sistema de solicitudes y gestión de cambios.


# **_Priorización del Backlog_**

La priorización del backlog es vital para asegurar que las características más importantes y valiosas se desarrollen primero. Esta práctica no solo alinea el trabajo del equipo de desarrollo con los objetivos del negocio, sino que también garantiza la entrega oportuna de funcionalidades que proporcionan el mayor valor al usuario final. Al abordar la priorización, es esencial tener en cuenta varios factores que influyen en la decisión. A continuación, se prioriza cada historia de usuario, teniendo en cuenta estos aspectos clave:

1. **Valor para el Cliente**: Cada historia de usuario debe evaluarse según el valor que aporta al cliente o usuario final. Aquellas funcionalidades que satisfacen necesidades críticas o resuelven problemas significativos deben tener prioridad.
2. **Costo de Implementación y Complejidad Técnica**: Es importante considerar los recursos necesarios para desarrollar cada historia. Las historias que requieren una gran inversión de tiempo y esfuerzo pueden necesitar ser reevaluadas o desglosadas en tareas más pequeñas.
3. **Dependencias**: Algunas historias pueden depender de la finalización de otras. Estas dependencias deben identificarse y planificarse adecuadamente para evitar retrasos.
4. **Riesgo y Incertidumbre**: Historias con un alto grado de incertidumbre o riesgo pueden necesitar ser priorizadas para abordarlas antes y reducir posibles impactos negativos en el proyecto.
5. **Feedback y Aprendizaje**: Priorizar historias que permitan recopilar feedback temprano puede ser crucial para ajustes y mejoras continuas.
6. **Impacto en el Negocio**: Considerar cómo cada historia afecta los objetivos generales del negocio y su rentabilidad.


### Registro de Personal:

**Alta Prioridad (Deben hacerse lo antes posible):**

1. Como administrador, quiero registrar nuevos empleados con toda su información relevante para mantener la base de datos actualizada.
2. Como personal de RH, quiero buscar y visualizar la información de cualquier empleado para gestionar y actualizar datos.
3. Como empleado, quiero poder actualizar mi información personal en caso de que haya cambios o correcciones.
4. Como administrador, quiero tener un registro de auditoría de todos los registros y cambios realizados en el módulo.
5. Como personal de RH, quiero poder categorizar a los empleados por especialidad o área para una búsqueda y gestión más eficientes.
6. Como administrador, quiero establecer roles de acceso para limitar quién puede registrar o editar la información de los empleados.
7. Como administrador, quiero generar reportes con información del personal para revisar y auditar.

Estas historias son esenciales porque establecen la base del sistema y su principal funcionalidad.


**Media Prioridad (Importantes pero no urgentes):**

8. Como personal de RH, quiero importar registros de empleados en masa para agilizar el proceso de incorporación.
9. Como empleado, quiero poder subir documentos relevantes como diplomas, certificaciones y otros comprobantes.
10. Como administrador, quiero poder exportar la información de los empleados para análisis externos o backups.
11. Como empleado, quiero tener un área donde pueda ver mis beneficios, días de vacaciones y otros detalles laborales.
12. Como personal de RH, quiero programar recordatorios para fechas importantes, como renovaciones de certificados o evaluaciones de desempeño.

Estas historias añaden funciones importantes que mejoran la eficiencia y la gestión, pero no son esenciales para iniciar el sistema.


**Baja Prioridad (Pueden esperar, pero serían útiles):**

13. Como personal de RH, quiero tener plantillas de registro para agilizar la incorporación de empleados de ciertos roles o especialidades.
14. Como empleado, quiero recibir notificaciones cuando mi información sea actualizada o modificada.
15. Como administrador, quiero poder archivar registros de empleados que ya no estén activos en lugar de eliminarlos.
16. Como empleado, quiero poder ver una línea de tiempo de mi carrera y cambios de roles dentro del hospital.
17. Como personal de RH, quiero poder hacer notaciones o comentarios en el perfil de un empleado para anotar observaciones o recomendaciones.
18. Como administrador, quiero que el sistema valide automáticamente ciertos campos, como números de licencia o certificaciones, para garantizar la veracidad de la información.
19. Como empleado, quiero que mi perfil muestre logros o reconocimientos obtenidos durante mi tiempo en el hospital.
20. Como personal de RH, quiero recibir alertas o notificaciones sobre registros incompletos o información pendiente de algún empleado.

Aunque estas historias son útiles, no son esenciales para el funcionamiento inicial del módulo y podrían esperar a futuras iteraciones. 

# **_Refinado y Desgloce de Historias más Grandes_**



