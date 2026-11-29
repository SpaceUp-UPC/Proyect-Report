<div style="page-break-before: always;"></div>

### Conclusiones


1. El desarrollo de **Sentrya** permitió plantear una solución tecnológica orientada a centralizar la implementación, monitoreo y administración de dispositivos IoT dentro de hogares inteligentes. La propuesta busca reducir la fragmentación existente entre diferentes dispositivos y sistemas, proporcionando al dueño de hogar un único entorno desde el cual consultar el estado de su vivienda, recibir alertas, visualizar mediciones y gestionar los dispositivos instalados.

2. La identificación de dos segmentos principales, **dueños de hogar e implementadores de soluciones Smart Home**, permitió definir funcionalidades diferenciadas de acuerdo con las necesidades de cada tipo de usuario. Mientras el propietario requiere principalmente monitoreo, seguridad, alertas y facilidad de uso, el implementador necesita herramientas para administrar clientes, instalaciones y dispositivos asociados a cada vivienda.

3. El proceso de **Requirements Elicitation & Analysis** permitió transformar las necesidades identificadas durante la investigación en funcionalidades concretas del producto. La definición de épicas, historias de usuario y criterios de aceptación facilitó establecer el alcance funcional de Sentrya y mantener trazabilidad entre las necesidades de los usuarios y las características propuestas para la plataforma.

4. El análisis de soluciones como **Samsung SmartThings, Home Assistant y Google Home** permitió identificar oportunidades de diferenciación para Sentrya. Aunque estas plataformas cuentan con ecosistemas consolidados de automatización, Sentrya plantea complementar la gestión tecnológica del hogar mediante la integración entre propietarios e implementadores especializados, incorporando también seguimiento de instalaciones, mantenimiento y expansión progresiva de las soluciones IoT.

5. La aplicación de **Domain-Driven Design** permitió organizar el sistema alrededor de responsabilidades claramente diferenciadas. La separación en bounded contexts como *Identity & Access Management*, *Space Management*, *IoT Monitoring & Notifications*, *Payment Management* y *Reports & Advanced Features* contribuye a reducir el acoplamiento entre componentes y proporciona una base adecuada para la evolución independiente de las diferentes áreas del sistema.

6. La arquitectura propuesta permite combinar procesamiento en la nube con procesamiento local dentro de la vivienda. La utilización de dispositivos IoT, un **Edge Controller**, comunicación mediante **MQTT**, servicios backend y aplicaciones Web/Mobile permite que Sentrya pueda procesar información generada por sensores y responder ante determinados eventos. La capacidad de procesar situaciones críticas localmente también contribuye a disminuir la dependencia de la conectividad con los servicios cloud.

7. La definición de lineamientos de **UI/UX** permitió establecer una experiencia visual consistente entre las distintas funcionalidades de Sentrya. La organización de información por roles, la utilización de indicadores visuales para representar estados y alertas, y la presentación de mediciones mediante dashboards permiten facilitar la interpretación del estado del hogar para usuarios que no necesariamente cuentan con conocimientos técnicos especializados.

8. La implementación inicial permitió trasladar parte de los requerimientos y diseños realizados a una solución funcional. El uso de **Angular, TypeScript, Angular Material, Git, GitHub y GitHub Pages**, entre otras herramientas, permitió establecer un entorno de desarrollo colaborativo, organizar el código fuente y automatizar parte del proceso de construcción y despliegue del producto.

9. La utilización de prácticas de **gestión de configuración y control de versiones** permitió mantener los componentes principales del proyecto organizados en diferentes repositorios y ramas de desarrollo. Esta estrategia facilita la colaboración entre los integrantes del equipo, mantiene la trazabilidad de los cambios y permite separar el desarrollo de nuevas funcionalidades de las versiones consideradas estables.

