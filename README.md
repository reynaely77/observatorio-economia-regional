# Observatorio de Economía Regional

Página web de la propuesta. Todo el sitio está en `index.html`.

## Agregar un boletín

1. Sube el PDF a la carpeta `boletines`, con un nombre sin espacios ni acentos, por ejemplo `2027-01.pdf`.
2. Abre `boletines.json` y agrega el número al principio de la lista:

```json
[
  {"titulo": "Enero de 2027", "archivo": "2027-01.pdf", "resumen": "Tema del número"}
]
```

Si hay varios números, separa cada uno con una coma. El `resumen` es opcional.

## Actualizar las cifras

Las cifras de las gráficas están en `index.html`, en la línea que empieza con `const cif=`. Al cambiarlas, revisa también los títulos y textos de cada gráfica, y el archivo `datos/noreste.csv`.

## Actualizar el tablero

Las series del tablero están en `index.html`, en el bloque que empieza con `const ser=`. En cada serie, `C` es Coahuila, `N` es Nuevo León y `T` es Tamaulipas, y los valores van del periodo más antiguo al más reciente. `null` indica que no hay dato. Agrega el valor nuevo al final de los tres estados y también en `datos/series.csv`.

## Créditos

- Cifras: INEGI. Cada gráfica enlaza su boletín.
- Límites municipales: [strotgen/mexico-leaflet](https://github.com/strotgen/mexico-leaflet).
