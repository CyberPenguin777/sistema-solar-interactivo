# Sistema solar interactivo

El juego consiste en ordenar los planetas según su distancia al Sol. MediaPipe Hands reconoce la posición de la mano frente a la cámara. El visitante puede mover los planetas mediante gestos o elegir el modo táctil y arrastrarlos por la pantalla.

[Abrir el juego](https://cyberpenguin777.github.io/sistema-solar-interactivo/)

[![Tablero del modo táctil para ordenar los planetas](capturas/vista.png)](https://cyberpenguin777.github.io/sistema-solar-interactivo/)

## Recorrido local

```bash
python3 -m pip install -r requirements.txt
python3 server.py
```

Abre [el menú](http://localhost:8000) y elige un modo. La cámara requiere permiso del navegador. Para probar la interacción sin concederlo, abre [el modo táctil](http://localhost:8000/drag.html).

[Manual de uso](manual.html) · [Pedro Cauich](https://github.com/CyberPenguin777)