10. Finalmente, Sentrya establece una base tecnológica que puede evolucionar progresivamente mediante la incorporación de nuevos sensores, actuadores, soluciones de automatización e integraciones. El enfoque modular definido durante el diseño permite que la propuesta no se limite a los módulos iniciales de seguridad, monitoreo térmico y protección eléctrica, sino que pueda extenderse según las necesidades futuras de los usuarios y la evolución del ecosistema IoT.

### Recomendaciones


1. Ejecutar y documentar una prueba de punta a punta con las cuentas de propietario e implementador. La prueba debe cubrir la creación del espacio, la aceptación de la solicitud de instalación, el alta del dispositivo, la llegada de una lectura y la consulta de la alerta o del historial.

2. Versionar las migraciones y aplicarlas en el entorno de despliegue antes de validar cada servicio. Comprobar la creación y consulta de espacios con una base nueva y registrar el error interno de las consultas fallidas, manteniendo los datos sensibles fuera de los registros.

3. Comprobar que cada propietario e implementador solo pueda acceder a sus espacios, instalaciones, reportes y facturas. Añadir pruebas de autorización por recurso y mantener los secretos de autenticación en variables del entorno de despliegue.

4. Alinear el identificador del espacio y los identificadores de los dispositivos entre el Edge e IoT Monitoring. Medir el tiempo entre la lectura y su visualización, y comprobar la recuperación tras una pérdida de conexión con el broker MQTT.

5. Completar las fuentes de datos de los reportes de instalación y mantenimiento. Validar el historial del hogar con lecturas de la maqueta y probar la generación y descarga en PDF y CSV, incluidos los períodos sin mediciones.

6. Repetir pruebas de usabilidad con ambos segmentos en la versión integrada. Priorizar la guía de primer ingreso, la claridad de las alertas sin depender del color y la comprensión de los estados de solicitudes e instalaciones.

### About the Team


SpaceUp desarrolló Sentrya como parte del curso Desarrollo de Soluciones IoT de la Universidad Peruana de Ciencias Aplicadas. Sus seis integrantes trabajaron en la investigación con usuarios, el diseño de la plataforma y la integración de la aplicación web con los microservicios, el Edge y los dispositivos IoT.

| Integrante | Contribución destacada |
| --- | --- |
| José Luis Martínez Valdivia | Participó en el diseño de los bounded contexts y coordinó actividades de pruebas, validación de servicios y documentación de los sprints. |
| Jorge Francisco Taipe Sangama | Trabajó en los diagramas de arquitectura, la landing page y Space Management. En el Sprint 3 lideró el flujo de implementadores y el catálogo de soluciones. |
| Gerald Patricio Serrano Uchuya | Trabajó en el diseño estratégico con EventStorming y los diagramas de arquitectura. Lideró Identity & Access Management y la documentación de las APIs en el Sprint 2. |
| Pablo Afranio Martinez Gaona | Desarrolló el capítulo de introducción, lideró Payment Management durante el Sprint 2 y participó en la integración del frontend con las APIs y de los dispositivos con el Edge Service. |
| Anderson Ricardo Ventosilla Trujillo | Elaboró historias de usuario, Impact Mapping y Product Backlog. Coordinó actividades de integración entre ESP32 y Edge y de validación de punta a punta. |
| Braulio Rodrigo Torrejon Navarro | Participó en el needfinding y lideró actividades de Report Management, además de la integración del frontend con las APIs y las mejoras de interfaz en el Sprint 3. |

### Bibliografía

- Instituto Nacional de Estadística e Informática. (2026). *Estadísticas de las tecnologías de información y comunicación en los hogares: Informe técnico N.º 1, primer trimestre de 2026*. INEI. https://www.gob.pe/inei

- Organismo Supervisor de la Inversión en Energía y Minería. (s.f.). *Recomendaciones para el uso seguro de la electricidad en el hogar*. Osinergmin. https://www.osinergmin.gob.pe

- Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley.

- Vernon, V. (2013). *Implementing Domain-Driven Design*. Addison-Wesley.

