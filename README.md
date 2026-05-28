## Visualización básica web

Luego de desplegar el servicio backend, se puede ejecutar el archivo HTML para visualizar los usuarios obtenidos desde el endpoint.

En mi caso utilicé un servidor básico con Python ejecutando el siguiente comando:

```bash id="k3my9t"
python -m http.server 5500
```

El puerto puede cambiarse según necesidad.

Luego se accede desde el navegador a:

```text id="p2ey5u"
http://localhost:5500
```

La visualización web realizada es básica y fue desarrollada únicamente para consumir el endpoint y mostrar la información obtenida de manera simple.
