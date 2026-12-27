# Spec: Projeto Executivo de Marcenaria & Luminotécnica — Suíte Casal (V4)

**Branch:** `main` (evolução direta da V3 com feedback da Michele)  
**Versão Anterior Preservada (V1):** [`projeto-marcenaria-suite-v1.html`](../projeto-marcenaria-suite-v1.html) | [`spec-marcenaria-suite-v1.md`](./spec-marcenaria-suite-v1.md) | [`plano-de-corte-marceneiro-v1.csv`](../plano-de-corte-marceneiro-v1.csv) | Branch git `backup/v1-original`  
**Status:** V4 Consolidada — Cabeceira Lisa Itapuã + Mesas Off-White/Dourado + Painel TV Orgânico em L c/ LED (Sem Rack) + Cotas 3D  
**Última atualização:** 2026-12-14

---

## 1. O que Evoluiu na V4 (Feedback Michele)

1. **Cabeceira Mantida Lisa (Sem Ripado) + Novas Mesas de Cabeceira:**
   - Painel da cabeceira revertido para o padrão liso contínuo **Duratex Itapuã (`15 mm`)** piso-teto (`2765 × 2800 mm`, emenda planejada a `2265 mm`), sem ripado e sem divisão meia-parede.
   - **2× Mesas de Cabeceira (`480 × 560 × 400 mm`):** Caixaria **Branco Ártico Tx / Off-White** com **2 gavetas** (corrediças ocultas Blum Tandem) + **4× puxadores concha dourados** + **base metálica tubular dourada/latão (`160 mm` A)** apoiada no piso.
2. **Parede da TV até a Parede Leste (`2710 mm`) — Painel Branco Avançado c/ Arco LED (Sem Rack):**
   - Fundo **Duratex Itapuã (`15 mm`)** recuado (`z = 4953..4968`) cobrindo toda a parede (`x = 925..3635`), com 3 frisos verticais sutis à esquerda (sem ripado).
   - **Painel Branco Ártico Tx (`18 mm`)** avançado na frente (`z = 4930..4948`, `x = 1525..3635`) até a parede Leste, com canto superior esquerdo arredondado (`R = 380 mm`) e fita **LED Stella `2700K`** oculta atrás da borda iluminando a madeira Itapuã.
   - **Sem rack/hack** abaixo da TV (`~780 mm` livres de circulação). Cortina dupla (**Blackout + Voal**) na janela Leste (`z = 2630..4830`) com abertura/fechamento interativo no 3D.
3. **Cotas 3D Visíveis:** Botão **Medidas 3D** ativo por padrão no visualizador, exibindo todas as dimensões principais diretamente na cena 3D e nas elevações 2D.

---

## 2. Geometria do Ambiente e Reconciliação de Medidas

- **Pé-direito:** `2800 mm` de projeto (`2810 mm` Mooble, com régua de ajuste superior `20–30 mm`).
- **Parede Norte:** `3635 mm` (`z = 0`), Porta NW `847 × 2100 mm`.
- **Parede Leste:** `4986 mm` Mooble / `4920 mm` planta à mão (`x = 3635`), Janela Deslizante `2070 × 1680 mm` (`z = 2696..4766`, peitoril `461 mm`).
- **Parede Sul (TV):** `2710 mm` (`x = 925..3635`, `z = 4986`).
- **Corredor Oeste:** `855 mm` livres (`x = 0..855`).

---

## 3. Auditoria Milimétrica Sem Sobreposições (Eixos X, Y, Z)

- **Eixo X (Divisória e Armário Norte):** `855 mm` (corredor) + `15 mm` (topo Oeste) + `920 + 925 + 920 mm` (`2765 mm`) = **`3635 mm` exatos**.
  - Na face Sul da divisória, tanto o ripado inferior (`y = 0..1200`) quanto o painel superior liso (`y = 1220..2800`) cobrem integralmente `2765 mm` (`x = 870..3635`) em `3` módulos (`920 + 925 + 920 mm`).
- **Eixo Z (Closet Norte → Divisória):** `560 mm` (Armário Norte) + `925 mm` (Corredor livre / Sapateira) = **`1485 mm` exatos**.
- **Eixo Z (Divisória `560 mm`):** `527 mm` (caixaria closet) + `18 mm` (miolo estrutural) + `15 mm` (painel cabeceira) = **`560 mm` exatos**.
- **Eixo Z (Quarto até Parede TV `4986 mm`):** `1485 + 560` (`2045 mm`) + `2108 mm` (cama Queen até `4153 mm`) + `520 mm` (circulação livre na altura do rack slim `280 mm`, ou `800 mm` acima de `y = 540 mm`) + `280 mm` (rack `z = 4673..4953`) + `33 mm` (`18 mm` sarrafo + `15 mm` painel fundo) = **`4986 mm` exatos**.
- **Eixo X (Parede TV `2710 mm`):** `925..1375` (`450 mm` Ripado Esq.) + `1375..3030` (`1655 mm` Painel Central Liso c/ Moldura LED) + `3030..3510` (`480 mm` Torre de Nichos Iluminados) + `3510..3635` (`125 mm` folga livre p/ cortina Leste) = **`2710 mm` exatos**.

