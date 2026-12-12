# Spec: Projeto Executivo de Marcenaria — Suíte Casal

**Branch:** `feat/projeto-marcenaria-suite`  
**Status:** Dados extraídos do Mooble — Projeto executivo de marcenaria consolidado  
**Última atualização:** 2026-12-12

---

## 1. Padrão de Trabalho e Continuidade

- **Uma branch por entrega:** Toda evolução ou entrega deste projeto é feita em uma branch dedicada a partir de `main`.
- **Documentação viva:** Esta spec registra as medidas reais extraídas do Mooble, a reconciliação com a planta manuscrita, as decisões construtivas de marcenaria e os próximos passos.
- **Documento complementar para o marceneiro:** [`plano-de-corte-e-materiais.md`](./plano-de-corte-e-materiais.md)
- **Visualizador interativo (HTML clicável + PDF):** [`projeto-marcenaria-suite.html`](../projeto-marcenaria-suite.html)
- **Planilha exportável (Excel / Cortecloud):** [`plano-de-corte-marceneiro.csv`](../plano-de-corte-marceneiro.csv)

---

## 2. Fontes de Dados do Projeto

1. **Projeto Mooble:** `https://planner.mooble.com/br/projeto/suite-casal_frZ5LftF/editar/cozinha/cozinhas-moduladas` (`Suite Casal de Walter`)
   - **Status:** Extração concluída (geometria 2D/3D, aberturas, módulos, acabamentos, referências e cotas em milímetros).
   - *Nota:* O botão **Orçamento** do Mooble exige login (`mooble.com/br/Login`), portanto toda a lista de itens e medidas foi extraída diretamente da cena 2D/3D via painéis de *Info / Detalhes / Posição*.
2. **Planta manuscrita de referência:** [`planta-quarto-closet.jpeg`](../planta-quarto-closet.jpeg)

---

## 3. Geometria do Ambiente e Reconciliação de Medidas

### 3.1. Dimensões Gerais e Aberturas (Dados do Mooble)

- **Pé-direito:** `2810 mm` (`281,0 cm`) | Rodaforro: Desligado | Rodapé: Desligado
- **Formato do ambiente:** Retângulo ortogonal em L (ângulos de 90°) com corredor de entrada no canto inferior esquerdo (Sudoeste).
- **Paredes (espessura modelada: `150 mm`):**
  - **Parede Norte (fundo do closet):** `3635 mm`
  - **Parede Leste (parede da janela):** `4986 mm`
  - **Parede Sul (parede da TV / pé da cama):** `2710 mm`
  - **Parede do degrau do corredor (N–S):** `920 mm`
  - **Parede Sudoeste (porta de entrada):** `920 mm`
  - **Parede Oeste (corredor esquerdo):** `5960 mm` (externa)
- **Aberturas:**
  1. **Porta Noroeste (parede Norte, extremo esquerdo):** `847 × 2100 × 180 mm` (`Porta de Giro 50`).
  2. **Porta Sudoeste (corredor de entrada):** `920 × 2100 × 190 mm` (`Porta de Giro 50`).
  3. **Janela Leste (deslizante):** `2070 × 1680 × 100 mm` (`Janela Deslizante 13`), peitoril a `461 mm` do piso, verga a `669 mm` do teto (`461 + 1680 + 669 = 2810 mm`), afastada `220 mm` do canto da parede Sul (TV).

### 3.2. Reconciliação Mooble × Planta Manuscrita

| Item | Mooble | Planta Manuscrita | Ação para Obra / Marceneiro |
| :--- | :---: | :---: | :--- |
| Pé-direito | `2810 mm` | `2800 mm` | Projetar altura útil em `2800 mm` com régua/fechamento de teto de `20–30 mm` para ajuste em obra. |
| Parede Norte | `3635 mm` | `3635 mm` | Coincidem exatamente (`847 mm` porta + `2788 mm` armário). |
| Parede Leste | `4986 mm` | `4920 mm` | Diferença de `66 mm`: conferir trena/laser no trecho entre janela e closet antes do corte final. |
| Parede Sul (TV) | `2710 mm` | `2710 mm` | Coincidem exatamente (`3` painéis de ~`900 mm`). |
| Janela Leste | `2070 mm` | `2070 mm` | Coincidem exatamente; afastamento de `220 mm` da parede Sul também coincide. |
| Passagem Oeste (cabeceira) | `855 mm` | `~900 mm` | Manter corredor livre mínimo de `850–900 mm`. |
| Circulação pé da cama | `634 mm` (colcha `2200`) | `900 mm` (cama `2108`) | Como não há rack no chão, circulação real fica entre `650–850 mm` conforme modelo da cama. |

