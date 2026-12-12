# Spec: Projeto Executivo de Marcenaria â€” SuÃ­te Casal

**Branch:** `feat/projeto-marcenaria-suite`  
**Status:** Dados extraÃ­dos do Mooble â€” Projeto executivo de marcenaria consolidado  
**Ãšltima atualizaÃ§Ã£o:** 2026-12-12

---

## 1. PadrÃ£o de Trabalho e Continuidade

- **Uma branch por entrega:** Toda evoluÃ§Ã£o ou entrega deste projeto Ã© feita em uma branch dedicada a partir de `main`.
- **DocumentaÃ§Ã£o viva:** Esta spec registra as medidas reais extraÃ­das do Mooble, a reconciliaÃ§Ã£o com a planta manuscrita, as decisÃµes construtivas de marcenaria e os prÃ³ximos passos.
- **Documento complementar para o marceneiro:** [`plano-de-corte-e-materiais.md`](./plano-de-corte-e-materiais.md)
- **Visualizador interativo (HTML clicÃ¡vel + PDF):** [`projeto-marcenaria-suite.html`](../projeto-marcenaria-suite.html)
- **Planilha exportÃ¡vel (Excel / Cortecloud):** [`plano-de-corte-marceneiro.csv`](../plano-de-corte-marceneiro.csv)

---

## 2. Fontes de Dados do Projeto

1. **Projeto Mooble:** `https://planner.mooble.com/br/projeto/suite-casal_frZ5LftF/editar/cozinha/cozinhas-moduladas` (`Suite Casal de Walter`)
   - **Status:** ExtraÃ§Ã£o concluÃ­da (geometria 2D/3D, aberturas, mÃ³dulos, acabamentos, referÃªncias e cotas em milÃ­metros).
   - *Nota:* O botÃ£o **OrÃ§amento** do Mooble exige login (`mooble.com/br/Login`), portanto toda a lista de itens e medidas foi extraÃ­da diretamente da cena 2D/3D via painÃ©is de *Info / Detalhes / PosiÃ§Ã£o*.
2. **Planta manuscrita de referÃªncia:** [`planta-quarto-closet.jpeg`](../planta-quarto-closet.jpeg)

---

## 3. Geometria do Ambiente e ReconciliaÃ§Ã£o de Medidas

### 3.1. DimensÃµes Gerais e Aberturas (Dados do Mooble)

- **PÃ©-direito:** `2810 mm` (`281,0 cm`) | Rodaforro: Desligado | RodapÃ©: Desligado
- **Formato do ambiente:** RetÃ¢ngulo ortogonal em L (Ã¢ngulos de 90Â°) com corredor de entrada no canto inferior esquerdo (Sudoeste).
- **Paredes (espessura modelada: `150 mm`):**
  - **Parede Norte (fundo do closet):** `3635 mm`
  - **Parede Leste (parede da janela):** `4986 mm`
  - **Parede Sul (parede da TV / pÃ© da cama):** `2710 mm`
  - **Parede do degrau do corredor (Nâ€“S):** `920 mm`
  - **Parede Sudoeste (porta de entrada):** `920 mm`
  - **Parede Oeste (corredor esquerdo):** `5960 mm` (externa)
- **Aberturas:**
  1. **Porta Noroeste (parede Norte, extremo esquerdo):** `847 Ã— 2100 Ã— 180 mm` (`Porta de Giro 50`).
  2. **Porta Sudoeste (corredor de entrada):** `920 Ã— 2100 Ã— 190 mm` (`Porta de Giro 50`).
  3. **Janela Leste (deslizante):** `2070 Ã— 1680 Ã— 100 mm` (`Janela Deslizante 13`), peitoril a `461 mm` do piso, verga a `669 mm` do teto (`461 + 1680 + 669 = 2810 mm`), afastada `220 mm` do canto da parede Sul (TV).

### 3.2. ReconciliaÃ§Ã£o Mooble Ã— Planta Manuscrita

