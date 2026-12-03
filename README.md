# Delta Devs

La portada reúne las tarjetas expandibles de desarrollo web e invitaciones digitales. La invitación conserva cuatro colecciones ilustradas con HTML y CSS para ver ejemplos. El portafolio tipográfico permanece oculto y la portada ya no incluye formulario: sus botones de contacto abren WhatsApp.

## Abrir en Chrome y Visual Studio Code

Descomprime el ZIP si utilizas el paquete de entrega. En Visual Studio Code abre la carpeta que contiene `index.html`. Para ver el sitio en Chrome abre ese archivo. Conserva las carpetas `css/` y `js/` junto a las dos páginas para utilizar los enlaces de contacto.

Si prefieres un servidor local y tienes Python en Windows, ejecuta este comando desde la carpeta del proyecto.

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

Abre `http://127.0.0.1:8000/` en Chrome. Usa Ctrl+C para detener el servidor.

## Recorrer el sitio

- En la portada, **Conoce nuestros servicios** y el enlace **Servicios** llevan a las tarjetas expandibles. Desarrollo web revela landing page, sitio web y hosting. Invitaciones digitales revela bodas, XV años y cumpleaños, además de un enlace a la página con las cuatro colecciones. Cada tarjeta interna se expande para mostrar su descripción y un enlace al ejemplo correspondiente.
- Ambas tarjetas principales muestran el GIF cuando están cerradas y lo ocultan cuando se expanden. **¿Creamos algo juntos?** y **Contacto** abren WhatsApp; la portada ya no muestra formulario.
- En la página de invitaciones, las tarjetas de bodas, XV años, cumpleaños y eventos especiales llevan al contacto por WhatsApp. El nombre del estudio y **Conoce Delta Devs** enlazan a la página principal.
- El enlace del pie abre la página de invitaciones.

## Editar contenido y diseño

El contenido de la portada está en `index.html` y sus estilos se concentran en `css/styles.css`. El hero presenta el texto inicial, el hook, el subtítulo y el enlace a servicios, sin mostrar un logotipo. `assets/backgrounds/hero-identity.svg` se mantiene como fondo gráfico de toda la portada, con una intensidad más baja en modo claro. El SVG entregado se integra como imagen estática. Las variables de marca (`--brand-blue`, `--brand-lilac` y `--brand-violet`) están al inicio del bloque `.home-page`. El botón de tema cambia entre modo oscuro y claro y guarda la preferencia como `delta-devs-theme` en el almacenamiento local del navegador. El imagotipo horizontal de `assets/brand` aparece en la navegación con la variante adecuada para cada tema.

Las tarjetas principales de desarrollo web e invitaciones se expanden al hacer clic. Ambas muestran `assets/services/identidad-grafica.gif` cuando están cerradas y la ocultan al expandirse. Desarrollo web contiene tres tarjetas internas con imágenes de `assets/images/`. Invitaciones contiene tres opciones con muestras ilustradas, descripciones desplegables y enlaces a cada ejemplo en `invitaciones.html`. El portafolio permanece oculto con el atributo `hidden`.

La página de invitaciones conserva su diseño y variables dentro de `invitaciones.html`. `css/styles.css` reúne estilos para las tarjetas, enlaces, estados de foco y ajustes responsivos. `js/main.js` controla las tarjetas expandibles, el tema y los enlaces a WhatsApp configurados.

### Proyectos y muestras

Para cambiar un proyecto, edita la tarjeta `.portfolio-card` en `index.html`. Su bloque `.project-art` contiene el título y el símbolo, y `.project-info` la descripción. Puedes duplicar una tarjeta dentro de `.portfolio-grid` para agregar un proyecto.

Las invitaciones usan las clases `.boda-image`, `.xv-image`, `.cumple-image` y `.evento-image` en `invitaciones.html`. Edita esos bloques para cambiar sus colores y textos. La carpeta `assets/images/` conserva los WebP de la entrega anterior como material disponible. Para usar uno en lugar de una muestra tipográfica, coloca un elemento `img` dentro del bloque de esa muestra, indica su ruta relativa y añade un texto alternativo.

## Configurar contacto

Edita los valores públicos de `js/config.js`.

| Campo | Uso |
| --- | --- |
| `whatsapp` | Número del estudio con código de país. Se conserva el número que figuraba en la invitación original. Un valor vacío desactiva los botones de contacto con JavaScript. |

La página de invitaciones conserva un enlace de WhatsApp como alternativa si el visitante desactiva JavaScript. Si cambias el número, actualiza también el enlace `.whatsapp-button` de `invitaciones.html`.

## Publicar

Sube los dos archivos HTML y las carpetas `css/`, `js/` y `assets/` al directorio público de tu alojamiento estático. Coloca `index.html` en la raíz de ese directorio. Configura el alojamiento para servir los archivos directamente. Comprueba desde tu dominio las tarjetas expandibles, los ejemplos de invitación y el enlace de WhatsApp.