---

## 4. Projeto Executivo de Marcenaria por Zona

> **Diretriz construtiva principal:** No Mooble o projeto foi montado com painéis soltos `MDP BP 15mm` (`Luciane ACE 730` nas cores `Nodo` e `Branco Mat`). Para execução real em marcenaria, **os painéis viram caixaria estrutural em MDF** com bases recuadas/niveladores (`60 mm`), fundos estruturais (`18 mm`), fita de borda em todas as faces aparentes e **emenda planejada a `2265 mm` de altura** (pois a chapa padrão de MDF mede `2750 × 1840 mm` e o pé-direito é `2800–2810 mm`).

### 4.1. Auditoria Milimétrica Sem Sobreposições (Eixos X, Y, Z)

- **Eixo X (Armário Norte, espelho da Divisória):** `855 mm` (passagem/porta NW) + `15 mm` (topo `Nodo`) + `905 + 15 + 535 + 15 + 1265 + 15 + 15 mm` (vãos e divisórias) = **`3635 mm` exatos**, indo até a parede Leste.
- **Eixo X (Divisória Cabeceira `3635 mm`):** `855 mm` (Passagem livre alinhada à porta NW) + `15 mm` (Topo `Nodo` Oeste) + `920 + 925 + 920 mm` (`2765 mm` painéis `Nodo`) = **`3635 mm` exatos**.
- **Eixo Z (Closet `1485 mm` — Norte → Divisória):** `560 mm` (Prof. Armário Norte = `27` folga + `6` fundo + `527` interior) + `925 mm` (Corredor livre do closet / Largura da Sapateira Leste entre Armário Norte e Divisória) = **`1485 mm` exatos**.
- **Eixo Z (Profundidade da Divisória `560 mm`):** `527 mm` (Caixaria Closet Face Norte) + `18 mm` (Fundo Estrutural Central) + `15 mm` (Painel Cabeceira `Nodo`) = **`560 mm` exatos**.
- **Eixo Z (Quarto até Parede TV `4986 mm`):** `1485 + 560` (Divisória até `2045 mm`) + `2108 mm` (Cama Queen até `4153 mm`) + `800 mm` (Circulação livre aos pés da cama) + `33 mm` (`18 mm` sarrafo + `15 mm` painel TV) = **`4986 mm` exatos**.
- **Eixo X (Parede Sul TV `2710 mm`):** `900 + 910 + 900 mm` = **`2710 mm` exatos**. Prateleiras curtas (`600 mm`) afastadas `120 mm` da parede Leste (folga livre para cortina/persiana).

### Zona 1 — Divisória Cabeceira × Closet (Móvel Autoportante Piso–Teto)

- **Dimensões totais:** `~2760–2780 mm` (L) × `~555–565 mm` (P) × `2800 mm` (A).
- **Posição:** Encostada na parede Leste, afastada `1485 mm` da parede Norte e `2954 mm` da parede Sul; deixa passagem livre de `~855 mm` no corredor Oeste.
- **Estruturação real (Marcenaria):**
  - **Base/Rodapé:** `50 mm` de altura em MDF `18 mm` (ou pés niveladores ocultos com rodapé frontal removível) para nivelamento no piso e proteção contra umidade.
  - **Fundo estrutural central:** MDF `15 mm` ou `18 mm` (não usar `6 mm` solto, pois a peça é autoportante e recebe parafusos da cabeceira, TV/arandelas e cargas dos cabideiros). Prever **câmara técnica de `20–25 mm`** ou eletrodutos embutidos entre o fundo do closet e o painel da cabeceira para fiação das **2 arandelas** e **tomada/interruptores**.
  - **Fixação:** Ancorada na parede Leste (cantoneiras/buchas) e no teto (régua de fechamento superior fixada na laje/forro estrutural).