- Gothelf, J., & Seiden, J. (2016). *Lean UX: Designing Great Products with Agile Teams* (2.ª ed.). O'Reilly Media.

- Adzic, G. (2012). *Impact Mapping: Making a Big Impact with Software Products and Projects*. Provoking Thoughts.

- Samsung Electronics. (s.f.). *SmartThings*. https://www.smartthings.com

- Home Assistant. (s.f.). *Home Assistant: Awaken your home*. https://www.home-assistant.io

- Google. (s.f.). *Google Home*. https://home.google.com

## Anexos

#### Anexo A: Enlaces de Repositorios

| Componente | Repositorio |
| --- | --- |
| Informe del proyecto | [Proyect-Report](https://github.com/SpaceUp-UPC/Proyect-Report) |
| Frontend web | [Setrya-Frontend](https://github.com/SpaceUp-UPC/Setrya-Frontend) |
| Identity & Access Management (IAM) | [sentrya-iam-microservice](https://github.com/SpaceUp-UPC/sentrya-iam-microservice) |
| Space Management | [Setrya-SpaceManagement-Service](https://github.com/SpaceUp-UPC/Setrya-SpaceManagement-Service) |
| IoT Monitoring & Notifications | [Setrya-IoTMonitoring-Service](https://github.com/SpaceUp-UPC/Setrya-IoTMonitoring-Service) |
| Payment Management | [sentrya-payment-microservice](https://github.com/SpaceUp-UPC/sentrya-payment-microservice) |
| Report Management | [Setrya-ReportManagement-Service](https://github.com/SpaceUp-UPC/Setrya-ReportManagement-Service) |
| Edge Service | [sentrya-edge-service](https://github.com/SpaceUp-UPC/sentrya-edge-service) |

#### Anexo B: Videos de Exposiciones y Validación

| Entrega o actividad | Plataforma | Enlace |
| --- | --- | --- |
| Entrevistas de investigación | Microsoft Stream | [Entrevistas unidas](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202313458_upc_edu_pe/IQCbt_6Mzl12SJq6qsfCFuxqAR2Ywpzb010_STXjIGtgn6c?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=c4k3Wn) |
| Exposición AV1 | Microsoft Stream | [Video de exposición AV1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202313458_upc_edu_pe/IQDW-q_HEu45Sp9Wbm3C4Zg7Ac9C_V1c2xJLPtEqpcPUyfQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=ssoFne) |
| About the Product | Microsoft Stream | [Video de presentación del producto](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202120011_upc_edu_pe/IQC2HEQ3Pe8KRLCtx8AteTXJAew-r6x1NuZq14Dzs4VSYCw?e=37X5Hz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| Validación del propietario 1 | Microsoft Stream | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202213989_upc_edu_pe/IQAnUyiE6TK7T4HglAQUO7qFAVzlHIgP6ADeAmVtOZWywdY?e=xohTYY) |
| Validación del propietario 2 | Microsoft Stream | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202122876_upc_edu_pe/IQAv9vpNFDFaSakLrkf88be_Aam_Eg0vgnp1sIzNjQcrozI?e=27YTRH) |
| Validación del propietario 3 | YouTube | [Ver entrevista](https://www.youtube.com/watch?v=y2wQrEJUM-8) |
| Validación del implementador 1 | Microsoft Stream | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202313458_upc_edu_pe/IQDgZ9aweA6mSqXu-QNOT0o8AWunsHs_v2GjyCQ7paqwx4c?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bfIH0X) |
| Validación del implementador 2 | YouTube | [Ver entrevista](https://youtu.be/Jx0B4ccVva0) |
| Validación del implementador 3 | Microsoft Stream | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202313458_upc_edu_pe/IQASW5-_eWoBS6TbQAVz5LNyAfKkSWtH5ZyIJaA6WEPdyVI?e=HQhJLz) |
