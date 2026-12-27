# Curador de Tragedia Clásica · ARA 4769

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4769/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4769/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Tragedia Clásica logo">

**Curador de tragedia clásica con selección comentada, criterios, rankings personales y recomendaciones locales.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Curador de tragedia clásica con selección comentada, criterios, rankings personales y recomendaciones locales. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Clasifica por el escenario que realmente tienes: elenco a mano, minutos y espacio vencen a cualquier top diez global.
- La tragedia pregunta qué hace una buena persona con una elección imposible: lenguaje claro, coro preciso y silencio merecido.
- El progreso es información, no presión: una semana de ensayo más lenta es un dato para el plan, y el descanso y el calentamiento van antes que la prisa por el estreno.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus producciones o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:47690> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por clasificar (escenas trágicas)** = `56.0`
- **Ya clasificados** = `14.0`
- **Clasificados por semana** = `2.0`
- **Semanas de curaduría** = `9.0`

Salidas:

- **Falta clasificar**: `42.0`
- **Necesario por semana**: `4.67`
- **Proyección de clasificados**: `32.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4769 demo
Classical Tragedy Curator
{"agent": "ara4769", "name": "Classical Tragedy Curator", "inputs": [56.0, 14.0, 2.0, 9.0], "result": [42.0, 4.67, 32.0, 25.0]}
$ ./bin/ara4769 calculate 56.0 14.0 2.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4769","port":47690}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos de escenario nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Las obras y textos protegidos aparecen solo en fragmentos cortos con crédito; verifica los derechos de representación antes de montar cualquier obra que no sea tuya. La tragedia pregunta qué hace una buena persona con una elección imposible: lenguaje claro, coro preciso y silencio merecido.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (47xx · Teatro, Escenario y Performance).