| Item | Mooble | Planta Manuscrita | AÃ§Ã£o para Obra / Marceneiro |
| :--- | :---: | :---: | :--- |
| PÃ©-direito | `2810 mm` | `2800 mm` | Projetar altura Ãºtil em `2800 mm` com rÃ©gua/fechamento de teto de `20â€“30 mm` para ajuste em obra. |
| Parede Norte | `3635 mm` | `3635 mm` | Coincidem exatamente (`847 mm` porta + `2788 mm` armÃ¡rio). |
| Parede Leste | `4986 mm` | `4920 mm` | DiferenÃ§a de `66 mm`: conferir trena/laser no trecho entre janela e closet antes do corte final. |
| Parede Sul (TV) | `2710 mm` | `2710 mm` | Coincidem exatamente (`3` painÃ©is de ~`900 mm`). |
| Janela Leste | `2070 mm` | `2070 mm` | Coincidem exatamente; afastamento de `220 mm` da parede Sul tambÃ©m coincide. |
| Passagem Oeste (cabeceira) | `855 mm` | `~900 mm` | Manter corredor livre mÃ­nimo de `850â€“900 mm`. |
| CirculaÃ§Ã£o pÃ© da cama | `634 mm` (colcha `2200`) | `900 mm` (cama `2108`) | Como nÃ£o hÃ¡ rack no chÃ£o, circulaÃ§Ã£o real fica entre `650â€“850 mm` conforme modelo da cama. |

---

## 4. Projeto Executivo de Marcenaria por Zona

> **Diretriz construtiva principal:** No Mooble o projeto foi montado com painÃ©is soltos `MDP BP 15mm` (`Luciane ACE 730` nas cores `Nodo` e `Branco Mat`). Para execuÃ§Ã£o real em marcenaria, **os painÃ©is viram caixaria estrutural em MDF** com bases recuadas/niveladores (`60 mm`), fundos estruturais (`18 mm`), fita de borda em todas as faces aparentes e **emenda planejada a `2265 mm` de altura** (pois a chapa padrÃ£o de MDF mede `2750 Ã— 1840 mm` e o pÃ©-direito Ã© `2800â€“2810 mm`).

### 4.1. Auditoria MilimÃ©trica Sem SobreposiÃ§Ãµes (Eixos X, Y, Z)

- **Eixo X (ArmÃ¡rio Norte, espelho da DivisÃ³ria):** `855 mm` (passagem/porta NW) + `15 mm` (topo `Nodo`) + `905 + 15 + 535 + 15 + 1265 + 15 + 15 mm` (vÃ£os e divisÃ³rias) = **`3635 mm` exatos**, indo atÃ© a parede Leste.
- **Eixo X (DivisÃ³ria Cabeceira `3635 mm`):** `855 mm` (Passagem livre alinhada Ã  porta NW) + `15 mm` (Topo `Nodo` Oeste) + `920 + 925 + 920 mm` (`2765 mm` painÃ©is `Nodo`) = **`3635 mm` exatos**.
- **Eixo Z (Closet `1485 mm` â€” Norte â†’ DivisÃ³ria):** `560 mm` (Prof. ArmÃ¡rio Norte = `27` folga + `6` fundo + `527` interior) + `925 mm` (Corredor livre do closet / Largura da Sapateira Leste entre ArmÃ¡rio Norte e DivisÃ³ria) = **`1485 mm` exatos**.
- **Eixo Z (Profundidade da DivisÃ³ria `560 mm`):** `527 mm` (Caixaria Closet Face Norte) + `18 mm` (Fundo Estrutural Central) + `15 mm` (Painel Cabeceira `Nodo`) = **`560 mm` exatos**.
- **Eixo Z (Quarto atÃ© Parede TV `4986 mm`):** `1485 + 560` (DivisÃ³ria atÃ© `2045 mm`) + `2108 mm` (Cama Queen atÃ© `4153 mm`) + `800 mm` (CirculaÃ§Ã£o livre aos pÃ©s da cama) + `33 mm` (`18 mm` sarrafo + `15 mm` painel TV) = **`4986 mm` exatos**.
- **Eixo X (Parede Sul TV `2710 mm`):** `900 + 910 + 900 mm` = **`2710 mm` exatos**. Prateleiras curtas (`600 mm`) afastadas `120 mm` da parede Leste (folga livre para cortina/persiana).

### Zona 1 â€” DivisÃ³ria Cabeceira Ã— Closet (MÃ³vel Autoportante Pisoâ€“Teto)

