# RBN Client: guía de uso / user guide

[Español](#español) · [English](#english)

## Español

RBN Client muestra en directo las señales que escuchan los receptores automáticos (*skimmers*) de la [Reverse Beacon Network](https://www.reversebeacon.net/). Es un cliente no oficial, gratuito y de código abierto. Funciona en Android 8.0 o posterior y necesita conexión a internet.

### Primeros pasos

1. Abre la app y escribe **tu indicativo**. La Reverse Beacon Network lo pide al conectar. Se envía **sin cifrar**; consulta la [política de privacidad](https://github.com/jipipayo/RBN-Client-for-android/blob/master/PRIVACY.md).
2. Elige las **fuentes**: *CW y RTTY*, *Digital (FT8/FT4)* o las dos.
3. Pulsa **Guardar**. Arriba verás el estado de cada fuente: *Conectando…*, *Conectado* o *Desconectado*. Si se corta, la app vuelve a intentarlo.

Puedes cambiar el indicativo y las fuentes en **Ajustes**.

### La lista de estaciones

Cada fila es una señal. Los reportes de la misma estación y modo, separados como mucho 0,5 kHz y 3 minutos, se agrupan en una sola. La señal más reciente aparece arriba.

| Dato | Significado |
|---|---|
| Bandera, indicativo y país | La estación escuchada |
| Modo | CW, RTTY, FT8, FT4… |
| dB | La mejor relación señal/ruido del grupo |
| WPM | Velocidad del último reporte, cuando la incluye |
| Receptores | Cuántos receptores distintos la han oído |
| Número a la derecha | Frecuencia en kHz |
| Hora con Z | Último reporte, en UTC |

El país se deduce del indicativo, así que puede no coincidir con la ubicación real de la estación.

### Pausa

Pulsa **Pausa** para congelar la lista y leerla con calma. La app sigue recibiendo y te indica cuántos reportes nuevos han llegado. Pulsa **Seguir** para volver al directo.

### Detalle de una estación

Toca una fila para ver:

- País y continente.
- Frecuencia media, modo, velocidad media y tipo de llamada (por ejemplo CQ).
- **Última escucha**, en UTC y en tu hora local.
- **Ver en QRZ.com**.
- La lista de reportes, con el receptor, su país, la señal, la velocidad, la frecuencia y la hora.

Si tocas un **receptor** se despliegan dos opciones:

- **Ver en QRZ.com**.
- **Escuchar solo este receptor**: filtra la lista por él y quita la pausa. Sustituye a la selección de receptores que tuvieras.

### Filtros

Pulsa **Filtros** y, al terminar, **Hecho**. Las opciones **marcadas se ven**; desmarca lo que quieras ocultar. Los filtros se guardan al cerrar la app.

- **Bandas:** de 160 m a 2 m.
- **Modos.**
- **Velocidad CW:** rango entre 5 y 60+ WPM. Los extremos significan "sin límite". Solo afecta a CW.
- **Continente de la estación escuchada.**
- **Continente del receptor:** útil para saber qué se está oyendo cerca de ti.
- **Elegir receptores:** al contrario que los anteriores, aquí marcas **los que quieres ver**. Sin marcar ninguno se ven todos. Salen agrupados por país y solo de los continentes activos.

Mientras haya receptores elegidos, la pantalla principal lo indica y ofrece **Quitar selección de receptores**.

#### Ejemplo: qué se oye desde España

1. En *Filtros*, abre **Elegir receptores**.
2. Marca los receptores que aparezcan bajo **España**.
3. Pulsa **Hecho**.

La lista de receptores se llena según la app los va oyendo, así que recién abierta puede estar incompleta. Baleares, Canarias y Ceuta y Melilla aparecen por separado.

### Preguntas frecuentes

**No aparece nada ("Esperando spots…").** Comprueba que las fuentes salen como *Conectado* y revisa los filtros, en especial la selección de receptores.

**La lista va lenta con pocos receptores elegidos.** Es normal: solo ves lo que oyen esos receptores.

**¿Sigue recibiendo en segundo plano?** No. Unos segundos después de salir de la app se corta la conexión, y se reanuda al volver.

**¿Se guardan los spots?** No. La app solo mantiene en memoria los más recientes.

**Aparece "Líneas no reconocidas".** El servidor ha enviado algo que la app no ha sabido interpretar. Pulsa **Copiar la última** y adjúntala en una [incidencia](https://github.com/jipipayo/RBN-Client-for-android/issues).

**Una estación sale sin bandera.** Algunas entidades no tienen bandera disponible.

### Contacto y créditos

- Fallos e ideas: [incidencias en GitHub](https://github.com/jipipayo/RBN-Client-for-android/issues) o rbn-client.rocking950@passinbox.com
- Reescritura de [ReverseBeaconClient](https://github.com/camilstaps/ReverseBeaconClient), de Camil Staps.
- Fichero de países de Jim Reisert, AD1C ([country-files.com](https://www.country-files.com/)).
- Licencia GNU GPL v3.

---

## English

RBN Client shows, live, the signals heard by the automatic receivers (*skimmers*) of the [Reverse Beacon Network](https://www.reversebeacon.net/). It is an unofficial, free and open source client. It runs on Android 8.0 or later and needs an internet connection.

### Getting started

1. Open the app and enter **your callsign**. The Reverse Beacon Network asks for it when you connect. It is sent **unencrypted**; see the [privacy policy](https://github.com/jipipayo/RBN-Client-for-android/blob/master/PRIVACY.md).
2. Choose the **feeds**: *CW and RTTY*, *Digital (FT8/FT4)* or both.
3. Tap **Save**. The status of each feed is shown at the top: *Connecting…*, *Connected* or *Disconnected*. If the connection drops, the app retries.

You can change the callsign and feeds in **Settings**.

### The station list

Each row is a signal. Reports of the same station and mode, no more than 0.5 kHz and 3 minutes apart, are grouped together. The most recent signal is on top.

| Item | Meaning |
|---|---|
| Flag, callsign and country | The station heard |
| Mode | CW, RTTY, FT8, FT4… |
| dB | Best signal-to-noise ratio in the group |
| WPM | Speed in the latest report, when it has one |
| Skimmers | How many different receivers heard it |
| Number on the right | Frequency in kHz |
| Time with Z | Latest report, in UTC |

The country is derived from the callsign, so it may differ from the actual location of the station.

### Pause

Tap **Pause** to freeze the list and read it at your own pace. The app keeps receiving and tells you how many new reports have arrived. Tap **Resume** to go back to live.

### Station details

Tap a row to see:

- Country and continent.
- Average frequency, mode, average speed and type of call (for example CQ).
- **Last heard**, in UTC and in your local time.
- **Open in QRZ.com**.
- The list of reports, with receiver, country, signal, speed, frequency and time.

Tapping a **receiver** unfolds two actions:

- **Open in QRZ.com**.
- **Listen to this receiver only**: filters the list by it and ends the pause. It replaces any receiver selection you had.

### Filters

Tap **Filters**, and **Done** when finished. **Selected options are shown**; deselect what you want to hide. Filters are kept when you close the app.

- **Bands:** 160 m to 2 m.
- **Modes.**
- **CW speed:** a range between 5 and 60+ WPM. The ends mean "no limit". It only affects CW.
- **Continent of the heard station.**
- **Continent of the skimmer:** useful to see what is being heard near you.
- **Choose receivers:** unlike the filters above, here you select **the ones you want to see**. With none selected, all are shown. They are grouped by country, and only those on enabled continents are listed.

While receivers are selected, the main screen says so and offers **Clear receiver selection**.

#### Example: what is being heard from Spain

1. In *Filters*, open **Choose receivers**.
2. Select the receivers listed under **Spain**.
3. Tap **Done**.

The receiver list fills up as the app hears them, so it may be incomplete just after opening. The Balearic Islands, Canary Islands, and Ceuta and Melilla are listed separately.

### FAQ

**Nothing shows up ("Waiting for spots…").** Check that the feeds say *Connected* and review your filters, especially the receiver selection.

**The list moves slowly with few receivers selected.** That is expected: you only see what those receivers hear.

**Does it keep receiving in the background?** No. The connection closes a few seconds after you leave the app and resumes when you return.

**Are spots saved?** No. The app only keeps the most recent ones in memory.

**"Unrecognized lines" appears.** The server sent something the app could not read. Tap **Copy last** and paste it into an [issue](https://github.com/jipipayo/RBN-Client-for-android/issues).

**A station has no flag.** Some entities have no flag available.

### Contact and credits

- Bugs and ideas: [GitHub issues](https://github.com/jipipayo/RBN-Client-for-android/issues) or rbn-client.rocking950@passinbox.com
- Rewrite of [ReverseBeaconClient](https://github.com/camilstaps/ReverseBeaconClient) by Camil Staps.
- Country file by Jim Reisert, AD1C ([country-files.com](https://www.country-files.com/)).
- GNU GPL v3 license.
 
