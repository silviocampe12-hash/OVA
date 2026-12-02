# OVA Perfumería

## Catálogo público

El sitio existente sigue en OVA/index.html. Conserva su diseño, galería, categorías, contactos y consulta por WhatsApp. Se agregaron búsqueda por descripción/aromas y sinónimos, recomendación por estación/momento/ocasión/aroma/presupuesto y comparación de hasta tres perfumes. El recomendador usa reglas, no IA externa; las coincidencias textuales se identifican como tales. Las valoraciones no cargadas no aparecen como porcentajes.

## Instalar panel privado (una vez)

1. Abrir Stock Online (la misma planilla vinculada al catálogo) con la cuenta del dueño. Hacer una copia de respaldo.
2. En Extensiones > Apps Script, copiar TODO el archivo apps-script/Code.gs a Código.gs. Desde esta versión el HTML está incluido en ese mismo archivo. No hace falta crear Admin.html en Apps Script; se conserva en GitHub como fuente de referencia. Guardar los cambios.
3. Guardar. Ejecutar la función setup manualmente y autorizar los permisos. Si indica columnas inesperadas, no borrar nada: revisar la planilla. Las columnas A:I permanecen; se preparan J:S. No se asignan cantidades ni valoraciones a los productos antiguos.
4. Implementar > Nueva implementación > Aplicación web. Ejecutar como "Yo"; quién tiene acceso: "Solo yo". No usar "Cualquier persona". El servidor también compara el usuario activo con el usuario efectivo y rechaza accesos no identificados.
5. Abrir la URL /exec con esa cuenta y guardarla como favorito. No publicar el enlace como entrada pública de administración. Para una actualización futura, editar la implementación y seleccionar una nueva versión.
6. Cargar stock inicial real, stock mínimo (si está vacío se usa 3), atributos y presentaciones. El panel acepta hasta tres enlaces de imagen; no sube archivos.

El sitio público sigue leyendo la hoja por Google Visualization (permiso lector). Por tanto, cualquier persona con acceso a la hoja podrá ver las columnas que se agreguen, incluido el stock; no guardar costos, datos personales ni secretos allí. No dar permisos públicos de edición. Para ocultar cantidades habría que separar datos públicos de privados y cambiar la API.

## Comprobaciones antes de producción

- Probar en una vista previa de Netlify (publicar carpeta OVA).
- Buscar "vainilla", "noche" y nombres con acentos; probar categorías, ficha y WhatsApp.
- Seleccionar dos o tres perfumes y verificar precios/atributos y valores sin datos.
- En una copia de la planilla (cambiar SHEET_ID en Code.gs e ID_PLANILLA en script.js), probar creación, edición, stock inicial, entradas y salidas, rechazo de stock negativo, alertas, y actualización masiva con vista previa. La actualización masiva cambia exclusivamente el contado, no el precio de tarjeta; no hay transacción con ediciones manuales en Sheets, evitar editar a mano durante las operaciones.
- Verificar que una cuenta ajena no acceda al panel.
- El logo.jpeg referenciado por el HTML original no está en el repositorio: agregar el original a OVA si no lo aporta el despliegue.

## Netlify
El archivo netlify.toml define la carpeta OVA como raíz publicada y no requiere compilación. La rama de producción es main. El logo.svg es un monograma provisional porque logo.jpeg no estaba versionado. Reemplazarlo por el logo real cuando esté disponible.

### Solución al error «No se encontró el archivo HTML llamado Admin»
El Code.gs actualizado contiene la interfaz completa y doGet utiliza createHtmlOutput, no createHtmlOutputFromFile. Copiar el archivo completo, guardar y probar en Implementaciones de prueba (/dev). Después actualizar la implementación existente con Nueva versión (/exec). Mantener acceso Solo yo.

## Administración ampliada
Actualizar Code.gs y publicar Nueva versión. Ejecutar Preparar planilla para agregar S (Visible); vacío mantiene visible un producto antiguo. Ocultar lo excluye del catálogo, búsqueda, recomendaciones y comparador, pero la fila sigue accesible a lectores de la planilla. El historial se crea como otro archivo de Google Sheets, privado por defecto, y su ID queda en las propiedades del script. No compartirlo públicamente. Registra operaciones realizadas por esta versión del panel, no cambios anteriores ni ediciones manuales. Venta permite indicar unidades e importe total real opcional; otras salidas no son ventas. Una interrupción puede dejar operaciones pendientes para revisión. Los atributos son subjetivos e independientes; incompleto es una alerta, no un bloqueo. Vista previa orientativa y orden de tres URL de fotos; no sube archivos. El código solicita permisos de Sheets para crear el historial. Si cambia el propietario, revisar acceso al archivo privado y configuración del script.
