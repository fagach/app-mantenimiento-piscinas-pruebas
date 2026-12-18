# App Mantenimiento Piscinas — entorno de laboratorio

Este repositorio de GitHub aloja los archivos de la aplicación publicada como entorno de laboratorio. Su objetivo es validar cambios y nuevas funciones por separado de la PWA de producción.

## Separación y datos compartidos

- Los archivos y la publicación de este entorno son independientes de los de producción. Los cambios realizados aquí no modifican por sí solos el repositorio ni la PWA de producción.
- **Importante:** la aplicación de laboratorio está conectada al mismo backend de Google Apps Script, las mismas hojas de Google Sheets y la misma carpeta de fotografías que utiliza producción. Por lo tanto, puede consultar o modificar datos reales y acceder a fotografías reales, según las funciones y permisos utilizados.
- No asumir que las operaciones realizadas en este entorno son simuladas o inocuas. Antes de registrar, editar o eliminar información, verificar el efecto de la operación y actuar con precaución.
- Cualquier cambio que se quiera incorporar a producción debe revisarse y autorizarse expresamente antes de integrarlo o desplegarlo.

## Seguridad

- No publicar credenciales, claves privadas, tokens ni información de usuarios.
- Mantener separados los cambios de este entorno y los de producción.
- No modificar ni desplegar la PWA de producción sin autorización expresa.

Este repositorio contiene los archivos estáticos necesarios para publicar la aplicación del entorno de laboratorio.
