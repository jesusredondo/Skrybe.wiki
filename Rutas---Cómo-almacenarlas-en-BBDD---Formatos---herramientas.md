Alternativas de almacenamiento:

-  GPX: Ficheros XML que son bastante comunes y fáciles de exportar de la mayoría de servicios (Strava, wikiloc...). ¿Pero cómo guardar esto en BBDD? Cómo procesarlo --> Habrá que convertirlo a un objeto que sea un array de puntos.

- GeoJson: Parece la opción obvia si usamos MongoDB. Es la representación en JS de diferentes objetos geoposicionados. Esta es una buena guía para [empezar a comprender GeoJSON](https://developer.here.com/blog/an-introduction-to-geojson). Además tenemos un visor GeoJSON directamente en VSCode con el siguiente plugin: [https://marketplace.visualstudio.com/items?itemName=jumpinjackie.vscode-map-preview](https://marketplace.visualstudio.com/items?itemName=jumpinjackie.vscode-map-preview).

También podemos previsualizar datos (directamente con URL) desde aquí: [http://geojson.tools/](http://geojson.tools/).

- .fit ?¿? Garmin y Strava lo usan, son formatos de garmin para guardar las rutas. No es de fácil manejo para nosotros.


La opción elegida es GeoJSON, las rutas estarán referenciadas como **LineString** o **MultiLineString**. Vamos a centrarnos en los siguientes pasos:

* Subir las rutas al servidor.

* ¿Cómo convertir otros formatos a GeoJSON?: El siguiente repositorio mantiene una librería para realizar este tipo de conversiones que puede ejecutarse con Node.js: https://github.com/tmcw/togeojson --> [Tiene NPM](https://www.npmjs.com/package/@tmcw/togeojson) .  

Añadimos una dependencia mas, [xmldom](https://www.npmjs.com/package/xmldom) para pasar de un fichero a un DOM y poder emplear la librería anterior.


* Mostrar las rutas en un mapa. De nuevo varias opciones (Leaflet, Google Maps, Mapbox...) Parece que la opción sencilla y gratuita es Leaflet, especialmente con el tutorial de añadir [GeoJSON al mapa](https://leafletjs.com/examples/geojson/).