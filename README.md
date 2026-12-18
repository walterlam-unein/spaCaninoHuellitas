# Mimo · Spa canino

Agenda de recepción para registrar perros, guardar los datos de su responsable y organizar citas. La página completa está en **`index.html`**, con estilos, JavaScript, imágenes, iconos y tipografía incluidos. Se puede abrir con doble clic en un navegador moderno. No requiere instalación, compilación, claves de API ni conexión a un servidor de datos.

## Cómo publicarla en GitHub Pages

1. Descomprime el archivo ZIP. Sube **`index.html` a la raíz del repositorio** en GitHub. La guía es opcional. Comprueba que puedes ver el archivo directamente al entrar en el repositorio.
2. Confirma los cambios. Si GitHub Pages ya publica esa rama desde la raíz, el sitio se actualizará con el nuevo archivo.
3. Para activar Pages por primera vez, entra en **Settings → Pages**. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama que contiene el archivo (por ejemplo, `main`) y la carpeta **`/(root)`**. Pulsa **Save**.
4. Abre la dirección que indique GitHub. Una dirección de proyecto suele tener la forma `https://USUARIO.github.io/REPOSITORIO/`.

Para enseñar el proyecto usa los datos de ejemplo. GitHub establece [límites al uso comercial de Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/github-pages-limits). Si el objetivo es gestionar un negocio en línea, utiliza un alojamiento que admita ese uso. Consulta también la [guía oficial de publicación](https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Primera reserva

1. En **Agenda**, elige una fecha y pulsa **Registrar mascota**. Escribe el nombre del perro, el responsable y un teléfono de 7 a 15 dígitos. Puedes añadir la raza y una foto JPG, PNG o WebP de hasta 12 MB. Se conserva una miniatura cuadrada.
2. En **Más datos y cuidados** puedes guardar sexo, tamaño, fecha de nacimiento, alergias e indicaciones de manejo.
3. Pulsa **Guardar y agendar**. La ficha queda guardada incluso si cierras la ventana siguiente sin agendar. Si solo quieres registrar al perro, usa **Guardar mascota**.
4. Elige servicio, fecha y hora. Revisa la hora de salida. En **Estado y notas** puedes dejar la cita pendiente de confirmación. Pulsa **Agendar cita**.
5. Para otra visita, elige **Agendar cita** y selecciona la mascota registrada. También puedes crear una ficha breve en ese mismo formulario.

Al abrir la página por primera vez verás ejemplos ficticios. Puedes ocultarlos con el interruptor del encabezado. Al registrar la primera mascota se ocultan automáticamente. Las pruebas con mascotas de ejemplo se descartan al recargar y quedan fuera de las copias de seguridad.

## Uso diario

- **Agenda** muestra las citas de la fecha seleccionada. Los puntos del calendario marcan días con citas pendientes, confirmadas o completadas. En el celular, pulsa **Ver mes** para desplegar el calendario completo.
- **Búsqueda y filtros** permiten localizar citas del día por mascota, responsable, teléfono, raza, tratamiento y estado. En una pantalla amplia puedes imprimir la lista filtrada con los datos de contacto y cuidados. Trata la hoja impresa como información privada.
- **Próximas citas** reúne los turnos pendientes o confirmados que siguen en curso o empezarán más adelante. Aparece cuando se cumple esa condición.
- **Cambios y cancelaciones** se gestionan al abrir una cita. Para cancelar, pulsa **Cambiar estado → Cancelada** y confirma. El turno se libera y queda constancia en el historial. Usa **Reprogramar** para cambiar de fecha, hora o servicio.
- **Recordatorios** permite preparar un texto y copiarlo para enviarlo manualmente. Puedes descargar una cita en formato de calendario `.ics`. Si cambias el horario, actualiza también tu calendario externo.
- **Mascotas** permite buscar, editar y consultar el historial de cada ficha. Eliminar una ficha también elimina sus citas previa confirmación.
- **Servicios** permite añadir tratamientos y editar su duración en intervalos de 15 minutos. Cada reserva conserva la duración y el nombre vigentes al crearla.
- **Ajustes** permite cambiar el nombre, los días y el horario del spa. Inicialmente se atiende una mascota a la vez de 08:00 a 18:00 todos los días, según la fecha y hora del dispositivo. Se ofrecen inicios cada 15 minutos si cabe el servicio completo. Los horarios anteriores al momento de reservar quedan excluidos.

## Datos y copias de seguridad

**La agenda pertenece al navegador y a la dirección desde la que abras la página.** Cada equipo o perfil tiene sus propios registros. Las personas que visiten una dirección pública desde otro equipo no estarán reservando un turno en tu agenda. Para que varios clientes compartan la disponibilidad del spa se necesita un servicio de datos centralizado con control de acceso.

- Abre **Copias de seguridad → Descargar copia (.json)** con regularidad. El archivo incluye fichas, fotos, citas, servicios y ajustes. Guárdalo en privado y fuera del repositorio. Los datos no están cifrados por la aplicación.
- Para trasladar la agenda a otra dirección o equipo, elige **Copias de seguridad → Restaurar desde archivo** en el destino. Revisa los totales y confirma. La restauración reemplaza los datos del destino. Descarga primero una copia si allí tienes información que debas conservar.
- Las pruebas al abrir el HTML con doble clic y el sitio publicado se guardan por separado. Evita la navegación privada. Si se borran los datos del navegador, necesitarás el respaldo.
- Usa un perfil de navegador de acceso restringido. Quien use ese perfil puede ver y modificar la agenda. Evita alojar aplicaciones de terceros bajo el mismo origen web si manejas datos personales.

## Para desarrollo

El HTML contiene secciones sin minificar. Busca `id="estilos"`, `id="agenda"`, `id="datos"`, `id="iconos"` e `id="app"`. La función `initial()` define los valores de un navegador nuevo. El almacenamiento utiliza IndexedDB y, si no está disponible, intenta utilizar localStorage. Si ambos están bloqueados, se muestra una advertencia y la sesión funciona en memoria.

La aplicación admite los respaldos con formato `mimo-v1`. La clave normaliza la ruta de la carpeta y la del archivo `index.html`. La fuente DM Sans y su licencia SIL OFL 1.1 están integradas en la página.