---

## 4. Análise de Arquiteto — Projeto Luminotécnico (Stella Iluminação)

> **Padrão técnico recomendado:** Linha **Stella** (`24V` nas fitas LED para evitar queda de tensão em trechos longos, `IRC ≥ 90`, difusor leitoso em alumínio anodizado preto/branco, fontes *driver* Stella bivolt ocultas no maleiro do closet e atrás do painel da TV com acesso por tampa articulada).

| Zona | Ponto Luminotécnico | Tipo / Modelo Referência Stella | Temp. Cor | Acionamento / Função |
| :--- | :--- | :--- | :---: | :--- |
| **Cabeceira (Sanca Horizontal)** | Friso contínuo a `y = 1200 mm` (`2765 mm` L) | Perfil Embutir `17×8 mm` + Fita LED `14W/m 24V` | `2700K` | Interruptor paralelo cabeceira / cena *Aconchego* (lava painel claro superior) |
| **Cabeceira (Criados-Mudos)** | Sob a base dos 2 criados flutuantes (`y = 315 mm`) | Perfil Micro `12×8 mm` + Fita LED `4,8W/m` | `2700K` | Luz guia noturna (balizamento sem ofuscar) |
| **Cabeceira (Leitura)** | `2×` Pendentes cilíndricos delgados sobre criados | Pendente cilíndrico preto/latão c/ LED focal | `2700K` | Interruptores individuais esquerdo e direito |
| **Parede TV (Moldura 3 Lados)** | Topo + laterais esq./dir. do painel liso (`1655 × 2265 mm`) | Perfil Embutir `17×8 mm` + Fita LED `24V 10W/m` | `2700K` | Cena *Cinema* (moldura arquitetônica limpa, zero reflexo na tela) |
| **Parede TV (Rack + Nichos)** | Sob o rack reto (`y = 215 mm`) + topo dos 4 nichos | Perfil Micro `12×8 mm` + Fita `4,8W/m` | `2700K` | Destaque decorativo + efeito flutuante |
| **Closet (Armários)** | Sob maleiro (`y = 2210 mm`, `2× 2700 mm`) | Perfil Embutir `12×8 mm` recuado `35 mm` da borda | `3000K` | Sensor de presença / porta (`IRC 90` p/ fidelidade de cor das roupas) |
| **Closet (Sapateira)** | Perfis verticais internos nas laterais frontais (`y = 60..2200 mm`) | Perfil `45°` interno nas 2 laterais | `3000K` | Acionamento conjunto com sensor do closet |
| **Teto Corredor + Closet** | `6×` Spots embutidos + Perfil Linear L no forro (`x=420`, `z=1020`) | Mini Spot Stella No-Frame + Perfil Linear Embutido | `3000K` | Iluminação geral funcional do corredor e closet |

---

## 5. Especificação Detalhada por Zona

### Zona 1 — Divisória Cabeceira × Closet (`x = 855..3635`, `z = 1485..2045`)
- **Face Sul (Cama):**
  - **Inferior (`y = 0..1200 mm`):** **Duratex Itapuã (`15 mm`)**, dividido em `920 + 925 + 920 mm`, revestido por **ripado vertical contínuo** (`60 ripas 30×15 mm`, passo `45 mm`).
  - **Friso LED (`y = 1200..1220 mm`):** Perfil LED Stella embutido apontado para cima.
  - **Superior (`y = 1220..2800 mm`):** **Duratex Branco Ártico Tx (`15 mm`)** liso contínuo (`920 + 925 + 920 mm`), com emenda planejada a `2265 mm`, recebendo `2×` quadros minimalistas centralizados.
  - **Cabeceira Estofada Reta (`1600 × 650 × 100 mm`, `y = 550..1200 mm`):** Linho bege/fendi liso, cantos retos.
  - **2× Mesas de Cabeceira Off-White Acetinado (`480 × 400 × 400 mm`, `y = 160..560 mm` sobre base dourada):** caixaria real (`tampo, base, laterais 15 mm + fundo 6 mm`) + **2 gavetas reais por mesa** com **corrediças ocultas Blum Tandem 350 mm** e 4 puxadores concha dourados.
