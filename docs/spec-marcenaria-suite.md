# Spec: Projeto Executivo de Marcenaria — Suíte Casal

**Branch:** `feat/projeto-marcenaria-suite`
**Status:** Pausado — Agente de navegador atingiu limite de cota (`RESOURCE_EXHAUSTED 429`, reset em ~4h30m)
**Última atualização:** 2026-12-11

---

## 1. Padrão de Trabalho e Continuidade

- **Uma branch por entrega:** Toda evolução ou entrega deste projeto deve ser feita em uma branch dedicada a partir de `main`.
- **Documentação viva:** Esta spec registra decisões, medidas confirmadas, lista de peças, pendências e os próximos passos para que o trabalho possa ser retomado a qualquer momento sem perda de contexto.

---

## 2. Fontes de Dados do Projeto

1. **Projeto Mooble:** `https://planner.mooble.com/br/projeto/suite-casal_frZ5LftF/editar/cozinha/cozinhas-moduladas`
   - Status: Extração interrompida por erro de cota no modelo do agente de navegador (`flash` — `RESOURCE_EXHAUSTED 429`). Pode ser retomada após o reset da cota, com outro modelo autorizado pelo usuário, ou com prints/exportação manual do botão "2D" e "Orçamento".
2. **Planta manuscrita de referência:** [`planta-quarto-closet.jpeg`](../planta-quarto-closet.jpeg)
3. **Captura inicial da tela do Mooble:** fornecida pelo usuário no início da sessão.

---

## 3. Medidas Preliminares (Planta Manuscrita de Referência)

> ⚠️ Valores abaixo são da planta manuscrita [`planta-quarto-closet.jpeg`](../planta-quarto-closet.jpeg) e serão cruzados/validados com os dados exatos extraídos do Mooble.

- **Pé-direito (altura):** `2,80 m` (`2800 mm`)
- **Paredes principais (sentido horário aproximado):**
  - Parede superior (fundo do closet): `3,635 m` (`3635 mm`) — sendo `0,847 m` à esquerda + `2,788 m` ocupados pelo armário superior do closet (`0,55 m` de profundidade).
  - Parede direita: `4,920 m` (`4920 mm`) — região do closet com `2,00 m` no trecho superior, vão/passagem entre armários de `0,90 m`, e janela na região do quarto.
  - Parede inferior (pé da cama / TV): `2,71 m` (`2710 mm`), com chanfro/degrau de `0,22 m` no canto direito e recuo de `0,97 m` para o corredor esquerdo.
  - Parede esquerda: `5,190 m` (`5190 mm`), com largura do corredor de entrada de `0,92 m`.
- **Cama e circulação:**
  - Colchão: `1,58 m × 1,98 m` (Queen)
  - Estrutura da cama: `1,68 m × 2,108 m`
  - Criados-mudos: `0,50 m` de largura cada
  - Parede/móvel divisório da cabeceira: `0,55 m` de profundidade
  - Distância da divisória da cabeceira até a parede inferior: `2,98 m`
  - Circulação aos pés da cama: `0,90 m`

---

## 4. Zonas de Marcenaria Identificadas (Visualização Inicial)

1. **Zona 1 — Closet (atrás da cabeceira):**
   - Armário parede superior (fundo), armário na face traseira da divisória da cabeceira, nichos/cabideiros/gaveteiros internos e fechamento superior até o teto.
2. **Zona 2 — Painel Divisório / Cabeceira (face voltada para a cama):**
   - Painel piso-teto estruturando a divisão quarto × closet, com maleiro/armários superiores, arandelas, quadros e criados-mudos laterais.
3. **Zona 3 — Área da Janela / Pé da Cama / TV:**
   - Painel divisor/TV no pé da cama e prateleiras/módulos próximos à janela.

---

## 5. Checklist de Etapas para Conclusão

- [x] Inicializar repositório Git, configurar branch `feat/projeto-marcenaria-suite` e registrar planta base.
- [ ] Extrair dados completos do Mooble (JSON/cena, planta 2D, Orçamento e vistas 3D).
- [ ] Consolidar planta baixa técnica cotada com medidas exatas (mm) e conferir divergências entre Mooble e planta manuscrita.
- [ ] Detalhar cada módulo de marcenaria (dimensões externas, caixaria, espessuras de MDF 15/18/25mm, fundos, frentes, ferragens, corrediças, dobradiças, cabideiros, fita de borda).
- [ ] Gerar plano de corte / lista de materiais e ferragens para orçamento com marceneiro.
- [ ] Revisar especificações de elétrica/iluminação embutida (arandelas, pontos de tomada, TV) e folgas de instalação.

---

## 6. Próximo Passo para Retomada

Aguardar a finalização da extração do agente no Mooble e incorporar os dados exatos (paredes, aberturas, módulos e acabamentos) na Seção 3 e Seção 4 desta spec.
