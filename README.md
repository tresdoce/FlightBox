<p align="center"><img src="header.png" alt="FlightBox: el cielo de tu casa, en tu escritorio" width="100%"></p>

<p align="center">
  <a href="https://tresdoce.github.io/FlightBox/"><b>Sitio</b></a> ·
  <a href="https://github.com/tresdoce/FlightBox/releases/latest/download/flightboxos.bin">Descargar FlightBoxOS</a> ·
  <a href="https://tresdoce.github.io/FlightBox/guia-flightbox.pdf">Guía de uso</a> ·
  <a href="https://github.com/tresdoce/FlightBox/releases">Novedades</a>
</p>

# FlightBox

Un radar de escritorio: una pantalla chica que muestra en vivo cada aeronave que pasa cerca de tu casa. De dónde viene, a dónde va, a qué altura vuela, qué modelo es y hasta su foto. Cuando no pasa ninguna, te muestra la hora, el clima del aeropuerto más cercano y un radar buscando aeronaves.

<p align="center"><img src="flightbox.jpg" alt="FlightBox en su base mostrando un vuelo de Aeroparque a Bariloche" width="640"></p>

## Qué muestra

| Hoja | Qué ves |
|---|---|
| **El vuelo** | Número de vuelo, aerolínea, origen y destino, cuánto le falta y si está subiendo, bajando o nivelado |
| **La aeronave** | Foto real, modelo, matrícula y operador |
| **Los datos** | Altitud, velocidad, rumbo, distancia y squawk, con un radar |
| **Sin tráfico** | La hora, el clima del aeropuerto más cercano y un radar buscando aeronaves |

Todo se configura desde el celular: Wi-Fi, ubicación, distancia, modo noche, filtros y avisos. Tiene batería para unas 2 horas sin cable y carga por USB-C.

## Controles y luz

Mirándolo de frente: el USB-C a la izquierda, el interruptor en el costado derecho, el botón **BOOT** (naranja) arriba y el orificio de **RESET** abajo.

| Control | Qué hace |
|---|---|
| Interruptor del costado | Prende y apaga el FlightBox |
| BOOT, toque corto | Muestra el QR para abrir la configuración |
| BOOT, 3 segundos | Abre la red FlightBox para cambiar de Wi-Fi |
| BOOT, 10 segundos | Vuelve a como vino de fábrica |
| RESET (con un clip) | Reinicia el FlightBox |

La luz se ve por la ranura de arriba:

| Luz | Qué significa |
|---|---|
| Celeste que respira | Falta terminar la configuración |
| Ámbar | Se quedó sin Wi-Fi y está reintentando |
| Verde que respira | Se está actualizando (no lo desenchufes) |
| Dos destellos rojos | Batería baja |
| Rojo, naranja, violeta o amarillo | Pasa una aeronave especial: emergencia, militar, rara o muy baja |

## Primeros pasos

1. Prendelo con el interruptor del costado (o enchufalo al USB-C).
2. En la pantalla aparece un código QR: escanealo con el celular y conectate a la red **FlightBox**.
3. Elegí tu Wi-Fi y terminá la configuración en la página que se abre.

El detalle completo, qué significa cada luz y qué hacer si algo no anda están en la **[guía de uso (PDF)](https://tresdoce.github.io/FlightBox/guia-flightbox.pdf)**.

## Actualizaciones

El firmware del FlightBox se llama **FlightBoxOS** y **se actualiza solo** por Internet, una vez por día, cuando no pasa ninguna aeronave o de noche.

Si alguna vez lo necesitás, también lo podés instalar con una tarjeta microSD:

1. Bajá [`flightboxos.bin`](https://github.com/tresdoce/FlightBox/releases/latest/download/flightboxos.bin) (siempre es la última versión).
2. Copialo a una microSD (FAT32), suelto y con ese nombre exacto.
3. Apagá el FlightBox, sacalo de la base y corré la tapa de atrás hacia abajo. La tarjeta va en el lector, debajo de la batería (se despega).
4. Prendelo: se reinicia solo con la versión nueva.

Qué cambió en cada versión: [novedades de cada versión](https://github.com/tresdoce/FlightBox/releases).

---

<sub>Los datos de las aeronaves vienen de [OpenSky Network](https://opensky-network.org). Este repositorio publica solo las versiones de FlightBoxOS y el sitio.</sub>
