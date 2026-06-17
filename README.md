# Recursos del prototipo de automatización del TFG

Este repositorio recoge los enlaces a los principales recursos desarrollados como parte del Trabajo Fin de Grado **“Automatización de procesos con RPA”**.

El objetivo de este repositorio es centralizar el acceso a los elementos que forman parte del prototipo de apoyo a la gestión administrativa del proceso de Trabajo Fin de Grado, incluyendo la aplicación desarrollada, el repositorio de datos, los flujos de automatización, el modelo BPMN y los escenarios externos de integración.

## Recursos principales

| Recurso | Descripción | Enlace |
|---|---|---|
| Lista de SharePoint | Repositorio de datos utilizado para almacenar la información del prototipo, incluyendo expedientes, estudiantes, tutores, defensas, restricciones, documentos y notificaciones. | [Acceder a SharePoint](https://uses0.sharepoint.com/:u:/r/sites/tfg-automatizacion-rpa/SitePages/CollabHome.aspx?csf=1&web=1&e=bCaTyi) |
| Aplicación Power Apps | Aplicación de apoyo al coordinador para consultar expedientes, revisar información y lanzar determinadas acciones del proceso. | [Acceder a Power Apps](https://apps.powerapps.com/play/e/default-ef4a684e-81b5-491c-a98e-c7b31be6c469/a/e4fb0424-18ed-4a6a-9c6b-d4539457dea7?tenantId=ef4a684e-81b5-491c-a98e-c7b31be6c469&hint=f668d69e-0921-49e9-98b7-f68d11b4db9d&sourcetime=1781716151451) |
| Repositorio BPMN | Repositorio GitHub con el modelo BPMN AS-IS del proceso administrativo de gestión del TFG. | [Ver repositorio BPMN](https://github.com/pamverper/TFG-ProcesoBPMN.git) |
| Repositorio Power Automate | Repositorio GitHub con los archivos exportados de los flujos de Power Automate desarrollados en el prototipo. | [Ver repositorio de flujos](https://github.com/pamverper/TFG-PowerAutomate.git) |
| Escenario Make.com - Planificación de defensas | Escenario utilizado para procesar los datos consolidados de defensas y generar una propuesta de planificación mediante integración externa. | [Acceder al escenario](https://eu1.make.com/public/shared-scenario/YWXCnlgz8h0/tfg-tribunales-v-final) |
| Escenario Make.com - Resolución de consultas | Escenario utilizado para procesar consultas de estudiantes mediante integración con OpenAI y devolver una respuesta estructurada al flujo correspondiente. | [Acceder al escenario](https://eu1.make.com/public/shared-scenario/Lo1yal6qQpL/tfg-resolucion-de-dudas) |

## Arquitectura general del prototipo

El prototipo se apoya en los siguientes componentes:

- **SharePoint**, utilizado como repositorio centralizado de datos.
- **Power Apps**, utilizado como interfaz de usuario para la gestión del proceso.
- **Power Automate**, utilizado como motor principal de automatización.
- **Make.com**, utilizado como herramienta complementaria de integración externa.
- **OpenAI**, utilizado como apoyo en determinados escenarios de inteligencia artificial.
- **GitHub**, utilizado como soporte documental para almacenar y enlazar los recursos técnicos del proyecto.

## Repositorios relacionados

- [Modelo BPMN del proceso administrativo de gestión del TFG](https://github.com/pamverper/TFG-ProcesoBPMN.git)
- [Flujos de Power Automate del prototipo](https://github.com/pamverper/TFG-PowerAutomate.git)

## Consideraciones de acceso

Algunos recursos pueden requerir permisos específicos de acceso, especialmente aquellos alojados en el entorno de Microsoft 365 o Make.com.

Los enlaces incluidos en este repositorio tienen finalidad documental y de revisión académica. Por motivos de seguridad, no se incluyen contraseñas, claves API, tokens, credenciales, datos personales reales ni información sensible del entorno utilizado.

## Estado del proyecto

Los recursos enlazados forman parte de un prototipo académico desarrollado para el Trabajo Fin de Grado. La solución no sustituye el procedimiento oficial de gestión del TFG, sino que actúa como una propuesta de apoyo para reducir tareas manuales, mejorar la trazabilidad y facilitar la gestión administrativa.

## Autora

Pámela Vera Pérez  
Grado en Ingeniería Informática – Tecnologías Informáticas  
Escuela Técnica Superior de Ingeniería Informática  
Universidad de Sevilla
