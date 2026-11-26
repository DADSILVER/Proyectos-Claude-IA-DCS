# Cobertura de tipos

Calculadora de cobertura ofensiva para Pokémon. Eliges los tipos de hasta 4 ataques y te dice contra qué tipos es súper eficaz cada combinación, y **gracias a qué ataque**.

Ejemplo con **Fuego + Planta**:

| Multiplicador | Defensores | Gracias a |
|---|---|---|
| ×2 | Planta, Hielo, Bicho, Acero | Fuego |
| ×2 | Agua, Tierra, Roca | Planta |
| ×½ | Fuego, Dragón | (resisten los dos) |

## Qué muestra

- **Resumen**: cuántos de los 18 tipos simples y de las 153 combinaciones de dos tipos golpeas de forma súper eficaz, con el reparto por multiplicador.
- **Lo que te frena**: tipos o combinaciones que resisten todos tus ataques.
- **Detalle**: cada defensor con el mejor multiplicador (×4, ×2, ×1, ×½, ×¼, ×0) y los ataques que lo consiguen.
- **Mejor tipo para añadir**: con menos de 4 ataques, propone los 3 tipos que más combinaciones dobles añaden a tu cobertura súper eficaz.
- **Enlace para compartir**: la selección se guarda en la URL (por ejemplo `#fuego,planta`).

Abrir: <https://dadsilver.github.io/Proyectos-Claude-IA-DCS/cobertura-tipos/>

## Notas

- Tabla de tipos de la 6.ª generación en adelante (18 tipos, con Hada).
- Solo cuenta los tipos: no tiene en cuenta habilidades (Levitación, Absorbe Agua…), objetos ni ataques con efectos especiales (Liofilización, Telaraña…).
- Las 153 combinaciones dobles son todas las teóricas, aunque algunas no existan en ningún Pokémon.
- Un único `index.html` sin dependencias.

Proyecto de aficionado, sin relación con Nintendo, Game Freak ni The Pokémon Company.
