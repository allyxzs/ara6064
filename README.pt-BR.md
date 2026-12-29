# Guia de Águas e Enchentes Urbanas · ARA 6064

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6064/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6064/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Águas e Enchentes Urbanas logo">

**Guia educativo de prevenção em enchente urbana.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia educativo de prevenção em enchente urbana. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Cubra bueiros, calhas, documentos, remédios e rotas seguras tema a tema, em linguagem simples que qualquer vizinho siga antes da estação chuvosa.
- Prevenção é educativa: nunca atravesse ruas alagadas, afaste-se de fios caídos e, em emergência, ligue para os serviços de emergência e siga a Defesa Civil.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Print da tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60640> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas de prevenção a cobrir no guia** = `28.0`
- **Temas já cobertos** = `10.0`
- **Temas adicionados por semana** = `2.0`
- **Semanas para concluir o guia** = `6.0`

Saídas:

- **Temas que faltam cobrir**: `18.0`
- **Necessário por semana**: `3.0`
- **Projeção de temas cobertos**: `22.0`
- **Progresso do guia (%)**: `35.71`

```console
$ ./bin/ara6064 demo
Urban Water & Floods Guide
{"agent": "ara6064", "name": "Urban Water & Floods Guide", "inputs": [28.0, 10.0, 2.0, 6.0], "result": [18.0, 3.0, 22.0, 35.71]}
$ ./bin/ara6064 calculate 28.0 10.0 2.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6064","port":60640}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Não substitui a Defesa Civil nem os serviços de emergência: em enchente, siga as orientações oficiais e nunca atravesse ruas alagadas. Prevenção é educativa: nunca atravesse ruas alagadas, afaste-se de fios caídos e, em emergência, ligue para os serviços de emergência e siga a Defesa Civil.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