- **DimensÃµes totais:** `~2760â€“2780 mm` (L) Ã— `~555â€“565 mm` (P) Ã— `2800 mm` (A).
- **PosiÃ§Ã£o:** Encostada na parede Leste, afastada `1485 mm` da parede Norte e `2954 mm` da parede Sul; deixa passagem livre de `~855 mm` no corredor Oeste.
- **EstruturaÃ§Ã£o real (Marcenaria):**
  - **Base/RodapÃ©:** `50 mm` de altura em MDF `18 mm` (ou pÃ©s niveladores ocultos com rodapÃ© frontal removÃ­vel) para nivelamento no piso e proteÃ§Ã£o contra umidade.
  - **Fundo estrutural central:** MDF `15 mm` ou `18 mm` (nÃ£o usar `6 mm` solto, pois a peÃ§a Ã© autoportante e recebe parafusos da cabeceira, TV/arandelas e cargas dos cabideiros). Prever **cÃ¢mara tÃ©cnica de `20â€“25 mm`** ou eletrodutos embutidos entre o fundo do closet e o painel da cabeceira para fiaÃ§Ã£o das **2 arandelas** e **tomada/interruptores**.
  - **FixaÃ§Ã£o:** Ancorada na parede Leste (cantoneiras/buchas) e no teto (rÃ©gua de fechamento superior fixada na laje/forro estrutural).
- **Face Sul (voltada para a Cama â€” acabamento `Nodo`):**
  - PainÃ©is inferiores (`0` a `2265 mm`): modulaÃ§Ã£o em `3` panos verticais (`~920 + 900 + 940 mm` Ã— `2265 mm` Ã— `15/18 mm`).
  - PainÃ©is superiores / maleiro aparente (`2265` a `2800 mm`): `3` panos (`~920 + 900 + 940 mm` Ã— `535 mm`).
  - Fechamento lateral Oeste (topo voltado ao corredor): `556 Ã— 2265 mm` (inferior) + `544 Ã— 535 mm` (superior) em `Nodo`.
  - **MobiliÃ¡rio solto associado:** Cabeceira estofada Queen (`1600 Ã— 1250 Ã— 120 mm`), cama Queen (`1680 Ã— 2108 mm` / colcha `1900 Ã— 2200 mm`), 2Ã— criados-mudos (`450 Ã— 620 Ã— 400 mm`), 2Ã— quadros (`605 Ã— 600 mm`) e 2Ã— arandelas.
- **Face Norte (voltada para o Closet â€” acabamento `Branco Tx/Mat`):**
  - Profundidade Ãºtil interna do nicho: `~520 mm` (descontando painel `Nodo` + fundo estrutural).
  - Dividida em **3 vÃ£os** com divisÃ³rias verticais de `15/18 mm` (`2150 mm` atÃ© base do maleiro) + maleiro superior contÃ­guo (`~535 mm` altura):
    1. **VÃ£o Leste:** Cabideiro duplo (superior + inferior) + prateleira de base (`~770â€“900 mm` largura).
    2. **VÃ£o Central:** Colmeia/torre com **5 prateleiras** internas + base (`~520â€“550 mm` largura).
    3. **VÃ£o Oeste (junto ao corredor):** Cabideiro + prateleira de base.

### Zona 2 â€” ArmÃ¡rio Parede Norte (ESPELHO da face do closet da DivisÃ³ria)

- **DecisÃ£o (2026-12-12):** O armÃ¡rio Norte vai **atÃ© o fundo (parede Leste)** como cabideiro, idÃªntico ao outro lado. A **Torre Sapateira do fundo foi MANTIDA** (`x=3075..3635`, `z=560..1485`, `560 Ã— 925 Ã— 2800 mm`, 10 prateleiras ~165 mm, abre para o corredor). Ela fica entre o armÃ¡rio Norte (`zâ‰¤560`) e a divisÃ³ria (`zâ‰¥1485`), sem sobreposiÃ§Ã£o; os cabideiros dos dois lados passam por trÃ¡s/ao lado dela em `z` diferentes.
- **DimensÃµes:** `2780 Ã— 560 Ã— 2800 mm` (`x=855..3635`, `z=0..560`). Corredor livre do closet: `925 mm`.
- **ConstruÃ§Ã£o (igual Ã  divisÃ³ria):** topo lateral `Nodo` Oeste (`x=855..870`), rodapÃ© `60 mm`, `4` divisÃ³rias verticais (`x=870/1790/2340/3620`), caixaria `554 mm` de profundidade (`z=6..560`), fundo `6 mm` em `z=0..6` encostado na parede Norte, tampo + rÃ©gua de teto `20 mm`.
- **VÃ£os (espelho):** Oeste `905 mm` cabideiro simples (haste `y=2050`) | Centro `535 mm` colmeia 5 prateleiras | Leste `1265 mm` cabideiro duplo (hastes `y=2050` e `y=1080`), maleiro em `y=2210`.

