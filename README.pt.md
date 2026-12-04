# LanguageStudy

[English](README.md) | **Português** | [Deutsch](README.de.md) | [Français](README.fr.md)

Central pessoal de estudo de **Alemão** (Pré-A1 ao C2, incluindo trilha de vocabulário técnico de TI com áudios nativos em HD e exercícios) e **Inglês Britânico** (Pré-A1 ao C2), publicada como site estático.

**Acesse online:** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)

## Prévia

![Hub do LanguageStudy com cartões de Alemão V10 e Inglês Britânico no tema escuro](docs/images/hub-dark.png)
*Hub unificado de idiomas com acesso direto para Alemão (V10) e Inglês Britânico no tema escuro.*

![Guia de Alemão do Pré-A1 ao C2 no layout V10 em três zonas](docs/images/alemao-v10.png)
*Guia de alemão do Pré-A1 ao C2 no layout V10 em três zonas com painel de áudios e exercícios.*

## Por que eu fiz este projeto

Eu precisava de um material próprio, sem distrações, cadastro ou paywall, para estudar alemão do zero ao C2 (incluindo vocabulário técnico de TI) e revisar inglês britânico no mesmo lugar, funcionando bem tanto no celular quanto no computador.

Antes deste repositório, os dois materiais ficavam separados (`GermanyStudy` e `EnglishStudy`). Juntar tudo em um hub único resolveu a troca rápida de idioma, manteve o tema claro/escuro sincronizado e adicionou um atalho para retomar o último idioma acessado.

## Decisões técnicas

- **Site estático sem build:** HTML, CSS e JavaScript puro servidos direto no GitHub Pages com `.nojekyll`, sem bundler nem etapa de compilação.
- **Tipografia pronta para uso offline:** As fontes do guia V10 de alemão ficam embutidas via `@font-face` (`woff2` em base64), permitindo abrir o material sem depender de conexão externa.
- **Caminhos 100% relativos:** Todos os links e arquivos de mídia apontam de forma relativa para `alemao/`, `alemao/audios/`, `alemao/exercicios/` e `ingles/`, mantendo tudo funcionando em subcaminhos do GitHub Pages ou em servidor local.
- **Conteúdo completo preservado:** Mantém os 78 áudios MP3 em HD (`manifesto.json`), 470 clipes de pronúncia (`palavras-hd.json`) e 20 páginas de exercícios e gabaritos comentados (10 listas + 10 gabaritos) do modelo V10 em 3 Zonas (Entenda, Visualize e Teste), além do manual completo de inglês britânico.
- **Estado sincronizado via `localStorage`:** O tema claro/escuro é salvo nas chaves `tema-v10` e `tema` para ficar consistente entre o hub e os cursos, e o último idioma aberto (`ultimo-idioma-estudo`) alimenta a barra de retomada na página inicial.

## Estrutura do projeto

```text
LanguageStudy/
├── index.html                  # Hub inicial com seleção de idioma, tema e retomada
├── .nojekyll                   # Desativa o Jekyll no GitHub Pages
├── alemao/
│   ├── index.html              # Guia completo de alemão (Pré-A1 ao C2 + TI, modelo V10)
│   ├── audios/
│   │   ├── manifesto.json      # Índice dos 78 áudios MP3 HD
│   │   ├── palavras-hd.json    # 470 clipes de pronúncia
│   │   └── *.mp3               # 78 arquivos MP3
│   └── exercicios/
│       ├── index.html          # Central de exercícios
│       ├── lista-parte*.html   # 10 listas de exercícios
│       └── gabarito-parte*.html# 10 gabaritos comentados
└── ingles/
    └── index.html              # Manual completo de inglês britânico (Pré-A1 ao C2)
```

## Acessar online e rodar localmente

- **Online:** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)
- **Localmente:** Clone o repositório e suba um servidor HTTP local para que o navegador carregue os manifestos JSON de áudio sem bloqueio:

```bash
git clone https://github.com/briito-yuri/LanguageStudy.git
cd LanguageStudy
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.
