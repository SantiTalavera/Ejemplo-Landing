# Keymex La Plata · Inventario visual y de movimiento

Relevamiento del 1 de diciembre de 2026 para diseñar un prototipo HTML standalone. Las aplicaciones sugeridas son hipótesis de diseño para discutir antes de maquetar.

## Material de Keymex

| Contenido publicado | Uso en la composición |
| --- | --- |
| Identidad de Keymex La Plata, logo y denominación «Le Centre Immobilier La Plata» | Usar el logo existente en el encabezado. Elegir el encuadre de portada dejando aire para la marca. [Logo publicado](https://static.tokkobroker.com/tfw_images/2690_Keymex%20Immobilier%20La%20Plata/logo_web.png) |
| Venta, alquiler, alquiler temporario y búsqueda por ubicación, dirección o calle | Mantener el buscador visible desde el primer encuadre, incluso mientras se reproduce una escena. |
| Propiedades, emprendimientos y categorías como casas, departamentos y terrenos | Usar una propiedad para el recorrido fotográfico y reservar una composición distinta para un edificio en desarrollo. |
| Tasaciones, contacto, reclutamiento, WhatsApp y sede de Calle 11 #809 | Dar acceso directo a las consultas y cerrar con la sede local. |

El sitio identifica a Tokko Broker como proveedor. Para armar el recorrido queda seleccionar una ficha concreta y reunir imágenes de esa misma propiedad. [Sitio de Keymex La Plata](https://www.keymexlaplata.com.ar/)

## Referencias audiovisuales

Se revisaron las portadas y las descripciones recuperadas de los seis videos. La secuencia completa, los tiempos y las herramientas de implementación quedan sin verificar.

| Referencia | Qué se pudo identificar | Qué explorar para Keymex |
| --- | --- | --- |
| [Elypt · website](https://www.tiktok.com/@elyptwebdesign/video/7652034576805629217) | Portada oscura, título a la izquierda y globo terrestre a la derecha. El autor presenta un sitio inmobiliario de lujo. | Probar esa distribución con una vista aérea de La Plata. Su trazado urbano daría identidad local al primer encuadre. |
| [Elypt · tour](https://www.tiktok.com/@elyptwebdesign/video/7648388525255183649) | Una casa ocupa el ancho de la portada y el título se superpone al jardín. La descripción plantea la experiencia de entrar a la vivienda. | Encadenar fachada, umbral e interior de la misma casa. Mantener un punto de referencia entre tomas para que se entienda el recorrido. |
| [We Are Brand](https://www.tiktok.com/@wearebrand.io/video/7620784193626246422) | Título centrado sobre un edificio aislado y fondo claro. La descripción menciona animación inmersiva. | Ensayar una entrada gradual del edificio en la sección de emprendimientos. |
| [Ceng · UI/UX](https://www.tiktok.com/@ceng.uiux/video/7604766022284905729) | Fachada frontal, título de gran escala y franja blanca inferior de controles. | Anclar el buscador al borde inferior de la fotografía y probar su composición vertical en móvil. |
| [Dynexo](https://www.tiktok.com/@dynexo_/video/7687754273312066837) | El autor presenta una web para inmobiliarias. La portada muestra al presentador. | Referencia pendiente de reproducción para evaluar navegación y jerarquía. |
| [Arch AI Lab](https://www.tiktok.com/@arch_ai_lab/video/7708877853709847815) | El autor describe un corte en Revit, renders y video con IA, y una página que ilumina cada piso. | Para un emprendimiento con planos disponibles, vincular un selector de piso con su silueta sobre el corte y la planta correspondiente. |

## Recursos del post de Viktor Oddy

El post enumera siete sitios. Los siguientes usos son propuestas para esta etapa. [Publicación original](https://x.com/viktoroddy/status/2127568531659330044) · [Texto recuperado](https://api.fxtwitter.com/viktoroddy/status/2127568531659330044)

| Recurso | Uso a evaluar |
| --- | --- |
| [MotionSites](https://motionsites.ai) | Buscar referencias de portadas en movimiento. |
| [60fps](https://60fps.design) | Comparar ritmos de transición e interacción. |
| [MotionSites Studio](https://studio.motionsites.ai) | Explorar variantes de una escena de portada. |
| [Retouche](https://retouche.dev) | Evaluar su encaje durante la revisión visual del prototipo. |
| [Curated Design](https://curated.design) | Comparar grillas, márgenes y jerarquía fotográfica. |
| [Fontshare](https://fontshare.com) | Probar familias para títulos sobre foto y etiquetas del buscador. |
| [Spline](https://spline.design) | Explorar una maqueta interactiva si se dispone de geometría del edificio. |

## Primer ensayo de diseño

Empezaría por el tour de una propiedad. Permite probar la idea central con tres buenas fotos y evaluar si el movimiento ayuda a entender el espacio.

| Momento | Material necesario | Comportamiento a ensayar |
| --- | --- | --- |
| Llegada | Fachada apaisada y recorte vertical con la entrada visible | Mostrar la foto desde el primer instante. Si hay un clip del inmueble, probar video con póster y control de pausa. |
| Entrada | Umbral e interior fotografiados en el sentido de avance | Mantener el marco de la imagen con CSS sticky durante un tramo corto. Vincular el fundido entre fotos al avance y retroceso del scroll con una línea de tiempo CSS. [Documentación y demos](https://developer.chrome.com/docs/css-ui/scroll-driven-animations) |
| Salida | Datos de la ficha y acceso a consulta | Liberar la imagen al llegar al último ambiente y dejar la ficha en el flujo normal. En móvil o con movimiento reducido, probar las tres fotos en columna. |

Para la primera maqueta alcanza con HTML, CSS y medios locales. El selector por planta sería un ensayo independiente: una imagen del corte, zonas seleccionables en SVG y botones HTML que actualicen el plano con JavaScript. Su viabilidad depende del material de un emprendimiento concreto.
