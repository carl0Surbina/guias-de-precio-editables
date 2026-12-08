# Guías de Precio Editables

Sistema web de guías de precio editables con panel de administración autogestionable para el portafolio de sedes de Common Sense Events Inc.

Proyecto de Residencia Profesional de la carrera de Ingeniería en Sistemas Computacionales, Instituto Tecnológico de Huatabampo (Tecnológico Nacional de México), periodo agosto–diciembre de 2026.

- Residente: Carlos Esteban Urbina Mendívil (No. de control 19600425)
- Asesor interno: José Trinidad Corral Jusacamea
- Asesora externa: Dalys Mendivil, Administradora de Sistemas, Common Sense Events Inc.

## Descripción

Cada sede del portafolio cuenta con una página autocontenida (HTML, CSS y JavaScript en un solo archivo) que integra:

1. **Vista pública**: guía de precios por temporada y día de la semana, paquetes, espacios, servicios adicionales, estimado de inversión y términos de contratación, con diseño adaptable a dispositivos móviles.
2. **Panel de administración**: se abre con el enlace discreto **Staff** situado al pie de la página (o agregando `#admin` a la dirección). Tras capturar la contraseña del equipo, el personal edita textos, precios, imágenes y listas, agrega o elimina elementos y guarda todos los cambios con un solo botón.
3. **Persistencia**: en producción el contenido se lee y se escribe como documento JSON en un servicio de almacenamiento en la nube (JSONBin). En esta copia pública se utiliza el **modo demostración** descrito abajo.

## Sedes incluidas

| No. | Sede | Archivo |
|---|---|---|
| 1 | The Carolina Barn | `carolinabarn-pricing.html` |
| 2 | The Reserve | `reserve-pricing.html` |
| 3 | Creekside | `creekside-pricing.html` |
| 4 | Driftwood (Guntersville, Alabama) | `driftwood-pricing.html` |
| 5 | Launch Pointe | `launchpointe-pricing.html` |
| 6 | Milagro Winery | `milagro-pricing.html` |
| 7 | River Garden | `rivergarden-pricing.html` |
| 8 | The Commons | `thecommons-pricing.html` |
| 9 | The Lodge Alabama | `lodge-pricing.html` |
| 10 | Randhawa Ranch | `randhawa-pricing.html` |
| 11 | Lodi Legion Hall (Lodihall) | `lodihall-pricing.html` |

## Seguridad y modo demostración

Las credenciales de producción **no forman parte de este repositorio**:

- `BIN_ID` y `API_KEY` se sustituyeron por los marcadores `PASTE_YOUR_JSONBIN_BIN_ID` y `PASTE_YOUR_JSONBIN_MASTER_KEY`.
- La contraseña del personal incluida en el contenido por defecto se sustituyó por la contraseña de demostración `demo123`.

Mientras los marcadores no se reemplacen, cada página funciona en modo demostración: el contenido inicial proviene del objeto `DEFAULT_DATA` embebido y los cambios guardados desde el panel se almacenan en `localStorage` del navegador (clave `gpe-demo-<sede>`). Para restablecer el contenido original basta con borrar los datos del sitio en el navegador.

La página de Driftwood no incluye contenido por defecto embebido, ya que en producción lo obtiene exclusivamente del almacenamiento en la nube. Para revisarla en modo local se debe colocar un archivo `driftwood-content.json` junto a la página.

> No publique claves reales en un repositorio público. En producción, la clave de escritura debe resguardarse fuera del código fuente o sustituirse por un intermediario del lado del servidor.

## Ejecución local

```bash
git clone https://github.com/<usuario>/guias-de-precio-editables.git
cd guias-de-precio-editables
python3 -m http.server 8000
```

Abrir `http://localhost:8000/` en el navegador.

## Publicación en GitHub Pages

1. En el repositorio, abrir **Settings → Pages**.
2. En **Build and deployment**, seleccionar **Source: Deploy from a branch**.
3. Elegir la rama `main` y la carpeta `/ (root)`; guardar.
4. Al concluir el despliegue, el sitio queda disponible en `https://<usuario>.github.io/guias-de-precio-editables/`.

El archivo `.nojekyll` evita que GitHub Pages procese el contenido con Jekyll y publica los archivos tal como están.

## Aviso

El contenido comercial (tarifas, textos e imágenes) pertenece a Common Sense Events Inc. y se reproduce únicamente con fines académicos.
