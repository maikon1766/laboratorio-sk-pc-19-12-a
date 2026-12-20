# Plano do projeto: laboratorio-sk-pc-19-12-A

_Gerado pelo Mini SK em 20/12/2026, 00:15:42_

## Resumo

- Arquivos: **442** (13.0 MB)
- Tipo: projeto Node com 1 package.json
- Arquivos por tipo: JavaScript 286, HTML 41, PNG 39, Python 17, Markdown 17, JSON 9, CSS 7, SVG 6, Batch 5, Texto 5, Shell 4, ICO 2, ZIP 2, YAML 1, NSH 1
- Dependências diferentes: **5** (3 obrigatórias, 2 só para montar)
- Restos da Replit: **18 arquivo(s)**

## 📦 laboratorio-sk-pc — `package.json`

- Arquivo principal: `electron/main.cjs`

**Comandos (scripts):**

| Comando | O que faz | Executa |
|---|---|---|
| `programa` | — | `electron .` |
| `exe` | — | `electron-builder --win nsis portable --x64 --publish never` |

**Dependências (o app precisa) — 3:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `ws` | ^8.18.0 | Conexão em tempo real (WebSocket) | 🗄 Servidor |
| `msedge-tts` | >=1.3.4 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `pg` | ^8.13.1 | Conexão com Postgres | 🛢 Banco |

**Dependências de montagem (dev) — 2:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `electron` | 33.2.1 | Executável de computador (janela própria) | 💻 EXE |
| `electron-builder` | 25.1.8 | Gera o .exe do Electron | 💻 EXE |

## ⛔ Restos da Replit (tirar ou trocar)

- app/ferramentas/cacabug/ferramentas/analisador-universal.js — 12 menção(ões)
- app/ferramentas/cacabug/ferramentas/catalogador.js — 1 menção(ões)
- app/ferramentas/cacabug/ferramentas/cirurgiao.js — 10 menção(ões)
- app/ferramentas/cacabug/ferramentas/comparador-versoes.js — 1 menção(ões)
- app/ferramentas/cacabug/ferramentas/oficina-v4.js — 1 menção(ões)
- app/ferramentas/cacabug/ferramentas/preparador.js — 8 menção(ões)
- app/ferramentas/cacabug/ferramentas/projeto-lab.js — 4 menção(ões)
- app/ferramentas/cacabug/ferramentas/raiox-pacotes.js — 1 menção(ões)
- app/ferramentas/cacabug/ferramentas/raiox-projetos.js — 15 menção(ões)
- app/ferramentas/cacabug/ferramentas/um-por-um.js — 1 menção(ões)
- app/ferramentas/cacabug/js/60-comparar.js — 3 menção(ões)
- app/ferramentas/cacabug/js/lib/plano-core.js — 2 menção(ões)
- app/ferramentas/comparador.html — 1 menção(ões)
- app/ferramentas/laboratorio-projetos/ferramentas/preparador.html — 8 menção(ões)
- app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html — 4 menção(ões)
- app/ferramentas/laboratorio-projetos/js/95-fatiador.js — 1 menção(ões)
- PLANO.md — 5 menção(ões)
- RECEITA.md — 2 menção(ões)

## Arquivos importantes (10) — mandar estes para a IA

- `.github/workflows/programa-exe.yml`
- `app/ferramentas/cacabug/ferramentas/meu-chat/manifest.json`
- `app/ferramentas/cacabug/manifest.json`
- `app/ferramentas/estudio-historias/manifest.json`
- `app/ferramentas/navegador-sk/manifest.json`
- `app/manifest.json`
- `electron/main.cjs`
- `electron/preload.cjs`
- `manifest.json`
- `package.json`

## Estrutura completa (442 arquivos)

