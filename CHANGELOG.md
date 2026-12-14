# Changelog — LootForge

## Não lançado

### Acessibilidade

- O botão só-ícone de excluir uma entrada da tabela (✕) ganhou
  `aria-label="Excluir entrada"`; antes só tinha `title`.

## 1.0.0

Versão atual descrita no README: editor de tabelas de loot/drop para jogos em
pt-BR, em arquivo único (`index.html`), sem dependências.

### Adicionado

- Tabelas de loot por fonte (inimigo, baú, boss, evento) com criar, editar,
  duplicar e excluir; entradas com item, raridade colorida (comum a lendário),
  ícone pixel 16×16 desenhado por código (12 ícones), peso ou chance,
  quantidade mín–máx e chance % calculada ao vivo.
- Dois modos de rolagem: ponderado (1 item por rolagem, chance = peso ÷ peso
  total) e independente (cada entrada rola a própria chance %), com número de
  rolagens por abertura configurável.
- Drops garantidos, fora da rolagem, e sistema de pity opcional que garante
  um item da raridade mínima ou melhor após o limite de rolagens sem um.
- "Abrir 1 baú" com os itens caindo animados na cor da raridade.
- Simulador Monte Carlo com seed determinística (100, 1.000 ou 10.000
  aberturas): observado vs esperado por item em gráfico e tabela, média de
  itens por abertura, aberturas até o primeiro lendário e disparos do pity.
- Busca e filtros por nome/item, fonte e raridade, e estatísticas ao vivo.
- Biblioteca de conjuntos com autosave no navegador e export/import em JSON
  próprio validado.
- Exemplo genérico "Tesouros de Aurel", com 3 tabelas.
- Verificação headless em `verify.py` (Playwright, 41 checks), conforme o README.
