# SFMC Automation Health Dashboard

Dashboard operativo para revisar la salud de las automatizaciones de Salesforce Marketing Cloud Engagement desde una CloudPage. Consulta `Automation` y `AutomationInstance` con WSProxy, normaliza los estados y presenta alertas útiles para operación y soporte.

![Vista previa del dashboard](screenshots/dashboard-preview.png)

## Funciones

- Indicadores de automatizaciones totales, ejecutándose, programadas, listas, pausadas y fallidas.
- Detección de ejecuciones prolongadas, programaciones aparentemente vencidas y procesos sin actividad reciente.
- Consulta paginada mediante `ContinueRequest`, limitada a la Business Unit actual con `QueryAllAccounts: false`.
- Recuperación alternativa del historial cuando `AutomationInstance` no acepta el filtro de fecha.
- Filtros por ámbito, estado, tipo, diagnóstico y prioridad.
- Búsqueda por nombre, descripción, Customer Key, Program ID y categoría.
- Detalle lateral con estado, identificadores, últimas instancias y mensajes de error.
- Selector de ventana histórica de 7, 14 o 30 días.
- Exportación de los resultados visibles a CSV.
- Tema claro y oscuro, diseño adaptable y navegación accesible.
- Panel técnico con recuentos, páginas consultadas, modo de recuperación y advertencias.

## Estructura

```text
sfmc-automation-health-dashboard/
├── automation-health-dashboard.html
├── README.md
├── LICENSE
└── screenshots/
    └── dashboard-preview.png
```

## Requisitos

- Salesforce Marketing Cloud Engagement.
- Permiso para crear y publicar CloudPages.
- Acceso de lectura, dentro de la Business Unit, a los objetos SOAP `Automation` y `AutomationInstance`.
- Una estrategia de autenticación y control de acceso adecuada para contenido interno.

No requiere paquetes, compilación ni dependencias externas: HTML, CSS, SSJS y JavaScript están en un solo archivo.

## Instalación

1. Descarga o clona este repositorio.
2. En Marketing Cloud, crea una CloudPage de tipo landing page y abre el editor de código.
3. Copia el contenido de `automation-health-dashboard.html`.
4. Mantén esta línea vacía en Git:

   ```javascript
   ACCESS_TOKEN: "",
   ```

5. En una copia privada destinada al despliegue, configura un valor largo y aleatorio o, preferiblemente, sustituye el control por SSO, un portal autenticado o una capa de acceso corporativa. Nunca confirmes ese valor en Git.
6. Publica la CloudPage únicamente después de aplicar el control de acceso.
7. Abre la página protegida y comprueba la sección técnica. Puedes usar `days=7`, `days=14` o `days=30` para ajustar el historial.

Con `ACCESS_TOKEN` vacío el control incluido queda desactivado y la CloudPage no exige el parámetro `token`. No publiques la página en ese estado sin una capa externa de acceso. El parámetro `token` incluido en la implementación es una protección mínima para entornos controlados: los secretos en una URL pueden quedar registrados en historial, logs, analítica o sistemas intermedios, por lo que no sustituye autenticación real.

## Configuración

| Opción | Valor inicial | Propósito |
| --- | ---: | --- |
| `ACCESS_TOKEN` | `""` | Control opcional por parámetro. Vacío desactiva ese control; protege la CloudPage antes de publicarla. |
| `DEFAULT_LOOKBACK_DAYS` | `14` | Ventana inicial del historial de ejecuciones. |
| `MAX_AUTOMATION_PAGES` | `50` | Máximo de páginas SOAP para automatizaciones. |
| `MAX_INSTANCE_PAGES` | `12` | Máximo de páginas SOAP para instancias. |
| `BATCH_SIZE` | `2500` | Tamaño solicitado para cada lote de WSProxy. |

Los valores máximos deben ajustarse de acuerdo con el volumen, los tiempos de respuesta y los límites operativos de cada cuenta.

## Advertencia de seguridad

> **Una CloudPage publicada puede exponer información interna. Debe protegerse antes de publicarla o compartir su URL.**

El dashboard puede mostrar nombres y descripciones de automatizaciones, Customer Keys, Program IDs, Object IDs, Instance IDs, horarios, frecuencia operativa, estados y mensajes de error. Ese conjunto permite inferir procesos, campañas e integraciones internas.

Medidas recomendadas:

- Aplicar SSO, un portal autenticado, una capa de acceso corporativa o un proxy con identidad.
- Restringir usuarios, redes y Business Units al mínimo necesario.
- No colocar Client ID, Client Secret, MID, credenciales, tokens ni URLs privadas en este repositorio.
- No enviar tokens en enlaces, tickets, capturas, chats o herramientas de analítica.
- Evitar indexación, caché y embebido; revisar también logs y encabezados de la plataforma o proxy.
- Rotar cualquier valor que haya sido expuesto y revisar el acceso periódicamente.
- Validar la salida con datos no sensibles antes de habilitar usuarios finales.

Este repositorio no contiene Client ID, Client Secret, MID, credenciales ni URLs privadas. `ACCESS_TOKEN` se conserva intencionalmente vacío.

## Funcionamiento

1. El SSJS valida el acceso y calcula la fecha de inicio de la ventana histórica.
2. WSProxy recupera todas las páginas disponibles de `Automation`.
3. Se consulta `AutomationInstance` por fecha y se aplican estrategias alternativas si la cuenta no admite ese filtro.
4. El servidor serializa el resultado y lo entrega codificado al navegador.
5. El JavaScript asocia cada automatización con sus instancias, calcula diagnósticos y renderiza métricas, filtros, tabla y detalle.

La consulta permanece en el contexto de la Business Unit actual. Para otras unidades se recomienda desplegar y autorizar una instancia separada en cada contexto, en lugar de ampliar el alcance indiscriminadamente.

## Limitaciones

- Los estados y campos disponibles pueden variar según la configuración de la cuenta y el soporte SOAP de cada objeto.
- Una programación pasada no siempre significa un incidente; el dashboard la marca para revisión operativa.
- El historial puede ser parcial por retención, permisos, límites de páginas o tiempos de respuesta.
- El umbral de ejecución prolongada es de dos horas y el de inactividad reciente es de siete días; ambos están definidos en el JavaScript y pueden adaptarse.

## Licencia

Distribuido bajo la licencia MIT. Consulta [LICENSE](LICENSE).