```
├── .github/
│   └── workflows/
│       └── programa-exe.yml
├── .sk/
│   └── hub.json
├── app/
│   ├── ferramentas/
│   │   ├── ai-studio/
│   │   │   ├── icons/
│   │   │   │   ├── icon-192.png
│   │   │   │   └── icon-512.png
│   │   │   ├── js/
│   │   │   │   ├── ais-tudo.js
│   │   │   │   ├── baixar-seguro.js
│   │   │   │   ├── celular-firme.js
│   │   │   │   ├── conversa-celular.js
│   │   │   │   ├── economico.js
│   │   │   │   ├── editor-projeto.js
│   │   │   │   ├── ferramentas-extras.js
│   │   │   │   ├── github-projeto.js
│   │   │   │   ├── juridico-motor.js
│   │   │   │   ├── kits-terminal.js
│   │   │   │   ├── md-vivo.js
│   │   │   │   ├── modo-juridico.js
│   │   │   │   ├── pacotes.js
│   │   │   │   ├── partes-juntar.js
│   │   │   │   ├── pc-acoes.js
│   │   │   │   ├── pc-extras.js
│   │   │   │   ├── ponte-pai.js
│   │   │   │   ├── previa-viva.js
│   │   │   │   ├── receitas-guardar.js
│   │   │   │   ├── receitas-leitor.js
│   │   │   │   ├── receitas-prontas.js
│   │   │   │   ├── receitas.js
│   │   │   │   ├── repo-ais.js
│   │   │   │   ├── rodar-projeto.js
│   │   │   │   ├── saldo-comum.js
│   │   │   │   ├── sk-repo.js
│   │   │   │   ├── tela-compacta.js
│   │   │   │   ├── terminal-chat.js
│   │   │   │   ├── terminal-claro.js
│   │   │   │   ├── voz-ais.js
│   │   │   │   ├── voz-conversa.js
│   │   │   │   └── zip-indice.js
│   │   │   ├── kits/
│   │   │   │   ├── juntar.py
│   │   │   │   ├── organizar.py
│   │   │   │   ├── servir.py
│   │   │   │   ├── verificar.bat
│   │   │   │   ├── verificar.sh
│   │   │   │   └── voz-francisco.py
│   │   │   ├── lib/
│   │   │   │   ├── jszip.min.js
│   │   │   │   └── segredos.js
│   │   │   └── index.html
│   │   ├── cacabug/
│   │   │   ├── css/
│   │   │   │   └── app.css
│   │   │   ├── ferramentas/
│   │   │   │   ├── ai-studio/
│   │   │   │   │   ├── icons/
│   │   │   │   │   │   ├── icon-192.png
│   │   │   │   │   │   └── icon-512.png
│   │   │   │   │   ├── js/
│   │   │   │   │   │   ├── ais-tudo.js
│   │   │   │   │   │   ├── baixar-seguro.js
│   │   │   │   │   │   ├── celular-firme.js
│   │   │   │   │   │   ├── conversa-celular.js
│   │   │   │   │   │   ├── economico.js
│   │   │   │   │   │   ├── editor-projeto.js
│   │   │   │   │   │   ├── ferramentas-extras.js
│   │   │   │   │   │   ├── github-projeto.js
│   │   │   │   │   │   ├── juridico-motor.js
│   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   ├── md-vivo.js
│   │   │   │   │   │   ├── modo-juridico.js
│   │   │   │   │   │   ├── pacotes.js
│   │   │   │   │   │   ├── partes-juntar.js
│   │   │   │   │   │   ├── pc-acoes.js
│   │   │   │   │   │   ├── pc-extras.js
│   │   │   │   │   │   ├── ponte-pai.js
│   │   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   ├── receitas.js
│   │   │   │   │   │   ├── repo-ais.js
│   │   │   │   │   │   ├── rodar-projeto.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   │   ├── tela-compacta.js
│   │   │   │   │   │   ├── terminal-chat.js
│   │   │   │   │   │   ├── terminal-claro.js
│   │   │   │   │   │   ├── voz-ais.js
│   │   │   │   │   │   ├── voz-conversa.js
│   │   │   │   │   │   └── zip-indice.js
│   │   │   │   │   ├── kits/
│   │   │   │   │   │   ├── juntar.py
│   │   │   │   │   │   ├── organizar.py
│   │   │   │   │   │   ├── servir.py
│   │   │   │   │   │   ├── verificar.bat
│   │   │   │   │   │   ├── verificar.sh
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   └── segredos.js
│   │   │   │   │   └── index.html
│   │   │   │   ├── meu-chat/
│   │   │   │   │   ├── css/
│   │   │   │   │   │   └── app.css
│   │   │   │   │   ├── docs/
│   │   │   │   │   │   ├── cacabug.md
│   │   │   │   │   │   ├── laboratorio.md
│   │   │   │   │   │   ├── meuchat.md
│   │   │   │   │   │   ├── minisk.md
│   │   │   │   │   │   └── sk-juridico-html.md
│   │   │   │   │   ├── icons/
│   │   │   │   │   │   ├── icon-192.png
│   │   │   │   │   │   └── icon-512.png
│   │   │   │   │   ├── js/
│   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   │   │   ├── ferramentas-lista.js
│   │   │   │   │   │   │   ├── ferramentas-montadas.js
│   │   │   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   │   │   ├── guia-versoes.js
│   │   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   │   ├── segredos.js
│   │   │   │   │   │   │   └── voz-conversa.js
│   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   ├── 10-banco.js
│   │   │   │   │   │   ├── 11-online.js
│   │   │   │   │   │   ├── 12-nuvem.js
│   │   │   │   │   │   ├── 13-aovivo.js
│   │   │   │   │   │   ├── 14-entrada.js
│   │   │   │   │   │   ├── 16-ver-nuvem.js
│   │   │   │   │   │   ├── 20-provedores.js
│   │   │   │   │   │   ├── 30-memoria.js
│   │   │   │   │   │   ├── 33-contextos.js
│   │   │   │   │   │   ├── 34-guia.js
│   │   │   │   │   │   ├── 35-jeito.js
│   │   │   │   │   │   ├── 36-gasto.js
│   │   │   │   │   │   ├── 37-arquivos.js
│   │   │   │   │   │   ├── 37-limpo.js
│   │   │   │   │   │   ├── 38-codigos.js
│   │   │   │   │   │   ├── 38-voz-conversa.js
│   │   │   │   │   │   ├── 39-qr.js
│   │   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   │   ├── 41-pronto.js
│   │   │   │   │   │   ├── 42-testar.js
│   │   │   │   │   │   ├── 43-links.js
│   │   │   │   │   │   ├── 44-docs.js
│   │   │   │   │   │   ├── 45-mesa.js
│   │   │   │   │   │   ├── 50-internet.js
│   │   │   │   │   │   ├── 60-previa.js
│   │   │   │   │   │   ├── 70-texto.js
│   │   │   │   │   │   ├── 80-chat.js
│   │   │   │   │   │   ├── 85-config.js
│   │   │   │   │   │   ├── 87-cofre.js
│   │   │   │   │   │   ├── 88-repo-terminal.js
│   │   │   │   │   │   ├── 89-kits.js
│   │   │   │   │   │   ├── 90-backup.js
│   │   │   │   │   │   ├── 91-restaurar.js
│   │   │   │   │   │   ├── 95-ponte-lab.js
│   │   │   │   │   │   ├── 99-app.js
│   │   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   │   └── nuvem-embutida.js
│   │   │   │   │   ├── index.html
│   │   │   │   │   ├── LEIA-ME.txt
│   │   │   │   │   ├── manifest.json
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── sw.js
│   │   │   │   │   └── voz-francisco.py
│   │   │   │   ├── analisador-corretor.js
│   │   │   │   ├── analisador-projeto.js
│   │   │   │   ├── analisador-universal.js
│   │   │   │   ├── banco-neon.js
│   │   │   │   ├── caca-sql.js
│   │   │   │   ├── catalogador.js
│   │   │   │   ├── chaves.js
│   │   │   │   ├── cirurgiao-juridico.js
│   │   │   │   ├── cirurgiao.js
│   │   │   │   ├── colecionador-receitas.js
│   │   │   │   ├── comparador-versoes.js
│   │   │   │   ├── corretor-auto.js
│   │   │   │   ├── dependencias.js
│   │   │   │   ├── desembrulhar.js
│   │   │   │   ├── destravar-html.js
│   │   │   │   ├── dissecador.js
│   │   │   │   ├── dividir-juntar.js
│   │   │   │   ├── gerador-eas.js
│   │   │   │   ├── imagem.js
│   │   │   │   ├── juntador-plus.js
│   │   │   │   ├── leitor-backup.js
│   │   │   │   ├── leitor-md.js
│   │   │   │   ├── leitor.js
│   │   │   │   ├── limpa-projeto.js
│   │   │   │   ├── mapa-rotas.js
│   │   │   │   ├── mapeador.js
│   │   │   │   ├── markdown.js
│   │   │   │   ├── monta-projeto.js
│   │   │   │   ├── montar.py
│   │   │   │   ├── oficina-v4.js
│   │   │   │   ├── ordem.txt
│   │   │   │   ├── playground.js
│   │   │   │   ├── preparador.js
│   │   │   │   ├── procurar.js
│   │   │   │   ├── projeto-lab.js
│   │   │   │   ├── pwa.js
│   │   │   │   ├── raio-x-pasta.js
│   │   │   │   ├── raiox-pacotes.js
│   │   │   │   ├── raiox-projetos.js
│   │   │   │   ├── raiox-zip.js
│   │   │   │   ├── raiox.js
│   │   │   │   ├── restaurador.js
│   │   │   │   ├── scanner-pro.js
│   │   │   │   ├── sem-chiclete.js
│   │   │   │   ├── triagem.js
│   │   │   │   ├── tsx-para-html.js
│   │   │   │   └── um-por-um.js
│   │   │   ├── icons/
│   │   │   │   ├── icon-192.png
│   │   │   │   └── icon-512.png
│   │   │   ├── js/
│   │   │   │   ├── lib/
│   │   │   │   │   ├── chat-eco.js
│   │   │   │   │   ├── chat-oficial.js
│   │   │   │   │   ├── expo-core.js
│   │   │   │   │   ├── kits-embutidos.js
│   │   │   │   │   ├── organizar-core.js
│   │   │   │   │   ├── plano-core.js
│   │   │   │   │   └── sk-repo.js
│   │   │   │   ├── 00-core.js
│   │   │   │   ├── 20-zip.js
│   │   │   │   ├── 30-projeto.js
│   │   │   │   ├── 40-ferramentas.js
│   │   │   │   ├── 45-organizar.js
│   │   │   │   ├── 46-limpo.js
│   │   │   │   ├── 47-abrir-github.js
│   │   │   │   ├── 48-repo.js
│   │   │   │   ├── 50-relatorios.js
│   │   │   │   ├── 60-comparar.js
│   │   │   │   ├── 70-ia.js
│   │   │   │   ├── 80-terminal.js
│   │   │   │   ├── 99-app.js
│   │   │   │   ├── janela-pc.js
│   │   │   │   └── tema.js
│   │   │   ├── lib/
│   │   │   │   ├── acorn.min.js
│   │   │   │   ├── diff-LICENSE.txt
│   │   │   │   ├── diff.min.js
│   │   │   │   ├── jszip-LICENSE.md
│   │   │   │   ├── jszip.min.js
│   │   │   │   └── pako.min.js
│   │   │   ├── index.html
│   │   │   ├── LEIA-ME.md
│   │   │   ├── manifest.json
│   │   │   └── README.md
│   │   ├── estudio-historias/
│   │   │   ├── css/
│   │   │   │   └── estilo.css
│   │   │   ├── icones/
│   │   │   │   └── icone.svg
│   │   │   ├── js/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-ia.js
│   │   │   │   ├── 20-caso.js
│   │   │   │   ├── 30-roteiro.js
│   │   │   │   ├── 40-voz.js
│   │   │   │   ├── 42-som.js
│   │   │   │   ├── 44-voz-ia.js
│   │   │   │   ├── 46-musica.js
│   │   │   │   ├── 47-voz-clonada.js
│   │   │   │   ├── 50-imagens.js
│   │   │   │   ├── 52-imagens-ia.js
│   │   │   │   ├── 60-video.js
│   │   │   │   ├── 70-config.js
│   │   │   │   ├── 75-arrumar.js
│   │   │   │   └── 90-inicio.js
│   │   │   ├── kits/
│   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   ├── faxina-pc.bat
│   │   │   │   └── faxina-termux.sh
│   │   │   ├── index.html
│   │   │   ├── instalar-voz-clonada.bat
│   │   │   ├── LEIA-ME.md
│   │   │   ├── manifest.json
│   │   │   ├── sw.js
│   │   │   ├── voz-clonada.py
│   │   │   └── voz-francisco.py
│   │   ├── laboratorio-projetos/
│   │   │   ├── css/
│   │   │   │   ├── antigo.css
│   │   │   │   ├── app.css
│   │   │   │   └── extra.css
│   │   │   ├── ferramentas/
│   │   │   │   ├── laboratorio2/
│   │   │   │   │   ├── js/
│   │   │   │   │   │   ├── 00-casca.js
│   │   │   │   │   │   ├── 02-importar.js
│   │   │   │   │   │   ├── 03-dependencias.js
│   │   │   │   │   │   ├── 04-analisar.js
│   │   │   │   │   │   ├── 05-plano.js
│   │   │   │   │   │   ├── 05a-markdown.js
│   │   │   │   │   │   ├── 06-scripts.js
│   │   │   │   │   │   ├── 06b-scripts-fim.js
│   │   │   │   │   │   ├── 07-terminal.js
│   │   │   │   │   │   ├── 07a-busca-npm.js
│   │   │   │   │   │   ├── 08-exportar.js
│   │   │   │   │   │   ├── 09-integracao.js
│   │   │   │   │   │   ├── 10-celular.js
│   │   │   │   │   │   ├── 11-lab-base.js
│   │   │   │   │   │   ├── 12-lab-mapa.js
│   │   │   │   │   │   ├── 13-lab-previa.js
│   │   │   │   │   │   ├── 14-lab-pesquisa.js
│   │   │   │   │   │   ├── 15-lab-comparar.js
│   │   │   │   │   │   ├── 15a-tar.js
│   │   │   │   │   │   ├── 16-lab-ferramentas.js
│   │   │   │   │   │   ├── 17-lab-termux.js
│   │   │   │   │   │   └── 18-lab-desmontar.js
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   └── pako.min.js
│   │   │   │   │   ├── index.html
│   │   │   │   │   └── LEIA-ME.md
│   │   │   │   ├── arrumador.html
│   │   │   │   ├── colador.html
│   │   │   │   ├── dissecador.html
│   │   │   │   ├── dividir-juntar.html
│   │   │   │   ├── faxina.html
│   │   │   │   ├── iara-suite.html
│   │   │   │   ├── juntador.html
│   │   │   │   ├── mapeador.html
│   │   │   │   ├── meu-projeto.html
│   │   │   │   ├── montador.html
│   │   │   │   ├── numerador.html
│   │   │   │   ├── picotador.html
│   │   │   │   ├── preparador.html
│   │   │   │   ├── projeto-lab.html
│   │   │   │   └── replicador.html
│   │   │   ├── js/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-banco.js
│   │   │   │   ├── 20-importar.js
│   │   │   │   ├── 30-analise.js
│   │   │   │   ├── 40-plano.js
│   │   │   │   ├── 50-comparar.js
│   │   │   │   ├── 60-ferramentas.js
│   │   │   │   ├── 70-ia.js
│   │   │   │   ├── 75-memoria.js
│   │   │   │   ├── 80-terminal.js
│   │   │   │   ├── 90-lab-ponte.js
│   │   │   │   ├── 91-lab-base.js
│   │   │   │   ├── 92-lab-mapa.js
│   │   │   │   ├── 93-lab-previa.js
│   │   │   │   ├── 94-lab-desmontar.js
│   │   │   │   ├── 95-fatiador.js
│   │   │   │   ├── 96-recuperar.js
│   │   │   │   ├── 96e-editar.js
│   │   │   │   ├── 96f-ponte-studio.js
│   │   │   │   ├── 96g-repo.js
│   │   │   │   ├── 97-brincar.js
│   │   │   │   ├── 98-combinar.js
│   │   │   │   ├── 98w-desembrulhar.js
│   │   │   │   ├── 98x-raiox.js
│   │   │   │   ├── 98x2-raiox-mais.js
│   │   │   │   ├── 98y-grupos.js
│   │   │   │   ├── 98z-navegar.js
│   │   │   │   ├── 99-app.js
│   │   │   │   ├── sk-repo.js
│   │   │   │   └── tema.js
│   │   │   ├── kits/
│   │   │   │   ├── receita-montar/
│   │   │   │   │   ├── js/
│   │   │   │   │   │   └── 40-ferramentas.js
│   │   │   │   │   ├── montar.py
│   │   │   │   │   ├── PEDIDO-PARA-A-IA.txt
│   │   │   │   │   ├── RECEITA-MONTAR.md
│   │   │   │   │   └── receita.json
│   │   │   │   ├── faxina-painel.zip
│   │   │   │   ├── faxina-rapida.zip
│   │   │   │   ├── juntar.py
│   │   │   │   ├── kit-replit.cjs
│   │   │   │   ├── organizar.py
│   │   │   │   ├── servir.py
│   │   │   │   └── voz-francisco.py
│   │   │   ├── lib/
│   │   │   │   ├── acorn.min.js
│   │   │   │   └── jszip.min.js
│   │   │   ├── cb1.png
│   │   │   ├── index.html
│   │   │   ├── LEIA-ME.txt
│   │   │   └── README.md
│   │   ├── lib/
│   │   │   └── jszip.min.js
│   │   ├── navegador-sk/
│   │   │   ├── css/
│   │   │   │   └── estilo.css
│   │   │   ├── icones/
│   │   │   │   └── icone.svg
│   │   │   ├── js/
│   │   │   │   ├── 00-base.js
│   │   │   │   ├── 10-busca.js
│   │   │   │   ├── 20-traducao.js
│   │   │   │   ├── 30-leitura.js
│   │   │   │   ├── 40-pagina.js
│   │   │   │   ├── 50-guardar.js
│   │   │   │   └── 90-inicio.js
│   │   │   ├── index.html
│   │   │   ├── LEIA-ME.md
│   │   │   ├── manifest.json
│   │   │   └── sw.js
│   │   ├── backup-pc.html
│   │   ├── banco-neon.html
│   │   ├── colador-links.html
│   │   ├── colecionador.html
│   │   ├── comparador.html
│   │   ├── desmontador-backup.html
│   │   ├── desmontador-codigo.html
│   │   ├── faxina-projetos.html
│   │   ├── laboratorio.html
│   │   ├── meu-caminho.html
│   │   ├── monta-projeto.html
│   │   ├── montador-universal.html
│   │   ├── organizador-codigos.html
│   │   ├── raio-x-zip.html
│   │   └── testar-ia.html
│   ├── icons/
│   │   ├── apple-touch-icon.png
│   │   ├── icon-128.png
│   │   ├── icon-144.png
│   │   ├── icon-152.png
│   │   ├── icon-16.png
│   │   ├── icon-180.png
│   │   ├── icon-192.png
│   │   ├── icon-32.png
│   │   ├── icon-384.png
│   │   ├── icon-48.png
│   │   ├── icon-512.png
│   │   ├── icon-72.png
│   │   ├── icon-96.png
│   │   ├── icon.svg
│   │   ├── maskable-192.png
│   │   ├── maskable-512.png
│   │   └── maskable.svg
│   ├── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   ├── service-worker.js
│   └── sw.js
├── electron/
│   ├── faxina.cjs
│   ├── instalar.nsh
│   ├── main.cjs
│   ├── navegador.html
│   ├── ponte.cjs
│   ├── preload-nav.cjs
│   ├── preload.cjs
│   ├── saude.cjs
│   ├── terminal.cjs
│   └── voz.cjs
├── icons/
│   ├── apple-touch-icon.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-16.png
│   ├── icon-180.png
│   ├── icon-192.png
│   ├── icon-32.png
│   ├── icon-384.png
│   ├── icon-48.png
│   ├── icon-512.png
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon.svg
│   ├── maskable-192.png
│   ├── maskable-512.png
│   └── maskable.svg
├── favicon.ico
├── index.html
├── LEIA-ME.md
├── manifest.json
├── package.json
├── PLANO.md
├── RECEITA.md
└── service-worker.js
```
