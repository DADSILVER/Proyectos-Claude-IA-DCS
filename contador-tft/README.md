# Contador TFT

Contador manual del pool compartido de campeones de Teamfight Tactics para usar durante la partida (en el móvil al lado del PC, o en otra ventana).

Abrir: <https://dadsilver.github.io/Proyectos-Claude-IA-DCS/contador-tft/>

## Qué hace

- **Tu composición**: eliges varios campeones de la lista y aparecen arriba con dos contadores:
  - **Míos**: copias que tienes tú.
  - **Rivales**: copias que ves en los tableros y banquillos del resto (un total para todos).
- Para cada campeón muestra:
  - **Quedan X / pool** con barra de color.
  - **% por tienda**: probabilidad de que salga al menos una copia en la próxima tienda a tu nivel.
  - **~oro para 50%**: oro aproximado que hay que gastar en tiradas para tener un 50% de verlo.
  - **Cuántas te faltan para ★★ y ★★★**, con aviso si ya no quedan suficientes en el pool.
- **Resumen** de la composición: copias que quedan en total y probabilidad de ver al menos uno de tus campeones por tienda.
- **Composiciones guardadas** para cargarlas en la siguiente partida.
- **Nueva partida** (dos toques) pone los contadores a cero y mantiene la composición.
- Filtros por coste, por rasgo y buscador.
- Todo se guarda en el navegador: si recargas a mitad de partida no se pierde nada.

## Datos

- La lista de campeones del set (nombre, coste, rasgos e icono) se descarga de [Community Dragon](https://www.communitydragon.org/) la primera vez (≈4 MB) y se guarda en el navegador. Se refresca cada 12 horas, así que **se actualiza sola cuando sale un set nuevo**.
- En **Ajustes** se puede elegir servidores normales o PBE, idioma de los nombres (español, inglés, francés) y el set.
- **Pool por coste** (set 18): 30 / 25 / 18 / 10 / 9 copias. Editable en Ajustes.
- **Probabilidades de la tienda por nivel**: editables en Ajustes. Los valores por defecto son los del set 18 conocidos (niveles 1–4, 8 y 9) y los habituales de sets anteriores para el resto; revísalos cuando cambie el set.

### Cálculo

Para un campeón de coste *c* a tu nivel:

```
p_hueco  = prob_tienda(nivel, c) × quedan(campeón) / quedan(todos los de coste c)
p_tienda = 1 − (1 − p_hueco)^5
```

Es una aproximación: no tiene en cuenta copias de otros campeones del mismo coste que no estés contando, ni efectos especiales de aumentos o mecánicas del set.

## Normas de Riot

Es una herramienta **manual**: no lee el juego, la pantalla ni la memoria; solo hace cuentas con lo que tú apuntas. La política de Riot para apps y overlays de TFT no permite rastrear automáticamente los campeones de los rivales durante la partida; úsala como lo harías con papel y lápiz.

Contador TFT no está respaldado por Riot Games y no refleja las opiniones de Riot Games ni de nadie implicado oficialmente en la producción o gestión de las propiedades de Riot Games. Riot Games y todas las propiedades asociadas son marcas comerciales o marcas registradas de Riot Games, Inc.
