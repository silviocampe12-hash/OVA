# OVA Perfumería

## Catálogo público

El sitio existente sigue en OVA/index.html. Conserva su diseño, galería, categorías, contactos y consulta por WhatsApp. Se agregaron búsqueda por descripción/aromas y sinónimos, recomendación por estación/momento/ocasión/aroma/presupuesto y comparación de hasta tres perfumes. El recomendador usa reglas, no IA externa; las coincidencias textuales se identifican como tales. Las valoraciones no cargadas no aparecen como porcentajes.

## Instalar panel privado (una vez)

1. Abrir Stock Online (la misma planilla vinculada al catálogo) con la cuenta del dueño. Hacer una copia de respaldo.
2. En Extensiones > Apps Script, crear o abrir un proyecto. Copiar el contenido de apps-script/Code.gs a un archivo de script Code.gs y crear un archivo HTML llamado Admin con el contenido de apps-script/Admin.html.
3. Guardar. Ejecutar la función setup manualmente y autorizar los permisos. Si indica columnas inesperadas, no borrar nada: revisar la planilla. Las columnas A:I permanecen; se preparan J:R. No se asignan cantidades ni valoraciones a los productos antiguos.
4. Implementar > Nueva implementación > Aplicación web. Ejecutar como "Yo"; quién tiene acceso: "Solo yo". No usar "Cualquier persona". El servidor también compara el usuario activo con el usuario efectivo y rechaza accesos no identificados.
5. Abrir la URL /exec con esa cuenta y guardarla como favorito. No publicar el enlace como entrada pública de administración. Para una actualización futura, editar la implementación y seleccionar una nueva versión.
6. Cargar stock inicial real, stock mínimo (si está vacío se usa 3), atributos y presentaciones. El panel acepta hasta tres enlaces de imagen; no sube archivos.

El sitio público sigue leyendo la hoja por Google Visualization (permiso lector). Por tanto, cualquier persona con acceso a la hoja podrá ver las columnas que se agreguen, incluido el stock; no guardar costos, datos personales ni secretos allí. No dar permisos públicos de edición. Para ocultar cantidades habría que separar datos públicos de privados y cambiar la API.

## Comprobaciones antes de producción

- Probar la rama en una vista previa de Netlify (publicar carpeta OVA).
- Buscar "vainilla", "noche" y nombres con acentos; probar categorías, ficha y WhatsApp.
- Seleccionar dos o tres perfumes y verificar precios/atributos y valores sin datos.
- En una copia de la planilla (cambiar SHEET_ID en Code.gs e ID_PLANILLA en script.js), probar creación, edición, stock inicial, entradas y salidas, rechazo de stock negativo, alertas, y actualización masiva con vista previa. La actualización masiva cambia exclusivamente el contado, no el precio de tarjeta; no hay transacción con ediciones manuales en Sheets, evitar editar a mano durante las operaciones.
- Verificar que una cuenta ajena no acceda al panel.
- El logo.jpeg referenciado por el HTML original no está en el repositorio: agregar el original a OVA si no lo aporta el despliegue.

## Netlify
El archivo netlify.toml define la carpeta OVA como raíz publicada y no requiere compilación. Para probar, seleccionar la rama ova-panel-y-catalogo; activar deploy previews si se desea. El logo.svg es un monograma provisional porque logo.jpeg no estaba versionado. Reemplazarlo por el logo real cuando esté disponible.
