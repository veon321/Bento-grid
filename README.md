# Frontend Mentor - Bento grid solution

This is a clean, responsive, and modern solution to the Bento grid challenge on Frontend Mentor.

## Links

- Solution URL: [https://github.com/veon321/Bento-grid](https://github.com/veon321/Bento-grid)
- Live Site URL: [https://veon321.github.io/Bento-grid/](https://veon321.github.io/Bento-grid/)

## Built with

- **Semantic HTML5 markup**: Structured using appropriate layout elements (`<main>` and `<section>`) to establish a clean DOM tree, ensuring optimal readability and semantic clarity for search engines and assistive technologies.
- **CSS Custom Properties (Variables)**: Implemented for strict adherence to the challenge's active design system, encapsulating the required HSL color tokens (`--purple-500`, `--yellow-500`, etc.) and typography parameters.
- **CSS Grid Layout**: Utilized as the core architecture to map the asymmetrical, multi-column "Bento Box" interface across a two-dimensional grid system with explicit axis control.
- **Flexbox Layout**: Employed internally within individual grid cards to control the alignment of headers, paragraph copy, and localized asset distribution.

## Features

- **Asymmetrical Two-Dimensional Grid Alignment**: Leverages explicit `grid-column` and `grid-row` span mapping to flawlessly position tiles of varying heights and widths, ensuring a rigid layout structure that mimics the professional Figma design.
- **Seamless Overflow Composition**: Employs structural container clipping (`overflow: hidden`) combined with selective coordinate offsets (negative margins) to elegantly crop interface assets (like the calendar illustration), adding depth and a native-app feel to the components.
- **Adaptive Single-Column Reflow**: Utilizes responsive media queries to dynamically dissolve the multi-column desktop matrix into a streamlined, high-contrast vertical column on mobile viewports, maintaining ideal readability.
- **Optimized Asset Containment**: Controls vector illustration rendering through strict bounding rules (`max-width`, `display: block`), ensuring images scale proportionally without inducing structural layout shifts (CLS) across the viewport continuum.