### Zona 3 â€” Parede Sul (TV, Prateleiras e Janela)

- **Painel de TV (`2710 mm` L Ã— `2800 mm` A â€” acabamento `Nodo`):**
  - Montado sobre **sarrafeamento de MDF `15/18 mm`** afastado da alvenaria (`15â€“20 mm`) para passagem oculta de cabos da TV.
  - Dividido em `3` faixas verticais de `~900 mm` cada: inferiores (`2265 mm` altura) + superiores (`535 mm` altura).
  - **ReforÃ§o estrutural:** Chapa/sarrafo duplo atrÃ¡s da Ã¡rea da TV (`950 Ã— 570 mm`) para fixaÃ§Ã£o segura do suporte articulado ou fixo.
- **Prateleiras Pretas (`MDF Preto Tx 15 mm` ou `25 mm` engrossado â€” recomendo `18â€“25 mm` na longa):**
  - `1Ã—` Prateleira superior longa acima da TV e das prateleiras laterais: `1728 Ã— 150 mm` (espessura `15` ou `25 mm`).
  - `3Ã—` Prateleiras curtas empilhadas Ã  esquerda (prÃ³ximo Ã  janela): `600 Ã— 150 mm` cada.
  - *FixaÃ§Ã£o:* Suportes invisÃ­veis (pino metÃ¡lico embutido no painel) ou cantoneiras ocultas parafusadas pelo verso do painel antes da fixaÃ§Ã£o na parede.

---

## 5. Pontos de ElÃ©trica e IluminaÃ§Ã£o a Prever Antes da Montagem

1. **Closet (teto):** `2Ã—` perfis/barras lineares LED (`~1936 mm`) + `6Ã—` spots embutidos (2 fileiras de 3).
2. **Cabeceira (parede divisÃ³ria):** `2Ã—` pontos de arandela acima dos criados-mudos + `1` ou `2` conjuntos de tomada/interruptor lateral.
3. **Parede Sul (TV):** Tomada alta + conduÃ­te para HDMI/antena/rede atrÃ¡s da `TV 40"`.

---

## 6. Checklist de Etapas para ConclusÃ£o

- [x] Inicializar repositÃ³rio Git, configurar branch `feat/projeto-marcenaria-suite` e registrar planta base.
- [x] Extrair dados completos do Mooble (planta 2D, dimensÃµes, aberturas, mÃ³dulos e vistas 3D).
- [x] Consolidar medidas reais na spec e reconciliar com planta manuscrita.
- [x] Definir engenharia de marcenaria por zona (caixaria, bases, fundos estruturais e emendas de chapa).
- [ ] Gerar plano de corte e lista de materiais/ferragens em [`plano-de-corte-e-materiais.md`](./plano-de-corte-e-materiais.md).
- [ ] ConferÃªncia final em obra com trena laser (parede Leste `4920 Ã— 4986 mm` e pÃ©-direito `2800 Ã— 2810 mm`) antes do corte.

---

## 7. PrÃ³ximo Passo para Retomada

Validar as medidas conferidas em obra (especialmente parede Leste e pÃ©-direito exato) e enviar [`spec-marcenaria-suite.md`](./spec-marcenaria-suite.md) + [`plano-de-corte-e-materiais.md`](./plano-de-corte-e-materiais.md) para orÃ§amento com marceneiros.

---

## 8. Visualizador HTML (redesenho 2026-12-12)

- [projeto-marcenaria-suite.html](../projeto-marcenaria-suite.html): lista de zonas à esquerda, palco (3D, planta, elevação, lista de corte) ao centro e *etiqueta da peça* à direita (medida, material e diagrama de fita de borda).
- Atalho por URL: `arquivo.html#vista/zona/idPeca` (ex.: `#elev/sapateira/Z2-9`). Vistas: `3d`, `planta`, `elev`, `corte`.
- O 3D e as fontes carregam de CDN (precisa de internet); planta, elevação e lista de corte funcionam offline.


---

## 9. Estado atual e como retomar (2026-12-12)

**Branch:** `feat/projeto-marcenaria-suite` (tudo commitado).