- **Face Norte (Closet):**
  - Vãos `800 / 535 / 1370 mm` em **Duratex Branco Ártico Tx (`15 mm`)** (espelhado no Armário Norte):
    - **Vão Esquerdo / Entrada (`800 mm`):** `3` gavetas completas (`15 mm` frentes `780 × 230`, laterais `450 × 170`, traseira/contra-frente `728 × 170` + fundo `6 mm` `744 × 440`) com **puxador cava reta oca (`260 × 32 mm`)** e **corrediças telescópicas ocultas/invisíveis** sob o fundo + `4` prateleiras acima (`~329 mm` úteis).
    - **Vão Central (`535 mm`):** base + `5` prateleiras alinhadas às do vão `800` (`5 × 329 mm` + vão inferior maior de `376 mm`).
    - **Vão Direito / Fundo (`1370 mm`):** cabideiro duplo + prateleira inferior (`y = 330..345 mm`, `215 mm` úteis abaixo).

### Zona 2 — Armário Norte + Torre Sapateira
- Espelho exato da face closet da divisória (`x = 855..3635`, `z = 0..560`), também com **gaveteiro de 3 gavetas** no vão central e **perfis LED Stella** internos.
- **Torre Sapateira (`x = 3239..3635`, `z = 560..1485`, `350 mm` úteis + `40 mm` trilho embutido = `396 mm` total):** rodapé `100 mm`, base e maleiro avançados (`390 mm`), vão inferior `200 mm`, `10` prateleiras com `175 mm` úteis cada + maleiro `550 mm` (aberto) + **2 portas de correr em Duratex Itapuã** embutidas abaixo do maleiro (`y = 120..2208 mm`) com trilhos `2 vias` internos (sem LED interno).
- **Entrada do Closet (`x = 813..855`, `z = 560..1485`):** painel **Fixo** superior em Duratex Itapuã (`y = 2265..2800 mm`) + **2 portas de correr em Duratex Itapuã** (`485 × 2245 mm`, abrindo do centro para os lados sobre as laterais Oeste do closet) com trilho duplo `2 vias`.

### Zona 3 — Parede Sul / TV (`x = 925..3635`, `z = 4673..4986`)
- **Módulo Esquerdo (`x = 925..1375`, `450 mm`):** Painel fundo + **ripado vertical em Duratex Itapuã (`15 mm`)** até o teto (`10 ripas 30×15 mm`, emenda `2265 mm`).
- **Módulo Central (`x = 1375..3030`, `1655 mm`):** Painel liso retangular em **Duratex Branco Ártico Tx (`18 mm`)** avançado `20 mm` sobre sarrafos `18 mm`, com **moldura luminosa LED Stella `2700K`** nas bordas esquerda, topo e direita. Comporta TV de `40"` até `55"`.
- **Módulo Direito — Torre de Nichos Iluminados (`x = 3030..3510`, `480 mm`):** Caixaria em **Duratex Itapuã (`15 mm`)** com `260 mm` de profundidade, base fechada (`y = 0..540 mm` alinhada ao rack), **4 nichos abertos (`y = 540..2520 mm`)** com **LED Stella `2700K`** embutido no topo de cada vão e fechamento superior até `2800 mm`. Mantém **`125 mm` de folga livre** até a parede Leste (`x = 3635`) para cortina.
- **Rack Suspenso Reto Slim (`2105 × 320 × 280 mm`, `x = 925..3030`, `y = 220..540 mm`):** 100% reto (`R = 0`), tampo/base em **Itapuã `25 mm`**, `2` gavetões laterais (**Blum Tandem**) + `1` porta basculante central (**Blum Clip Top Blumotion + Aventos HK-S**) em **Itapuã `15 mm`**, com perfil LED inferior.

---

## 6. Ferragens e Metais Premium (Especificação Obrigatória)

| Categoria | Especificação Recomendada | Qtd Est. | Aplicação |
| :--- | :--- | :---: | :--- |
| **Corrediças Ocultas / Telescópicas** | **Blum Tandem Plus Blumotion** (ou *Hettich Quadro V6 Silent System*) `400–450 mm` extração total c/ amortecedor | `10 pares` | `2` gavetas criados-mudos + `2` gavetões rack TV + `6` gavetas internas closet |
| **Dobradiças c/ Amortecedor** | **Blum Clip Top Blumotion 110°** (ou *Hettich Sensys*) + calços click | `8 un.` | Porta basculante rack TV + portas de acesso técnico às fontes LED no maleiro |
| **Articulador Basculante** | **Blum Aventos HK-S** (fechamento suave) | `1 par` | Porta central do rack suspenso da TV |
| **Cabideiros** | Tubo oblongo alumínio anodizado preto fosco + suportes reforçados | `5 barras` | Vãos do Armário Norte e Divisória Closet |
| **Montagem & Nivelamento** | Sistema Minifix + Cavilha + Pés niveladores pesados + Suportes invisíveis `Ø12 mm` | `1 kit` | Montagem limpa sem parafusos aparentes |
