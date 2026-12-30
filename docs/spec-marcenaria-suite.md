# Spec: Projeto Executivo de Marcenaria & Luminotécnica — Suíte Casal (V7)

**Branch:** `main` (evolução direta da V6)  
**Versões Anteriores Preservadas:** [`projeto-marcenaria-suite-v6.html`](../projeto-marcenaria-suite-v6.html) | [`projeto-marcenaria-suite-v5.html`](../projeto-marcenaria-suite-v5.html) | [`projeto-marcenaria-suite-v4.html`](../projeto-marcenaria-suite-v4.html) | [`projeto-marcenaria-suite-v1.html`](../projeto-marcenaria-suite-v1.html)  
**Status:** V7 Consolidada — Chapas Estruturais 18 mm · Off-White Suave (Sense) no Painel TV e Criados · Branco Tx no Closet · Portas do Closet Embutidas (-3,5 cm) · Cotas Interativas em Planta e Elevação  
**Última atualização:** 2026-12-29

---

## 1. O que Evoluiu na V7

1. **Chapas Estruturais de `15 mm` → `18 mm`:**
   - Todas as peças que utilizavam `15 mm` (painéis, caixaria do closet, divisórias, prateleiras, portas de correr, frentes e caixotes de gaveta, mesas de cabeceira e moldura Itapuã) passaram para **`18 mm`** (mantendo apenas **`6 mm`** nos fundos contra alvenaria e fundos de gaveta).
2. **Definição de Materiais Duratex:**
   - **Duratex Off-White Suave (Sense) (`18 mm` e `6 mm`):** Painel Interno da TV (`1700 + 200 + 310 mm`) e 2× Mesas de Cabeceira (estilo provençal c/ base e puxadores dourados).
   - **Duratex Branco Tx (`18 mm` e `6 mm`):** Toda a caixaria interna do closet (Armário Norte, Divisória face closet, Gaveteiros internos, Torre Sapateira, rodapés, miolo estrutural e sarrafos da parede da TV).
   - **Duratex Itapuã (`18 mm`):** Painel liso piso-teto da cabeceira, topos Oeste, bandeira e portas de correr do closet e da sapateira, e moldura em L orgânica da parede da TV.
3. **Porta de Correr do Closet Embutida (`-3,5 cm` / `35 mm` internos):**
   - Os topos laterais Oeste em Duratex Itapuã (`18 mm`) permanecem alinhados em `x = 855..873 mm`.
   - Atrás deles, cria-se um **bolso/canal interno de `35 mm` (`x = 873..908 mm`)** onde correm as **2 portas de correr Itapuã (`18 mm`)**, deixando o corredor Oeste de `855 mm` totalmente livre (sem bandô externo).
   - A redução de `35 mm` do bolso somada aos `+15 mm` do aumento de espessura das 5 chapas verticais (`15 → 18 mm`) é absorvida exclusivamente no vão do cabideiro (`1370 mm → 1320 mm`), mantendo intactos os vãos de gaveteiro (`800 mm`) e prateleiras (`535 mm`).
4. **Cotas Interativas e Exibição Completa (Plantas e Elevações):**
   - **Planta Baixa** e **Elevações** exibem todas as medidas por padrão (com botão para ligar/desligar a qualquer momento).
   - Ao clicar em **qualquer peça** na Elevação, Planta, Modelo 3D ou Lista de Corte, o marceneiro vê imediatamente as **distâncias exatas até as peças superior, inferior, esquerda e direita** (além de piso, teto e paredes), tanto desenhadas sobre o esquema quanto na Etiqueta da peça.

---

## 2. Geometria do Ambiente e Reconciliação de Medidas

- **Pé-direito:** `2800 mm` de projeto (`2810 mm` Mooble, com régua de ajuste superior `20 mm`).
- **Parede Norte:** `3635 mm` (`z = 0`), Porta NW `847 × 2100 mm`.
- **Parede Leste:** `4986 mm` Mooble / `4920 mm` planta à mão (`x = 3635`), Janela Deslizante `2070 × 1680 mm` (`z = 2696..4766`, peitoril `461 mm`).
- **Parede Sul (TV):** `2710 mm` (`x = 925..3635`, `z = 4986`).
- **Corredor Oeste:** `855 mm` livres (`x = 0..855`).

---

## 3. Auditoria Milimétrica Sem Sobreposições (Eixos X, Y, Z)

