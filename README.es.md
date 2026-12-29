# Guía de Aguas e Inundaciones Urbanas · ARA 6064

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6064/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6064/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Aguas e Inundaciones Urbanas logo">

**Guía educativa de prevención de inundaciones urbanas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía educativa de prevención de inundaciones urbanas. La demo es offline y determinística: misma entrada, misma salida, siempre.

- Cubre alcantarillas, canaletas, documentos, medicamentos y rutas seguras tema a tema, en lenguaje sencillo que cualquier vecino siga antes de la temporada de lluvias.
- La prevención es educativa: nunca cruces calles inundadas, aléjate de cables caídos y, en una emergencia, llama a los servicios de emergencia y sigue a la Defensa Civil.
- El progreso es información, no presión: una semana de ciudad más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus vecinos, tu casa o ti se envía a ningún lugar.

![Captura de pantalla](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60640> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinística)

Entradas (ver `exemplo/entrada.json`):

- **Temas de prevención por cubrir en la guía** = `28.0`
- **Temas ya cubiertos** = `10.0`
- **Temas añadidos por semana** = `2.0`
- **Semanas para terminar la guía** = `6.0`

Salidas:

- **Temas que faltan cubrir**: `18.0`
- **Necesario por semana**: `3.0`
- **Proyección de temas cubiertos**: `22.0`
- **Progreso de la guía (%)**: `35.71`

```console
$ ./bin/ara6064 demo
Urban Water & Floods Guide
{"agent": "ara6064", "name": "Urban Water & Floods Guide", "inputs": [28.0, 10.0, 2.0, 6.0], "result": [18.0, 3.0, 22.0, 35.71]}
$ ./bin/ara6064 calculate 28.0 10.0 2.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6064","port":60640}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. No reemplaza a la Defensa Civil ni a los servicios de emergencia: en una inundación, sigue las orientaciones oficiales y nunca cruces calles inundadas. La prevención es educativa: nunca cruces calles inundadas, aléjate de cables caídos y, en una emergencia, llama a los servicios de emergencia y sigue a la Defensa Civil.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinístico), la demo, un diff del gráfico y una compilación limpia.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (60xx · Barrio, Ciudad y Vida Urbana).
