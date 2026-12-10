# Conchena y enguachinao

Trabajo de posicionamiento web para la asignatura **Motores de Búsqueda** (Universidad de Huelva, curso 2026/27).

El objetivo es que una web propia salga lo más arriba posible en Google cuando se buscan juntas dos palabras del habla de Huelva: **conchena** y **enguachinao**.

- **Conchena:** concha de la playa. No está en la RAE, pero en Huelva se dice de toda la vida.
- **Enguachinao:** empapado, harto de agua. Viene de *enguachinar*, que sí está en la RAE.

## Las dos páginas

He hecho dos páginas con dos estrategias distintas para poder compararlas. Están en alojamientos diferentes a propósito, porque Google suele enseñar solo una o dos páginas del mismo sitio.

| | Página A | Página B |
|---|---|---|
| URL | https://manuelmr7.github.io/conchena-enguachinao/ | https://conchena-enguachinao.netlify.app/ |
| Alojamiento | GitHub Pages | Netlify |
| Estrategia | Contenido natural, con ejemplos y fuentes | Palabras clave repetidas a fondo |
| Texto | 374 palabras, 25 apariciones (~7 %) | 234 palabras, 42 apariciones (~18 %) |
| Palabras clave en | La ruta de la URL | El dominio |

Las dos comparten lo básico: título y descripción con las palabras, URL canónica, datos estructurados (FAQ en JSON-LD) y una foto real de una playa de Huelva en la cabecera.

## Estructura

```
docs/index.html      Página A (GitHub Pages, carpeta /docs)
netlify/index.html   Página B (Netlify, publish directory: netlify)
```

Cada página es un único HTML con el CSS dentro, sin JavaScript.

## Fuentes

- RAE, «enguachinar»: https://dle.rae.es/enguachinar
- Diccionario onubense (Huelva 2000): http://www.huelva2000.com/curiosidades/1117-diccionario-onubense-choquero-gueerbano-huelvense.html
- Fítitu, «conchena»: https://fititu.es/definicion/huelva/lepe/conchena-2/
- IAPH, pesca de coquinas en El Rompido: https://www.iaph.es/export/sites/default/galerias/patrimonio-cultural/documentos/atlas/coquinas_rompido.pdf

## Fotos

- Página A: «Playa del Portil - Punta Umbría (Huelva)», de Alejandro Pereira (CC BY 2.0), Wikimedia Commons.
- Página B: «Puesta de Sol en Punta Umbría», de Herrero Uceda (CC BY-SA 4.0), Wikimedia Commons.
