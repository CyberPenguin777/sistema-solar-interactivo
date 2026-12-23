# Sistema solar interactivo

Ordena los ocho planetas según su distancia al Sol y coloca el cinturón de asteroides entre Marte y Júpiter. Puedes arrastrar las piezas con el ratón o con el dedo.

En el modo cámara, MediaPipe Hands detecta la posición de la mano.

[Abrir el juego](https://cyberpenguin777.github.io/sistema-solar-interactivo/)

![Menú de modos de juego](capturas/menu.png)

[![Tablero del modo táctil para ordenar los planetas](capturas/vista.png)](https://cyberpenguin777.github.io/sistema-solar-interactivo/)

## Recorrido local

```bash
python3 -m pip install fastapi uvicorn
python3 server.py
```

Abre [el menú](http://localhost:8000) y elige un modo. La cámara requiere permiso del navegador. Para probar la interacción sin concederlo, abre [el modo táctil](http://localhost:8000/static/drag.html).

[Manual de uso](https://cyberpenguin777.github.io/sistema-solar-interactivo/manual.html) · [Pedro Cauich](https://github.com/CyberPenguin777)
