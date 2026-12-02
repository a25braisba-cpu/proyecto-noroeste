# Modernización informática de Noroeste Diseño S.L.

## 1. Contexto y situación actual

Noroeste Diseño S.L. es una pequeña empresa dedicada al diseño y desarrollo de proyectos de arquitectura e ingeniería. Actualmente cuenta con 20 trabajadores divididos en tres departamentos:

- **Departamento técnico:** 12 trabajadores.
- **Administración:** 4 trabajadores.
- **Dirección y gestión comercial:** 4 trabajadores.

Con el crecimiento de la empresa, su infraestructura informática se ha ido montando sobre la marcha sin una planificación previa y sin contar con un departamento de informática propio. Ahora mismo disponen de 20 ordenadores con Windows 11, un servidor físico de 5 años, un NAS de 4 TB, una red local Gigabit y fibra óptica de 600 Mbps. El problema principal es que los ~2 TB de archivos de trabajo están repartidos en los ordenadores locales de cada empleado, no hay gestión centralizada de usuarios ni permisos, las copias de seguridad se hacen a mano cuando se acuerdan, no tienen un acceso remoto seguro para teletrabajar, no monitorizan fallos y apenas existe documentación técnica.

## 2. Partes interesadas

| Parte interesada | Interés o necesidad |
| --- | --- |
| Dirección de la empresa | Que el proyecto no supere los 8.000 € ni las 6 semanas, que no se pierdan datos de clientes y que la empresa no tenga que parar su actividad durante días. |
| Departamento técnico (12 trabajadores) | Poder trabajar de forma compartida y ordenada con archivos pesados sin tener varias versiones distintas repartidas por los ordenadores. |
| Departamento de administración (4 trabajadores) | Garantizar que sus documentos sean confidenciales y solo puedan entrar las personas autorizadas. |
| Trabajadores en remoto | Contar con una conexión segura y sencilla para acceder a las carpetas y recursos de la empresa desde casa. |
| Equipo técnico del proyecto | Tener claros los requisitos y límites del cliente para implantar una solución estable, escalable y bien documentada. |

## 3. Problemas y necesidades

| Problema | Necesidad |
| --- | --- |
| Los documentos (~2 TB) están guardados en los PCs individuales, lo que dificulta compartir archivos y provoca duplicidad de versiones. | Implantar un sistema de almacenamiento centralizado para guardar y compartir los archivos de forma ordenada. |
| No existe ningún control centralizado de cuentas de usuario ni de permisos de acceso. | Configurar un sistema centralizado de usuarios y permisos por departamentos para proteger la información sensible. |
| Las copias de seguridad se hacen de forma manual e irregular, con riesgo de perder datos importantes. | Automatizar copias de seguridad periódicas que aseguren poder recuperar los datos ante cualquier fallo. |
| Algunos empleados necesitan trabajar desde casa y no disponen de un acceso remoto seguro. | Habilitar un sistema de acceso remoto seguro para conectarse a la red de la empresa desde el exterior. |
| No hay herramientas para detectar fallos en los equipos o servicios hasta que ya han ocurrido. | Implementar un sistema de monitorización que avise si cae algún servicio o falla algún equipo. |
| Prácticamente no hay documentación técnica sobre cómo está montada la red y los equipos. | Redactar documentación técnica clara y actualizada de toda la nueva infraestructura. |

## 4. Objetivos

### 4.1. Objetivo general

Modernizar y centralizar la infraestructura informática de Noroeste Diseño S.L. en un plazo máximo de 6 semanas y con un presupuesto límite de 8.000 €, asegurando la conservación de todos los datos actuales y evitando paradas importantes durante la jornada laboral.

### 4.2. Objetivos específicos

- Centralizar el 100 % de los documentos de trabajo (~2 TB) en un sistema compartido antes de terminar la semana 5, sin pérdida de archivos durante la migración.
- Crear y configurar las cuentas y permisos de los 20 trabajadores en un sistema centralizado antes de finalizar el proyecto, restringiendo el acceso a los datos confidenciales.
- Poner en marcha copias de seguridad automáticas diarias antes de acabar la semana 3 y comprobar mediante una prueba que los datos se pueden restaurar correctamente.
- Dejar operativos tanto el acceso remoto seguro como el sistema de monitorización de servicios antes de la entrega final en la semana 6.

## 5. Alcance del proyecto

### 5.1. Elementos incluidos

- Estudio, diseño y planificación de la nueva infraestructura.
- Centralización del almacenamiento y migración de los ~2 TB de datos actuales.
- Implantación de un sistema centralizado de gestión de usuarios y permisos por departamento.
- Configuración de copias de seguridad automatizadas y pruebas de restauración.
- Puesta en marcha de un sistema de acceso remoto seguro para teletrabajo.
- Configuración de un sistema de monitorización y alertas de fallos.
- Reutilización de los equipos actuales (PCs, servidor, NAS y red) siempre que sea posible.
- Entrega de la documentación técnica completa del sistema.

### 5.2. Elementos excluidos

- Compra o sustitución de los 20 ordenadores de los puestos de trabajo.
- Mantenimiento técnico o soporte informático continuo una vez entregado el proyecto.
- Obras o cambio completo del cableado de red de la oficina.
- Formación en el uso de los programas de arquitectura o ingeniería de la empresa.

## 6. Entregables

- **Infraestructura informática operativa:** Sistema montado y funcionando con almacenamiento compartido, control de usuarios y permisos, copias automáticas, acceso remoto seguro y monitorización.
- **Datos migrados y verificados:** Los ~2 TB de información de la empresa trasladados al nuevo almacenamiento centralizado sin pérdida de datos.
- **Documentación técnica:** Manuales e inventario de la infraestructura, esquema de carpetas y permisos, procedimiento de copias de seguridad y guía básica para usuarios.
- **Acta de entrega:** Documento firmado por ambas partes que confirma que el proyecto se ha completado según lo acordado.

## 7. Restricciones

| Restricción | Implicaciones para el proyecto |
| --- | --- |
| Presupuesto máximo de 8.000 € | Obliga a controlar mucho los gastos y aprovechar al máximo el hardware que ya tiene la empresa. |
| Plazo máximo de 6 semanas | Requiere organizar bien las tareas y tiempos para no sufrir retrasos en la entrega. |
| Reutilización de equipos existentes | Condiciona el diseño a revisar primero el estado del servidor de 5 años, el NAS de 4 TB y los 20 PCs para ver qué se puede aprovechar. |
| Conservar toda la información actual | Obliga a hacer copias completas antes de mover nada y comprobar que no se corrompe ningún archivo al migrar los 2 TB. |
| Minimizar cortes en horario laboral | Impide hacer migraciones grandes o cambios de red mientras trabajan; habrá que hacerlo fuera de horario o en fin de semana. |
| Solución ampliable a futuro | Requiere dejar el sistema preparado para poder añadir más almacenamiento o más usuarios más adelante sin tener que rehacerlo. |