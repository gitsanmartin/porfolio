<div align="center">
<h2>
    Portafolio personal minimalista
</h2>
</div>

Sitio estático generado con Astro a partir de un CV en formato [JSON Resume](https://jsonresume.org/schema/).

## Stack

- [**Astro**](https://astro.build/) - El framework web de la nueva época.
- [**TypeScript**](https://www.typescriptlang.org/) - JavaScript con sintaxis de tipado.
- [**Hotkeypad**](https://github.com/jesubohr/hotkeypad) - Paleta de comandos con atajos de teclado hecha con Vanilla JS.

## Requisitos

- Node.js **22.12.0** o superior (ver `.nvmrc`).
- pnpm.

## 🧞 Comandos

Todos los comandos se ejecutan desde la raíz del proyecto:

| Comando                   | Acción                                                  |
| :------------------------ | :------------------------------------------------------ |
| `pnpm install`            | Instala las dependencias                                |
| `pnpm dev`                | Inicia el servidor local en `localhost:4321`            |
| `pnpm build`              | Comprueba los tipos y genera el sitio en `./dist/`      |
| `pnpm preview`            | Previsualiza el build antes de publicar                 |
| `pnpm astro ...`          | Ejecuta comandos de la CLI, por ejemplo `astro check`   |

## Deploy

El sitio es completamente estático. El workflow de GitHub Actions compila `dist/` y lo publica en GitHub Pages (<https://gitsanmartin.github.io/porfolio/>).

> [!NOTE]
>
> - Esquema del JSON de CV de <a href="https://jsonresume.org/schema/">jsonresume.org</a>
> - Basado en el diseño de <a href="https://github.com/BartoszJarocki/cv">Bartosz Jarocki</a>
> - Basado en el repositorio de <a href="https://github.com/midudev/minimalist-portfolio-json">Miguel Ángel Durán</a>
