# XI GLOBAL

Buscador mundial de equipos y sus formaciones más recientes.

## Estado actual
- Interfaz inicial en `index.html`.
- Diseño adaptable a celular y computadora.
- La conexión con datos reales todavía está pendiente.
- No se inventan alineaciones cuando falta información.

## Próximo paso: datos reales
La web estática de GitHub Pages no debe contener una clave privada de API. Para consultar equipos, partidos, alineaciones y transferencias hay que desplegar un servicio intermediario (por ejemplo, Cloudflare Worker), guardar allí la clave del proveedor como secreto y configurar su URL en la variable `API_BASE` de `index.html`.

La cobertura de alineaciones y transferencias depende del proveedor y de cada competición. El escudo del club anterior solo se mostrará cuando exista un registro verificable.

## Publicar con GitHub Pages
1. Abrir Settings del repositorio.
2. Entrar en Pages.
3. En Build and deployment elegir Deploy from a branch.
4. Seleccionar la rama `main` y la carpeta `/(root)`.
5. Guardar y esperar la publicación.

URL esperada: https://ferminlambollafernandez-cpu.github.io/xi-global/
