# Zonas VAM

App web que calcula la VAM a partir del test de Montreal y, con ella, los ritmos de carrera por zona de entrenamiento. Pensada sobre todo para el móvil.

El historial de tests se guarda solo en el navegador de cada corredor (`localStorage`). No hay servidor ni base de datos.

## Estructura
- `index.html`: la app completa (interfaz y lógica)
- `fonts/`: tipografías Bricolage Grotesque, Public Sans e IBM Plex Mono (licencia OFL)
- `icons/`, `manifest.webmanifest`: icono y datos para añadirla a la pantalla de inicio
- `_headers`: cabeceras de Cloudflare Pages

## Cálculo de la VAM
Datos: tiempo del test (min:s), velocidad de inicio (7 km/h), subida por escalón (1 km/h) y duración del escalón (2 min). La FC máxima es opcional y solo se guarda con el test.

VAM = velocidad del último escalón completado + la parte de la subida que corresponde a cada 30 s completos del escalón sin terminar (0,25 km/h por cada 30 s con los valores por defecto). Ejemplo: 24:30 → 18,25 km/h.

## Escala de zonas
Los límites son % de VT2. Por defecto, VT2 está en el 87 % de la VAM y cada corredor puede ajustarlo entre el 75 y el 95 %.

| Zona | % VT2 |
|---|---|
| Potencia Oxidativa | de VT2 a la VAM |
| MAXLASS | 94–100 |
| Sweet Spot | 88–94 |
| Capacidad Oxidativa Funcional | 75–88 |
| Capacidad Oxidativa Estructural | 55–75 |
| Recuperación Activa | menos de 55 |

Para cambiarla, editar `BASE` y `VTD` al principio del script de `index.html`. Si cambia `VTD`, cambiar también los textos «87 %».

## Carreras de referencia
La línea vertical sitúa 5K, 10K, 21K y HYROX en la zona aproximada en la que se corren. Las posiciones son fijas y están en `CARRERAS`, en `index.html`.

## Despliegue en Cloudflare Pages
Conectar este repositorio en Workers & Pages → Create → Pages → Connect to Git.
- Framework preset: None
- Build command: (vacío)
- Build output directory: `/`

Cada push a `main` se publica automáticamente.

## Probar en local
`npx serve .` y abrir http://localhost:3000
