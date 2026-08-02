

# Not-AFK

`Not-AFK` es un código minimalista de AHK para no ser detectado nunca como inactivo (AFK).
Cada 30 segundos, si no se detecta ninguna interrupción del usuario, se enviará una entrada de ratón y teclado.

## Uso

### Descarga

Descárgalo desde [aquí](https://github.com/aeghost/Not-AFK/releases/download/Not-AFK.0.1.0/Not-AFK-0.1.0-WASD.zip).

### Ejecutar

Ejecute el binario `Not-AFK.exe`

Si no se detecta ninguna interrupción del usuario en `idleTimeCheck` segundos, se enviará una entrada aleatoria de `keySequence` con un retraso de `rand(0, 1000)` milisegundos.

Luego, si existe, se enviará su opuesto `keySequence` desde `keySequenceOpposite` para evitar que tu personaje caiga desde acantilados, barcos, etc.

El ratón también se moverá.

¡No te preocupes si no ves a tu personaje moverse, las entradas son pulsaciones de tecla de milisegundos, confía, funciona!

### Detener

Para detenerlo, ve a tu barra de tareas, busca el icono del script, haz clic derecho y usa `Exit` o `Suspend`.

![exit.png](https://github.com/aeghost/Not-AFK/blob/main/imgs/exit.jpg?raw=true)

## Ajustes

Puedes agregar teclas a `keySequence` que se añadirán a la secuencia extraída aleatoriamente.

Separa cada tecla con un espacio; para añadir el espacio real, usa {space}.

Para más información, consulta la documentación de `StrSplit` y Secuencias de Teclas del lenguaje AHK.

Ejemplo:
```ahk
keySequence := "z q s d a e"
```

Puedes agregar o eliminar teclas opuestas del diccionario de opuestos de la secuencia de teclas,

Si lo haces, solo se enviará una tecla de la secuencia; si no, si se presiona la tecla, también se enviará la tecla opuesta.

Ejemplo:
```ahk
keySequenceOpposite := { z: "s", s: "z", q: "d", d: "q", e: "e" }
```

## Compilación

Dependencias: Ahk2Exe.exe, Make

Dependencias opcionales: InkScape

Para compilar, ejecuta
```shell
make
```

o

```shell
make Not-AFK.exe
```

## Pruebas

Probado para evitar desconexiones en algunos juegos,

Funciona en:

- New World,
- LoL,
- Sea Of Thieves,
- WoW,
- FF14

## Advertencia

Úsalo bajo tu propio riesgo, pero nunca me ha detectado como "AFK" ningún detector.