- **Eixo X (Parede Norte e Divisória `3635 mm`):**
  `855 mm` (corredor Oeste) + `18 mm` (topo Oeste Itapuã, `855..873`) + `35 mm` (bolso embutido das portas do closet, `873..908`) + `18 mm` (divisória 1, `908..926`) + `800 mm` (vão entrada, `926..1726`) + `18 mm` (divisória 2, `1726..1744`) + `535 mm` (vão central, `1744..2279`) + `18 mm` (divisória 3, `2279..2297`) + `1320 mm` (vão cabideiro, `2297..3617`) + `18 mm` (divisória 4, `3617..3635`) = **`3635 mm` exatos**.
- **Eixo X — Torre Sapateira (`z = 560..1485`, total `380 mm` com portas de abrir):**
  `3255..3273` (`18 mm` 2 portas de abrir Itapuã sobrepostas + `2 mm` folga) + `3275..3629` (`354 mm` úteis das prateleiras/caixaria) + `3629..3635` (`6 mm` fundo contra alvenaria) = **`380 mm`** (`x = 3255..3635`).
- **Eixo Z (Armário Norte → Divisória):**
  - **Armário Norte (`560 mm`):** `6 mm` fundo (`z = 0..6`) + `554 mm` caixaria (`z = 6..560`).
  - **Corredor Closet (`925 mm`):** `z = 560..1485`.
  - **Divisória (`560 mm`):** `524 mm` caixaria closet (`z = 1485..2009`) + `18 mm` miolo estrutural (`z = 2009..2027`, `x = 908..3635`) + `18 mm` painel cabeceira Itapuã (`z = 2027..2045`, `x = 855..3635`) = **`560 mm` exatos**.
- **Eixo Z (Quarto até Parede TV `4986 mm`):**
  `2045 mm` (até face cabeceira) + `1980 mm` (Cama Queen `1580 × 1980 mm` até `4025 mm`) + **`907 mm`** (circulação livre até painel TV em `z = 4932`) + `18 mm` (Painel Off-White Suave Sense `z = 4932..4950`) + `18 mm` (Moldura L Itapuã `z = 4950..4968`) + `18 mm` (8 sarrafos Branco Tx `z = 4968..4986`) = **`4986 mm` exatos**.
- **Eixo Y (Closet `0..2800 mm` com prateleiras `18 mm`):**
  - Rodapé `0..100 mm` (`100 mm`), Base `100..118 mm` (`18 mm`).
  - Vão `800 mm`: 3 gavetas (`y = 123..833`), tampo gaveteiro `843..861`, 3 prateleiras (`1185`, `1527`, `1869`) → **4 vãos úteis de `324 / 324 / 324 / 323 mm`** até o maleiro (`2210..2228`).
  - Vão `535 mm`: 5 prateleiras alinhadas (`500`, `843`, `1185`, `1527`, `1869`) → **6 vãos úteis (`382 mm` inf + `325 / 324 / 324 / 324 / 323 mm`)**.
  - Vão `1320 mm`: prateleira inferior `333..351` (`215 mm` úteis abaixo) + cabideiro duplo.
  - Maleiro `2228..2780`: **`552 mm` úteis**; tampo + régua teto `2780..2800`.
  - Sapateira: base `100..118`, 10 prateleiras `y = 318 + i × 190` (`200 mm` inf + `9 × 172 mm` + `169 mm` sup), maleiro `2215..2233` (`547 mm` úteis).

---

## 4. Luminotécnica & Ferragens

- **Iluminação:** Perfis LED Stella `24V 3000K IRC 90` de baixo lúmen embutidos no closet (verticais na lateral Oeste/entrada dos vãos `800`/`535`, horizontais sob maleiro e tampo do vão `1320` e sob tampo do maleiro da sapateira) + luminárias reais de teto (perfis lineares corredor Oeste e U do closet, plafon quadrado e 3 spots TV).
- **Ferragens:** `10 pares` corrediças ocultas **Blum Tandem Plus Blumotion** (`4` mesas de cabeceira `300 mm` + `6` closet `450 mm`), sistema deslizante embutido `1 via` (portas do closet atrás do topo Oeste), `8` dobradiças **Blum Clip Top Blumotion 110°** (2 portas de abrir da sapateira) + `4` tampas técnicas, `4` cabideiros oblongos preto fosco, puxadores concha dourados (`4×`) e bases metálicas tubulares em latão dourado (`2×`).
