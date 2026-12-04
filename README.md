# Pixel Dex

Adivina el Pokémon a partir de su sprite pixelado. Juego web con estética de Pokédex retro.

🎮 **Juega aquí:** [pxdex.vercel.app](https://pxdex.vercel.app/)

## Cómo se juega

- Aparece un Pokémon muy pixelado: escribe su nombre y pulsa **Submit**.
- Cada fallo o **Skip** muestra la imagen con más resolución (4 niveles, de Extremo a Fácil).
- Si no lo aciertas en el último nivel, se acaba la partida.
- Cada acierto suma a tu racha, y tu mejor racha se guarda en el navegador.

## Opciones

- Elige qué generaciones entran en juego (Gen 1 a Gen 9).
- Modo **shiny**.
- Ayuda con sprites en las sugerencias de nombres.

## Stack

- [Astro](https://astro.build)
- [Tailwind CSS](https://tailwindcss.com)
- [PokéAPI](https://pokeapi.co) para los datos y los sprites

## Desarrollo local

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # genera ./dist
npm run preview  # previsualiza el build
```

---

Pokémon y sus nombres son marcas de Nintendo, Game Freak y The Pokémon Company. Proyecto fan sin ánimo de lucro.