- **Face Sul (voltada para a Cama — acabamento `Nodo`):**
  - Painéis inferiores (`0` a `2265 mm`): modulação em `3` panos verticais (`~920 + 900 + 940 mm` × `2265 mm` × `15/18 mm`).
  - Painéis superiores / maleiro aparente (`2265` a `2800 mm`): `3` panos (`~920 + 900 + 940 mm` × `535 mm`).
  - Fechamento lateral Oeste (topo voltado ao corredor): `556 × 2265 mm` (inferior) + `544 × 535 mm` (superior) em `Nodo`.
  - **Mobiliário solto associado:** Cabeceira estofada Queen (`1600 × 1250 × 120 mm`), cama Queen (`1680 × 2108 mm` / colcha `1900 × 2200 mm`), 2× criados-mudos (`450 × 620 × 400 mm`), 2× quadros (`605 × 600 mm`) e 2× arandelas.
- **Face Norte (voltada para o Closet — acabamento `Branco Tx/Mat`):**
  - Profundidade útil interna do nicho: `~520 mm` (descontando painel `Nodo` + fundo estrutural).
  - Dividida em **3 vãos** com divisórias verticais de `15/18 mm` (`2150 mm` até base do maleiro) + maleiro superior contíguo (`~535 mm` altura):
    1. **Vão Leste:** Cabideiro duplo (superior + inferior) + prateleira de base (`~770–900 mm` largura).
    2. **Vão Central:** Colmeia/torre com **5 prateleiras** internas + base (`~520–550 mm` largura).
    3. **Vão Oeste (junto ao corredor):** Cabideiro + prateleira de base.

### Zona 2 — Armário Parede Norte (ESPELHO da face do closet da Divisória)

- **Decisão (2026-12-12):** O armário Norte vai **até o fundo (parede Leste)** como cabideiro, idêntico ao outro lado. A **Torre Sapateira do fundo foi MANTIDA** (`x=3075..3635`, `z=560..1485`, `560 × 925 × 2800 mm`, 10 prateleiras ~165 mm, abre para o corredor). Ela fica entre o armário Norte (`z≤560`) e a divisória (`z≥1485`), sem sobreposição; os cabideiros dos dois lados passam por trás/ao lado dela em `z` diferentes.
- **Dimensões:** `2780 × 560 × 2800 mm` (`x=855..3635`, `z=0..560`). Corredor livre do closet: `925 mm`.
- **Construção (igual à divisória):** topo lateral `Nodo` Oeste (`x=855..870`), rodapé `60 mm`, `4` divisórias verticais (`x=870/1790/2340/3620`), interior `527 mm` de profundidade (`z=33..560`), fundo `6 mm` em `z=27..33` (folga de `27 mm` para prumo/eletroduto), tampo + régua de teto `20 mm`.
- **Vãos (espelho):** Oeste `905 mm` cabideiro simples (haste `y=2050`) | Centro `535 mm` colmeia 5 prateleiras | Leste `1265 mm` cabideiro duplo (hastes `y=2050` e `y=1080`), maleiro em `y=2210`.

### Zona 3 — Parede Sul (TV, Prateleiras e Janela)

- **Painel de TV (`2710 mm` L × `2800 mm` A — acabamento `Nodo`):**
  - Montado sobre **sarrafeamento de MDF `15/18 mm`** afastado da alvenaria (`15–20 mm`) para passagem oculta de cabos da TV.
  - Dividido em `3` faixas verticais de `~900 mm` cada: inferiores (`2265 mm` altura) + superiores (`535 mm` altura).
  - **Reforço estrutural:** Chapa/sarrafo duplo atrás da área da TV (`950 × 570 mm`) para fixação segura do suporte articulado ou fixo.
- **Prateleiras Pretas (`MDF Preto Tx 15 mm` ou `25 mm` engrossado — recomendo `18–25 mm` na longa):**
  - `1×` Prateleira superior longa acima da TV e das prateleiras laterais: `1728 × 150 mm` (espessura `15` ou `25 mm`).
  - `3×` Prateleiras curtas empilhadas à esquerda (próximo à janela): `600 × 150 mm` cada.
  - *Fixação:* Suportes invisíveis (pino metálico embutido no painel) ou cantoneiras ocultas parafusadas pelo verso do painel antes da fixação na parede.

