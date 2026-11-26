# Dibujos del silencio

Fondo para proyectar en clase que reacciona al ruido del aula:

- **Silencio** → la tiza va dibujando la silueta de un animal.
- **Murmullo** → el dibujo se para.
- **Mucho ruido** → aparece un «Shhh…» y el dibujo se borra poco a poco (o solo se para, según los ajustes).
- Al completarlo se descubre el animal («¡Es un gato!») y se suma al contador. Después empieza otro.

Animales: gato, búho, ballena, conejo, tortuga, caracol, pez y mariposa.

## Cómo usarlo

1. Abre la página en el ordenador conectado al proyector: <https://dadsilver.github.io/Proyectos-Claude-IA-DCS/dibujos-del-silencio/>
2. Pulsa **Empezar con el micrófono** y acepta el permiso del navegador.
3. Con la clase en silencio, abre **Ajustes → Calibrar con la clase en silencio** (escucha 5 segundos y ajusta el umbral).
4. Pulsa **F** para pantalla completa.

Atajos: **F** pantalla completa · **A** ajustes · **N** siguiente animal · **espacio** pausa.

### Ajustes

| Ajuste | Opciones |
|---|---|
| Silencio necesario para completar un dibujo | 30 s, 1, 2, 3, 5 o 10 min |
| Si hay mucho ruido… | se borra poco a poco / solo se para |
| Umbral de silencio | deslizador + calibración automática |
| Animal | aleatorio o uno concreto |
| Medidor de ruido | mostrar / ocultar |
| Decir qué animal es al terminar | sí / no |

Los ajustes se guardan en el navegador. El botón **Probar sin micrófono** abre un modo demostración con un deslizador de ruido simulado.

## Privacidad

El sonido se analiza en tiempo real dentro del navegador (Web Audio API) solo para medir el volumen. No se graba ni se envía a ningún servidor.

## Detalles técnicos

- Un único `index.html` sin dependencias.
- El micrófono requiere `https` (GitHub Pages) o `localhost`.
- Usa *Wake Lock* (si el navegador lo admite) para que la pantalla no se apague.
