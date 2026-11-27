# Trilha da Revisão Sistemática

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-informational)

**Ferramenta web gratuita que conduz uma revisão sistemática da literatura (RSL), etapa por etapa, da pergunta de pesquisa à agenda de pesquisa, com registro estruturado de cada uso de inteligência artificial para a declaração final.**

Acesse a versão publicada: <https://garagemdeinovacao.com.br/ferramentas/rsl/>

A Trilha é a ferramenta do curso *Uso de IA em revisões sistemáticas da literatura: aplicações, limites e boas práticas na pesquisa científica*, da Prof.ª Larissa Raposo. Em cada etapa, ela explica o que fazer, mostra como a IA pode ajudar de forma ética (com prompts prontos e links para as ferramentas), indica o que não deve ser delegado à IA e registra cada uso. No fim, gera o relatório, o rascunho da seção de metodologia, a declaração de uso de IA e as referências.

> **Privacidade.** A ferramenta roda inteiramente no navegador. Nenhum dado é enviado a servidores: o progresso fica salvo no `localStorage` do próprio navegador e pode ser exportado como backup `.json`.

---

## Sumário

- [Funcionalidades](#funcionalidades)
- [As dez etapas](#as-dez-etapas)
- [Registro e semáforo de usos de IA](#registro-e-semáforo-de-usos-de-ia)
- [Arquivos gerados](#arquivos-gerados)
- [Arquitetura](#arquitetura)
- [Como executar](#como-executar)
- [Como implantar](#como-implantar)
- [Como usar](#como-usar)
- [Formato dos dados](#formato-dos-dados)
- [Fundamentação metodológica](#fundamentação-metodológica)
- [Limitações](#limitações)
- [Como citar](#como-citar)
- [Licença](#licença)
- [Autoria e contato](#autoria-e-contato)

---

## Funcionalidades

- **Percurso guiado em dez etapas**, com navegação lateral e possibilidade de voltar a qualquer etapa.
- **Frameworks para a pergunta de pesquisa:** CIMO (Denyer, Tranfield & van Aken, 2008) e SPICE (Booth, 2006), com dicas e exemplos por campo.
- **Escolha de protocolo:** SPAR-4-SLR (Paul et al., 2021) ou PRISMA 2020 (Page et al., 2021), com quadro-resumo e fluxograma da seleção nos rótulos do protocolo escolhido.
- **Registro da busca** por base (Scopus, Web of Science e outras), com string, campos, data e número de registros, além de período, idiomas, tipos de documento e busca complementar.
- **Seleção com fluxograma automático** (duplicados, exclusões automáticas, triagem, não recuperados, motivos de exclusão) e **cálculo do kappa de Cohen** a partir da tabela 2×2 de concordância entre revisores, com interpretação segundo Landis & Koch (1977).
- **Análises bibliométrica e lexicométrica** opcionais (com justificativa quando não realizadas), com registro de software, técnicas, parâmetros, clusters/classes e interpretação.
- **Matriz de codificação** baseada em frameworks teóricos (IMO, ADO, TCCM), com colunas livres, livro de códigos, importação de planilhas `.xlsx` ou `.csv` e exportação nos mesmos formatos.
- **Agenda de pesquisa** organizada pelo TCCM (Teoria, Contexto, Características, Metodologia), contrastando o estado atual e as direções futuras.
- **Registro de uso de IA** ao fim de cada etapa, com classificação por cor (semáforo) sugerida pela finalidade.
- **Geração automática de textos**: relatório completo, rascunho da metodologia e declaração de uso de IA, em português ou inglês.
- **Referências** em APA 7 e ABNT NBR 6023:2018, montadas a partir dos métodos e ferramentas efetivamente usados.
- **Projeto de exemplo** com dados fictícios, para ver uma revisão preenchida.
- **Backup e restauração** em `.json`, para trocar de computador ou guardar cópias.
- **Sem dependências externas de JavaScript**: leitura e escrita de `.xlsx` (ZIP/XML, CRC-32) implementadas no próprio código.

## As dez etapas

| # | Etapa | O que se registra | Correspondência (SPAR-4-SLR · PRISMA 2020) |
|---|---|---|---|
| 01 | Projeto | Título, autoria, área, data de início, objetivo, responsável pelo uso de IA | Antes do protocolo · Planejamento |
| 02 | Pergunta de pesquisa | Framework (CIMO/SPICE), pergunta, objetivos, conceitos | Assembling · Identificação · Introdução, itens 3–4 |
| 03 | Protocolo | SPAR-4-SLR ou PRISMA 2020, registro (ex.: OSF), domínio, tipo e qualidade das fontes, equipe | Os 3 estágios e 6 subestágios · Item 24 |
| 04 | Busca | Bases, strings, campos, datas, números, filtros, busca complementar | Assembling · Aquisição · Métodos, itens 6–7 |
| 05 | Seleção | Critérios de inclusão/exclusão, números do fluxo, motivos, revisores, kappa | Arranging · Purificação · Itens 5, 8 e 16 |
| 06 | Análise bibliométrica | Fonte, software, análises de desempenho e mapeamento, parâmetros, clusters, achados | Assessing · Avaliação · Item 13 |
| 07 | Análise lexicométrica | Corpus, pré-processamento, software, técnicas, classes, interpretação | Assessing · Avaliação · Item 13 |
| 08 | Codificação e síntese | Frameworks, colunas, livro de códigos, matriz de estudos, síntese | Assessing · Avaliação |
| 09 | Agenda de pesquisa | Lacunas e direções futuras por TCCM | Reporting |
| 10 | Relatório e declaração | Pendências, limitações, apoio, declaração de IA, metodologia, downloads | Reporting |

## Registro e semáforo de usos de IA

Para cada uso de IA, a Trilha pede: **tipo de IA** (generativa ou preditiva), **ferramenta**, **versão/modelo e plano** (gratuito, pago, institucional ou local), **data**, **finalidade**, **prompt**, **dados inseridos**, **destino da saída** (descartada, incorporada em parte ou incorporada após revisão) e **verificação** realizada. Os campos seguem a Portaria CNPq nº 3.004/2026 e as orientações da Springer Nature.

Cada uso recebe uma cor, sugerida pela finalidade e ajustável pela pessoa pesquisadora:

| Cor | Significado | Exemplos |
|---|---|---|
| 🟢 Verde | Apoio de baixo risco. Ainda assim deve ser declarado. | Revisão de linguagem; tradução; sinônimos para a busca; ajuda com código. |
| 🟠 Âmbar | Uso substantivo. Exige verificação humana documentada e declaração detalhada. A verificação não pode ser delegada a outra IA. | Construção da string de busca; busca em ferramentas com IA (Elicit, Consensus, Scite); triagem assistida. |
| 🔴 Vermelho | Uso vedado pela Portaria CNPq ou não aceito pela maioria das políticas editoriais e de fomento. | Gerar referências sem conferência na fonte; produzir dados ou resultados sem base nos estudos. |

## Arquivos gerados

Todos os nomes usam um *slug* do título do projeto.

| Arquivo | Conteúdo |
|---|---|
| `relatorio-<projeto>.md` / `.txt` | Relatório completo da revisão |
| `metodologia-<projeto>.md` / `.txt` | Rascunho editável da seção de metodologia (PT ou EN) |
| `declaracao-ia-<projeto>.txt` | Declaração de uso de IA (PT ou EN) |
| `registro-ia-<projeto>.csv` | Registro de todos os usos de IA |
| `referencias-apa-<projeto>.txt` | Referências em APA 7 |
| `referencias-abnt-<projeto>.txt` | Referências em ABNT NBR 6023:2018 |
| `matriz-<projeto>.csv` / `.xlsx` | Matriz de codificação preenchida |
| `modelo-matriz-<projeto>.csv` / `.xlsx` | Modelo vazio da matriz, para preencher fora da ferramenta e importar |
| `trilha-<projeto>-<data>.json` | Backup completo do projeto |

Os arquivos `.csv` são gravados em UTF-8 com BOM e separador `;`, para abrir corretamente no Excel em português.

## Arquitetura

A Trilha é um **aplicativo de página única (SPA) em um só arquivo HTML**, sem etapa de build, sem framework e sem servidor de aplicação.

```
.
├── index.html        # aplicação completa: HTML, CSS e JavaScript inline
├── README.md
├── CHANGELOG.md
├── CITATION.cff      # metadados de citação (GitHub e Zenodo)
├── .zenodo.json      # metadados do depósito no Zenodo
└── LICENSE
```

Organização interna do JavaScript (IIFE em modo estrito):

| Bloco | Conteúdo |
|---|---|
| Conteúdo de referência | `STEPS` (etapas e correspondência SPAR/PRISMA), `QFW` (frameworks da pergunta), `CFW` (frameworks de codificação), `FINS` (finalidades de IA e cor sugerida), `SEM` (semáforo), `TIPOIA`, `PLANO`, `SAIDA`, `GUIA` (guias de IA e prompts por etapa), `REFS` (referências APA/ABNT) |
| Estado | `blank()`, `merge()`, `setP()`, `touch()`; persistência em `localStorage` na chave `trilha-revisao:v1` |
| Formulários | `fText`, `fSelect`, `fChecks`, `fRadio`, `aiBlock` (registro de IA ao fim da etapa) |
| Cálculos | `kappa()` (kappa de Cohen), `flow()` (números do fluxograma), `progress()` |
| Geração de textos | `metodologia()`, `declaracao()`, `buildMD()`, `buildRefs()`, `mdToTxt()` |
| Planilhas | `buildCSV()`, `buildMatrixCSV()`, `parseCSV()`, `buildXlsx()`, `readXlsx()`, `zipStore()`, `unzipEntries()`, `crc32()`, `importMatrix()` |
| Interface | `render()`, `renderNav()`, `homeHTML()`, `modal()`, `toast()`, `confirmBox()`; roteamento por `location.hash` (`#inicio`, `#pergunta`, …, `#relatorio`) |
| Arquivos | `offerFile()` (download via `Blob`), `importFile()` (restauração de backup) |

Dependências externas: apenas as fontes League Spartan, Didact Gothic e IBM Plex Mono, carregadas do Google Fonts. Sem elas, o navegador usa fontes do sistema e a ferramenta funciona normalmente.

## Como executar

Não há instalação. Escolha uma das opções:

1. **Direto no navegador:** baixe o repositório e abra `index.html` em um navegador atual (Chrome, Edge, Firefox ou Safari).
2. **Servidor local** (recomendado para testar downloads e importações):
   ```bash
   # Python 3
   python3 -m http.server 8000
   # ou Node.js
   npx serve .
   ```
   Depois acesse `http://localhost:8000`.

## Como implantar

Por ser um arquivo estático, basta publicá-lo em qualquer hospedagem de páginas estáticas:

- **GitHub Pages:** em *Settings → Pages*, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`. A ferramenta ficará em `https://<usuario>.github.io/<repositorio>/`.
- **Servidor próprio** (Apache, Nginx, hospedagem compartilhada): copie `index.html` para a pasta desejada, por exemplo `/ferramentas/rsl/`.
- Netlify, Vercel ou Cloudflare Pages também funcionam sem configuração.

## Como usar

1. Na página inicial, clique em **Começar meu projeto** (ou em **Ver um projeto de exemplo** para explorar uma revisão fictícia preenchida).
2. Preencha as etapas na ordem, da pergunta ao relatório. Cada etapa traz um guia com o que a IA pode fazer, prompts prontos para copiar, links para ferramentas e o que deve continuar com você.
3. Ao fim de cada etapa, responda se usou IA. Se usou, registre o uso; se não usou, marque **Não** e siga.
4. Na etapa de codificação, preencha a matriz na própria ferramenta ou baixe o modelo `.xlsx`/`.csv`, preencha no Excel e importe de volta.
5. Na etapa 10, confira as pendências, revise a declaração de uso de IA e o rascunho da metodologia, escolha o idioma e baixe os arquivos.
6. Use **Backup (.json)** no topo da página para guardar uma cópia ou continuar em outro computador. **Abrir backup** restaura o projeto (e substitui o que está salvo naquele navegador).

> Limpar os dados do navegador apaga o projeto salvo. Faça backups regulares.

## Formato dos dados

O estado do projeto é um objeto JSON com `version: 1` e as seções `meta`, `pergunta`, `protocolo`, `busca`, `selecao`, `bibliometria`, `lexicometria`, `codificacao`, `agenda`, `relatorio` e `ia` (registro de usos por etapa). O backup exportado tem exatamente esse formato; a importação só aceita arquivos com `version: 1` e o bloco `meta`.

## Fundamentação metodológica

- Denyer, D., Tranfield, D., & van Aken, J. E. (2008). Developing design propositions through research synthesis. *Organization Studies, 29*(3), 393–413. https://doi.org/10.1177/0170840607088020 (CIMO)
- Booth, A. (2006). Clear and present questions. *Library Hi Tech, 24*(3), 355–368. https://doi.org/10.1108/07378830610692127 (SPICE)
- Paul, J., Lim, W. M., O'Cass, A., Hao, A. W., & Bresciani, S. (2021). Scientific procedures and rationales for systematic literature reviews (SPAR-4-SLR). *International Journal of Consumer Studies, 45*(4), O1–O16. https://doi.org/10.1111/ijcs.12695
- Page, M. J. et al. (2021). The PRISMA 2020 statement. *BMJ, 372*, n71. https://doi.org/10.1136/bmj.n71
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement, 20*(1), 37–46. https://doi.org/10.1177/001316446002000104
- Landis, J. R., & Koch, G. G. (1977). The measurement of observer agreement for categorical data. *Biometrics, 33*(1), 159–174. https://doi.org/10.2307/2529310
- Donthu, N. et al. (2021). How to conduct a bibliometric analysis. *Journal of Business Research, 133*, 285–296. https://doi.org/10.1016/j.jbusres.2021.04.070
- Aria, M., & Cuccurullo, C. (2017). bibliometrix: An R-tool for comprehensive science mapping analysis. *Journal of Informetrics, 11*(4), 959–975. https://doi.org/10.1016/j.joi.2017.08.007
- Ilgen, D. R. et al. (2005). Teams in organizations. *Annual Review of Psychology, 56*, 517–543. https://doi.org/10.1146/annurev.psych.56.091103.070250 (IMO)
- Paul, J., & Benito, G. R. G. (2018). A review of research on outward foreign direct investment from emerging countries. *Asia Pacific Business Review, 24*(1), 90–115. https://doi.org/10.1080/13602381.2017.1357316 (ADO)
- Paul, J., & Rosado-Serrano, A. (2019). Gradual internationalization vs born-global/international new venture models. *International Marketing Review, 36*(6), 830–858. https://doi.org/10.1108/IMR-10-2018-0280 (TCCM)
- Brasil. CNPq. Portaria nº 3.004, de 16 de novembro de 2026. *Diário Oficial da União*, 18 nov. 2026, Ed. 217-A, Seção 1 – Extra A, p. 1.
- Springer Nature. AI guidance for researchers, editors and reviewers. https://group.springernature.com/gp/group/ai/ai-guidance-for-researchers-editors-reviewers

Ferramenta complementar: Raposo, L. (2026). *Script completo para análise bibliométrica no R com Bibliometrix* [Software]. Zenodo. https://doi.org/10.5281/zenodo.23069611 — repositório: https://github.com/lararaposo/bibliometria_compilacao-e-exportacao

## Limitações

- Os dados ficam em um único navegador e computador. Não há sincronização nem trabalho colaborativo simultâneo; use o backup `.json` para compartilhar.
- A ferramenta **não** executa buscas, triagem nem análises: ela orienta, registra e documenta. As análises bibliométricas e lexicométricas são feitas em softwares externos (Bibliometrix, VOSviewer, IRaMuTeQ etc.).
- Os textos gerados (metodologia, declaração, relatório) são **rascunhos** e devem ser revisados pelas pessoas autoras.
- A cor do semáforo é uma sugestão e não substitui a leitura das políticas da revista, da agência de fomento e da instituição.

## Como citar

Se usar a Trilha em pesquisa, ensino ou publicação, cite:

**APA 7**

> Raposo, L. (2026). *Trilha da Revisão Sistemática: ferramenta web para revisão sistemática da literatura com registro do uso de IA* (Versão 1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

**ABNT NBR 6023:2018**

> RAPOSO, L. **Trilha da Revisão Sistemática**: ferramenta web para revisão sistemática da literatura com registro do uso de IA. Versão 1.0.0. [S. l.]: Zenodo, 2026. Software. DOI: 10.5281/zenodo.XXXXXXX.

O arquivo [`CITATION.cff`](CITATION.cff) permite usar o botão **Cite this repository** do GitHub, que gera APA e BibTeX.

## Licença

Código distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).

## Autoria e contato

**Larissa Raposo** — Doutora em Administração (PPGA ESPM).
ORCID: [0000-0001-8405-1224](https://orcid.org/0000-0001-8405-1224)
Contato: [LinkedIn](https://www.linkedin.com/in/lararaposo/)

Sugestões e problemas: abra uma [issue](../../issues).
