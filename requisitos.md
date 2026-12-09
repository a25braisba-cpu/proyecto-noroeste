# Análisis de requisitos

## Proyecto Noroeste Diseño S.L.

## 1. Requisitos funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RF01 | Implantar un almacenamiento compartido en red para guardar todos los archivos de trabajo en un único sitio y evitar copias duplicadas en los ordenadores. | Must |
| RF02 | Crear un sistema centralizado de cuentas de usuario individuales para los 20 trabajadores, permitiendo crear usuarios nuevos y dar de baja a quienes dejen la empresa. | Must |
| RF03 | Configurar permisos de acceso por departamentos para que las carpetas confidenciales (facturación y nóminas) solo las vean Administración y Dirección. | Must |
| RF04 | Automatizar copias de seguridad diarias de los datos de la empresa, guardando un historial que permita recuperar archivos de los últimos 30 días. | Must |
| RF05 | Habilitar un acceso remoto seguro con conexión cifrada para que al menos 6 trabajadores puedan teletrabajar a la vez desde casa. | Must |
| RF06 | Configurar avisos automáticos por correo o notificación cuando falle algún servidor o dé error una copia de seguridad. | Should |
| RF07 | Montar un panel sencillo para poder revisar de un vistazo el estado general de los equipos y servicios. | Could |

## 2. Requisitos no funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RNF01 | **Capacidad:** El almacenamiento compartido debe tener al menos 4 TB libres útiles para guardar los 2 TB actuales y tener margen para crecer. | Must |
| RNF02 | **Recuperación ante fallos:** Si cae el almacenamiento principal, los trabajadores deben poder volver a acceder a sus datos en menos de 2 horas. | Must |
| RNF03 | **Seguridad:** Las conexiones desde fuera de la oficina deben ir cifradas y los datos sensibles protegidos frente a usuarios sin permiso. | Must |
| RNF04 | **Escalabilidad:** El sistema tiene que permitir añadir más trabajadores y más espacio de disco en el futuro sin tener que cambiar toda la instalación. | Should |

## 3. Justificación de prioridades

- **Requisito:** RF04 (Copias de seguridad automáticas diarias de 30 días)
- **Justificación:** Es prioridad *Must* porque la dirección ha dejado claro que lo más importante es no perder datos de clientes. Como ahora se hacen a mano cuando se acuerdan, automatizarlas es lo primero que hay que asegurar.

- **Requisito:** RF05 (Acceso remoto seguro para 6 personas a la vez)
- **Justificación:** Es prioridad *Must* porque actualmente los que trabajan desde casa se llevan los archivos en pendrives o por correo, lo cual es inseguro y desordena las versiones de los documentos.

- **Requisito:** RF07 (Panel de estado general de los servicios)
- **Justificación:** Es prioridad *Could* porque, aunque viene bien para ver si todo funciona sin tener informáticos en plantilla, lo realmente urgente ya queda cubierto con los avisos automáticos de fallo (RF06).

## 4. Restricciones del proyecto

| ID | Restricción | Implicaciones |
| --- | --- | --- |
| R01 | Presupuesto máximo de 8.000 € | No se puede gastar de más en equipos nuevos o licencias caras; hay que aprovechar lo que ya tiene la empresa. |
| R02 | Plazo máximo de 6 semanas | Hay que repartir bien el trabajo por semanas para que dé tiempo a migrar los datos y probar todo antes de la entrega. |
| R03 | Reutilizar los equipos actuales | Antes de comprar nada nuevo hay que revisar cómo están el servidor de 5 años, el NAS de 4 TB y los 20 ordenadores. |
| R04 | No interrumpir el horario laboral (L-V de 8:00 a 17:00) | Los cambios grandes y el paso de archivos habrá que hacerlos por la tarde o en fin de semana avisando antes a dirección. |
| R05 | Equipo técnico compartido con otros clientes | Nuestros técnicos no están al 100 % solo con este proyecto, así que hay que coordinar bien los días en que intervienen. |

## 5. Criterios de aceptación

| Requisito | Criterio de aceptación |
| --- | --- |
| RF03 | Entrar con la cuenta de un trabajador del departamento técnico y comprobar que el sistema le bloquea el acceso a las carpetas de nóminas y facturación, mientras que un usuario de administración sí puede abrirlas. |
| RF04 | Comprobar que la copia de seguridad se ejecuta sola al final del día sin tocar nada y hacer una prueba borrando un archivo de prueba para verificar que se recupera bien desde la copia. |
| RNF02 | Simular un fallo en el almacenamiento principal y cronometrar cuánto se tarda en volver a dar acceso a los archivos a los ordenadores, comprobando que pasa menos de 2 horas. |

## 6. Información pendiente de confirmar

1. ¿Qué características exactas (memoria RAM, discos y estado) tienen el servidor físico de 5 años y el NAS de 4 TB para saber si se pueden aprovechar?
2. ¿Dónde se van a guardar las copias de seguridad externas (en otro sitio físico o en la nube) para estar cubiertos si pasa algo en la oficina?
3. ¿Qué versión exacta de Windows 11 tienen los 20 ordenadores (Home o Pro) y qué servicio de correo usan actualmente?
4. ¿A qué personas concretas de la empresa les deben llegar los avisos de fallo y quiénes asistirán a la sesión básica de formación?