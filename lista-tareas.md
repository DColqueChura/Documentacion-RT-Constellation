# 📋 PROPUESTA DE PLAN DE TRABAJO (REVISADA)
**Objetivo**: Desacoplamiento del Evaluator hacia un servicio autónomo de ejecución remota de especificaciones mediante RabbitMQ.

## Fase 1: Diseño del Protocolo de Solicitudes y Conexiones (Semanas 1-2)

- Semana 1: Diseñar la estructura del mensaje/DTO de Solicitud de Análisis (AnalysisTask) en formato JSON, conteniendo únicamente los metadatos (property\_name, timestamp, format) y el string de la especificación (specification).

- Semana 2: Extender rabbitmq\_server\_connections.py para agregar el intercambio/cola de envío de tareas desde el Monitor hacia el servicio Evaluator.



## Fase 2: Extracción del Evaluator a Servicio de Ejecución Autónomo (Semanas 3-5)

- Semana 3: Implementar el servicio independiente (evaluator\_service.py) con un bucle de escucha (consumer) sobre la cola de tareas de RabbitMQ.

- Semana 4: Refactorizar los evaluadores concisos (Py, SMT2, SymPy) dentro del nuevo servicio para recibir la especificación directamente y ejecutarla (exec(...), solucionador SMT, etc.).

- Semana 5: Validar que el servicio genere y publique los veredictos y contraejemplos al exchange de analysis\_results existente.



## Fase 3: Adaptación del Monitor e Integración E2E (Semanas 6-7)

- Semana 6: Modificar el Monitor para que ejecute \_build\_spec() en memoria local y sustituya la llamada directa de evaluación por la publicación de AnalysisTask en RabbitMQ.

- Semana 7: Pruebas de integración de extremo a extremo con Monitor y Evaluator corriendo como procesos/contenedores independientes.


## Fase 4: Evaluación de Rendimiento y Escalabilidad (Semanas 8-10)

- Semana 8: Medición de la latencia y el tamaño de los mensajes introducidos por el paso de especificaciones por RabbitMQ vs. la versión acoplada.

- Semana 9: Pruebas de escalabilidad horizontal (paralelización mediante múltiples workers de evaluación consumiendo de la misma cola).

- Semana 10: Consolidación de métricas, tablas y gráficos comparativos.



## Fase 5: Redacción de Memoria y Cierre (Semanas 11-Final)

- Semana 11: Documentación del diseño ligero de mensajería y la nueva arquitectura en el borrador de la memoria.

- Semana 12: Revisión general del documento, correcciones finales y preparación de la presentación.