**Feito**
- Extração do Mooble, spec, plano de corte (`plano-de-corte-marceneiro.csv`), auditoria de medidas sem sobreposição.
- Armário Norte espelhado até a parede Leste + Torre Sapateira mantida no fundo.
- HTML redesenhado (lista de zonas, palco 3D/planta/elevação/corte, etiqueta da peça com diagrama de fita).
- Iluminação dinâmica (slider "Luz do dia", presets, "Luz interna" com 6 spots + 2 arandelas, sombras) e texturas procedurais (veio Nodo, melamina, piso carvalho).

**Corrigido (2026-12-12)**
- Bug do **3D à noite** resolvido: o `transition: background-color .5s` em `#viewport-3d` sem `position: relative; z-index: 1` no `<canvas>` fazia o compositor do navegador ocultar o canvas WebGL ao aplicar a classe `.night`. Removida a transição de fundo e adicionado `z-index: 1` no canvas e `z-index: 2` na legenda `.hint`; validado em Edge headless às `21:00` (`#3d/all//21`) com luzes internas e fundo noturno renderizando normalmente.

**Pendências de obra**
- Conferir com trena laser: parede Leste (4986 Mooble × 4920 planta à mão) e pé-direito (2810 × 2800).
- Enviar HTML + CSV + PDF ao marceneiro.

---

## 10. Especificação Oficial de Chapas — Duratex MaDeFibra BP (2026-12-12)

- **Fabricante / Linha:** **Duratex — MaDeFibra BP** (proteção antibacteriana *Protekto*, certificação *FSC®*).
- **Espessuras padrão de fábrica utilizadas:** `6 mm` (fundos), `15 mm` (painéis e caixaria), `18 mm` (miolo estrutural da divisória, rodapés e sarrafos), `25 mm` (prateleiras da parede da TV).
- **Formato padrão das chapas:** `2750 × 1840 mm` (Linhas *Design* / *Essencial Wood*; linhas *Velluto* / *Acetinatta* usam `2750 × 1850 mm`). A emenda dos painéis a `2265 mm` respeita o limite de `2750 mm` da chapa.
- **Padrões especificados:**
  - **Madeira clara e uniforme (aparente):** **Duratex Itapuã** (*Linha Essencial Wood*, `15 mm`) — madeira clara, tom neutro/aconchegante, poros sutis e poucos veios. *(Alternativas diretas Duratex com proposta similar: **Carvalho Avelã** [Linha Design] ou **Freijó Puro** [Linha Essencial Wood]).*
  - **Caixaria interna e estrutura:** **Duratex Branco Ártico Tx** (`15 mm` caixaria, `18 mm` estrutural/rodapés/sarrafos, `6 mm` fundos).
  - **Prateleiras parede da TV:** **Duratex Preto Tx** (`25 mm` nativo de fábrica, sem necessidade de engrossamento).

---

## 11. Estimativa de Preço e Referências de Compra (2026-12-12)

> Valores de referência calculados sobre a área líquida das peças (aproveitamento de 80% em chapa Duratex `2750 × 1840 mm`), sujeitos a variação regional, frete e orçamento local.

- **Chapas Duratex MaDeFibra BP (`24` chapas estimadas):**
  - `5` chapas **Duratex Itapuã 15 mm** (~`R$ 510` un. | faixa `R$ 494–533`) = `R$ 2.550`
  - `11` chapas **Duratex Branco Ártico Tx 15 mm** (~`R$ 285` un. | faixa `R$ 250–320`) = `R$ 3.135`
  - `4` chapas **Duratex Branco Ártico Tx 18 mm** (~`R$ 350` un. | faixa `R$ 290–490`) = `R$ 1.400`
  - `3` chapas **Duratex Branco Ártico Tx 6 mm** (~`R$ 225` un. | faixa `R$ 200–250`) = `R$ 675`
  - `1` chapa **Duratex Preto Tx 25 mm** (~`R$ 850` un. ou ~`R$ 350` usando retalho/meia chapa para os `0,53 m²` das 4 prateleiras) = `R$ 850`
  - **Subtotal Chapas:** `R$ 8.610` (`R$ 8.110` com retalho nas prateleiras)
- **Ferragens + Fita de Borda PVC (~120 m):** ~`R$ 1.300`
- **Total só Material:** ~`R$ 9.910` (+ ~`R$ 2.200` se terceirizar corte/borda em central)
- **Marcenaria Completa (estimativa chave na mão):** `R$ 19.800 – R$ 25.800`
- **Distribuidores confiáveis de referência:** Leo Madeiras (`leomadeiras.com.br`), Gasômetro Madeiras (`madeirasgasometro.com.br`) e Rede GMAD (`gmad.com.br`).
