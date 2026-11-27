# Escenas del silencio

Fondo low-poly para proyectar en clase que reacciona al ruido del aula. Hay tres escenas:

| Escena | Animales |
|---|---|
| **Pecera** | peces de varios colores, medusas y estrellas de mar (con algas, corales y burbujas) |
| **Jungla** | leones, elefantes, jirafas, loros y monos que se columpian y saltan de liana en liana |
| **Granja** | gallinas, vacas, cerdos, ovejas y perros (con granero, silo y valla) |

- **Silencio** → cada cierto tiempo llega un animal nuevo, hasta el máximo.
- **Murmullo** → no llega nadie.
- **Mucho ruido** → aparece «Shhh…», los animales tiemblan y se van uno a uno.

Abrir: <https://dadsilver.github.io/Proyectos-Claude-IA-DCS/escenas-del-silencio/>

Para abrir directamente una escena: `#pecera`, `#jungla` o `#granja` al final del enlace.

## Cómo usarlo

1. Abre la página en el ordenador del proyector y elige la escena.
2. Pulsa **Empezar con el micrófono** y acepta el permiso.
3. Con la clase en silencio: **Ajustes → Calibrar con la clase en silencio**.
4. Pulsa **F** para pantalla completa.

Atajos: **F** pantalla completa · **A** ajustes · **N** añadir animal · **espacio** pausa.

### Ajustes

| Ajuste | Opciones |
|---|---|
| Escena | Pecera, Jungla, Granja |
| En silencio llega un animal cada… | 10 s, 20 s, 30 s, 1 min, 2 min |
| Con mucho ruido se va un animal cada… | 2 s, 4 s, 8 s |
| Máximo de animales | 8, 12, 16, 20 |
| Umbral de silencio | deslizador + calibración automática |
| Medidor de ruido | mostrar / ocultar |
| Avisos de llegada y salida | sí / no |

Los ajustes se guardan en el navegador. **Probar sin micrófono** abre un modo demostración con un deslizador de ruido simulado.

## Privacidad

El sonido se analiza en tiempo real dentro del navegador (Web Audio API) solo para medir el volumen. No se graba ni se envía a ningún servidor.

## Detalles técnicos

- Un único `index.html` sin dependencias, dibujado en `<canvas>`.
- Fondos low-poly generados por código (mallas trianguladas con semilla fija) y animales hechos con polígonos, con patas, colas y alas animadas.
- El micrófono requiere `https` (GitHub Pages) o `localhost`.
