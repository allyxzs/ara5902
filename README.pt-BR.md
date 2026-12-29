# Cronista de Solo e Terra · ARA 5902

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5902/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5902/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Solo e Terra logo">

**Diário de preparo da terra por safra.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Diário de preparo da terra por safra. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva o diário do campo enquanto está quente: chuva, germinação, colheita e o conserto que você agradecerá na próxima estação.
- Solo saudável se constrói em camadas: cubra a terra, alimente com matéria orgânica, rotacione o que cresce ali e deixe a análise de solo — não o palpite — guiar qualquer correção.
- Progresso é informação, não pressão: uma semana de campo mais lenta é dado para o plano, e a estação dita o ritmo antes de qualquer prazo. Para decisões de animais, pragas, saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua propriedade, animais, clientes ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:59020> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Eventos do campo a registrar (tarefas de solo e terra)** = `24.0`
- **Já registradas** = `6.0`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `6.0`

Saídas:

- **Falta registrar**: `18.0`
- **Necessário por semana**: `3.0`
- **Projeção de registradas**: `24.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5902 demo
Soil & Land Chronicler
{"agent": "ara5902", "name": "Soil & Land Chronicler", "inputs": [24.0, 6.0, 3.0, 6.0], "result": [18.0, 3.0, 24.0, 25.0]}
$ ./bin/ara5902 calculate 24.0 6.0 3.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5902","port":59020}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua propriedade, culturas, animais e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e não substitui agrônomo, veterinário ou serviços de emergência, não dá recomendação agronômica ou veterinária personalizada e não promete produtividade nem preço. Manejo animal, pragas, saúde e emergência são só educativos. Solo saudável se constrói em camadas: cubra a terra, alimente com matéria orgânica, rotacione o que cresce ali e deixe a análise de solo — não o palpite — guiar qualquer correção.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (59xx · Campo, Agricultura & Vida Rural).