---

## 5. Pontos de Elétrica e Iluminação a Prever Antes da Montagem

1. **Closet (teto):** `2×` perfis/barras lineares LED (`~1936 mm`) + `6×` spots embutidos (2 fileiras de 3).
2. **Cabeceira (parede divisória):** `2×` pontos de arandela acima dos criados-mudos + `1` ou `2` conjuntos de tomada/interruptor lateral.
3. **Parede Sul (TV):** Tomada alta + conduíte para HDMI/antena/rede atrás da `TV 40"`.

---

## 6. Checklist de Etapas para Conclusão

- [x] Inicializar repositório Git, configurar branch `feat/projeto-marcenaria-suite` e registrar planta base.
- [x] Extrair dados completos do Mooble (planta 2D, dimensões, aberturas, módulos e vistas 3D).
- [x] Consolidar medidas reais na spec e reconciliar com planta manuscrita.
- [x] Definir engenharia de marcenaria por zona (caixaria, bases, fundos estruturais e emendas de chapa).
- [ ] Gerar plano de corte e lista de materiais/ferragens em [`plano-de-corte-e-materiais.md`](./plano-de-corte-e-materiais.md).
- [ ] Conferência final em obra com trena laser (parede Leste `4920 × 4986 mm` e pé-direito `2800 × 2810 mm`) antes do corte.

---

## 7. Próximo Passo para Retomada

Validar as medidas conferidas em obra (especialmente parede Leste e pé-direito exato) e enviar [`spec-marcenaria-suite.md`](./spec-marcenaria-suite.md) + [`plano-de-corte-e-materiais.md`](./plano-de-corte-e-materiais.md) para orçamento com marceneiros.

---

## 8. Visualizador HTML (redesenho 2026-12-12)

- [projeto-marcenaria-suite.html](../projeto-marcenaria-suite.html): lista de zonas � esquerda, palco (3D, planta, eleva��o, lista de corte) ao centro e *etiqueta da pe�a* � direita (medida, material e diagrama de fita de borda).
- Atalho por URL: `arquivo.html#vista/zona/idPeca` (ex.: `#elev/sapateira/Z2-9`). Vistas: `3d`, `planta`, `elev`, `corte`.
- O 3D e as fontes carregam de CDN (precisa de internet); planta, eleva��o e lista de corte funcionam offline.


---

## 9. Estado atual e como retomar (2026-12-12)

**Branch:** `feat/projeto-marcenaria-suite` (tudo commitado).

**Feito**
- Extra��o do Mooble, spec, plano de corte (`plano-de-corte-marceneiro.csv`), auditoria de medidas sem sobreposi��o.
- Arm�rio Norte espelhado at� a parede Leste + Torre Sapateira mantida no fundo.
- HTML redesenhado (lista de zonas, palco 3D/planta/eleva��o/corte, etiqueta da pe�a com diagrama de fita).
- Ilumina��o din�mica (slider "Luz do dia", presets, "Luz interna" com 6 spots + 2 arandelas, sombras) e texturas procedurais (veio Nodo, melamina, piso carvalho).

**Bug aberto (pr�ximo passo)**
- No **3D � noite** (horas com sol abaixo do horizonte, ex.: `#3d/all//19` e `//21`) a vista fica vazia/escura. De dia funciona. O renderer desenha (173 draw calls, sem erro de JS), ent�o � problema de ilumina��o/exposi��o noturna ou de visibilidade. Investigar `setTime()` (hemi/moon/interior lights), talvez subir exposi��o � noite ou checar se as pe�as ficam pretas sobre o fundo `.night`.
- Os screenshots de teste usam Edge headless (`--enable-unsafe-swiftshader`); o gerador do HTML est� em `scratch/build_ui.py` (fora do repo, na pasta do conversation) e o HTML final � o arquivo do repo.

**Pend�ncias de obra**
- Conferir com trena laser: parede Leste (4986 Mooble � 4920 planta � m�o) e p�-direito (2810 � 2800).
- Enviar HTML + CSV + PDF ao marceneiro.
