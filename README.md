# osu! metronome for tosu

A browser-based metronome for osu! (stable and lazer) that reads the song clock from [tosu](https://github.com/tosuapp/tosu) and plays a click on every beat of the map you are playing. One HTML file, no build step, no dependencies.

## Features

- Beat grid from the map's own timing points (BPM changes, time signature), with a fallback to the first object plus a manual offset.
- Follows DT/HT and pauses when the song is paused.
- Silent before the first and after the last object, and during breaks, with fade in and out.
- Separate sounds for beats and accents (click, wood, hi-hat, or your own file), volume, and subdivision into halves, triplets or four clicks per beat for streams.
- Per-map offset saved in the browser, tap-to-sync and arrow-key nudging.
- Low latency scheduling on the Web Audio clock, runs in a background tab.
- English and Russian interface.

## Install

1. Install and run [tosu](https://github.com/tosuapp/tosu).
2. Copy this folder into tosu's `static` folder, so the file ends up at `static/osu-tosu-metronome/index.html`.
3. Open `http://127.0.0.1:24050/osu-tosu-metronome/` in a browser. Use `127.0.0.1`, not `localhost`.
4. Click **Enable audio**, then start a map.

Opening `index.html` straight from disk does not work: tosu rejects WebSocket connections whose origin is `null`.

## Using it

- **Tap the beat** (or press Space) while a map or its preview plays in the menu. Turn on *Play in menu too* first. The map offset is averaged over your last taps and saved for that map.
- **Map offset** can also be nudged with the arrow keys (Shift for steps of 5 ms).
- **Audio latency** makes clicks play earlier. Raise it if clicks feel late against the game audio.
- If the map file is not found, drag the `.osu` onto the page.

## Keeping latency low

- The page asks the browser for the lowest audio latency and schedules clicks against the audio output timestamp.
- It also connects to tosu's `/websocket/v2/precise` stream for a faster song clock and falls back to the normal stream if that is unavailable.
- Use a wired headset or a low-latency audio driver (WASAPI exclusive or ASIO in the game, a wired output in the browser). Bluetooth adds a delay that no page can remove, only compensate for.
- Lowering tosu's poll rates in its settings gives a more accurate clock.

## Limits

- Needs a tosu version that exposes `/websocket/v2`. The map file is read from `/files/beatmap/`, which may not be available for every client version. Without it the grid starts at the first object.
- Fullscreen games hide the browser window, but the sound still plays.

## Русский

Метроном для osu! (stable и lazer), который берёт время песни из tosu и играет клик на каждую долю карты. Установка: положите папку в `static` внутри tosu и откройте `http://127.0.0.1:24050/osu-tosu-metronome/`. Язык переключается кнопками EN/RU в правом верхнем углу. Файл нельзя открывать двойным кликом с диска: tosu блокирует такие подключения.

## License

MIT
