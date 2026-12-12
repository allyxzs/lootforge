# 🎁 LootForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/lootforge/actions/workflows/ci.yml/badge.svg)

**Editor de tabelas de loot/drop para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça que faltava na família Forge — o ItemForge define os itens e o BossForge define os chefes, e o LootForge define **o que cai, com que probabilidade de verdade**: pesos, raridades coloridas, drops garantidos, **sistema de pity** e um **simulador Monte Carlo** para conferir se a distribuição real bate com a que você desenhou.

👉 **Use agora:** https://allyxzs.github.io/lootforge/

![Demo](assets/demo.gif)

## ✨ O que ele faz

- **Tabelas de loot completas** — criar, editar, duplicar e excluir tabelas por fonte (👾 inimigo, 🧰 baú, 🐉 boss, 🎉 evento), cada uma com entradas: item, **raridade** (comum, incomum, raro, épico, lendário — cada uma com sua cor), ícone pixel 16×16 desenhado por código (12 ícones distintos), peso ou chance, quantidade mín–máx e **chance % calculada ao vivo**.
- **Dois modos de rolagem** — **ponderado**: cada rolagem sorteia exatamente 1 item, com chance = peso ÷ peso total; **independente**: cada entrada rola a própria chance % (pode cair tudo, ou nada). E você configura quantas **rolagens por abertura** a tabela faz.
- **Drops garantidos** — marque uma entrada como garantida e ela sempre cai, fora da rolagem (o baú do exemplo sempre entrega moedas).
- **Sistema de pity opcional** — a cada X rolagens sem item da raridade mínima configurada, a próxima rolagem é **garantida** nessa raridade ou melhor. O contador fica visível ao abrir baús e na simulação.
- **🧰 Abrir 1 baú** — rola a tabela na hora e os itens caem animados, com a cor da raridade. Diversão imediata e teste rápido da sensação do drop.
- **📈 Simulador Monte Carlo com seed determinística** — rode 100, 1.000 ou 10.000 aberturas e compare **observado vs esperado** por item (gráfico de barras + tabela), média de itens por abertura, aberturas até o primeiro lendário (mín/média/máx) e quantas vezes o pity disparou. Mesma seed = mesmo resultado, sempre.
- **Busca e filtros** por nome/item, fonte e raridade contida; **estatísticas** ao vivo (tabela mais generosa em itens/abertura, item mais raro).
- **Biblioteca de conjuntos + autosave** no navegador, e **export/import JSON** próprio com validação (JSON de outro app é recusado com mensagem clara).
- **Exemplo pronto “Tesouros de Aurel”** — 3 tabelas: Slime Verde (ponderado 60/30/9/1), Baú Comum (independente, com moedas garantidas) e Dragão de Aurel (boss, 3 rolagens, pity de 10 garantindo raro+).

## 📸 Capturas

![Editor](assets/print-editor.png)

![Simulação Monte Carlo](assets/print-simulacao.png)

![Abrindo o baú do boss](assets/print-bau.png)

## 🚀 Como usar

1. Abra https://allyxzs.github.io/lootforge/ (ou baixe o `index.html` e abra no navegador — é um arquivo só).
2. Selecione uma tabela na lista ou crie uma nova; ajuste fonte, modo de rolagem e rolagens por abertura.
3. Edite as entradas e veja a **chance %** mudar ao vivo. Marque **garantido** no que sempre deve cair.
4. Se quiser, ligue o **pity**: limite de rolagens e raridade mínima garantida.
5. Clique em **🎁 Abrir!** para sentir o drop, e rode o **Monte Carlo** para validar a distribuição com números.
6. Exporte o JSON para guardar/compartilhar seu conjunto de tabelas.

## 🧮 Como a chance é calculada

- **Ponderado:** `chance = peso da entrada ÷ soma dos pesos roláveis`. Pesos 60/30/9/1 viram 60%/30%/9%/1% — sem precisar somar 100.
- **Independente:** a chance % que você digita é a chance de cada entrada cair em cada rolagem.
- **Garantidos** ficam fora da rolagem e caem 1 vez por abertura.
- **Pity:** se passarem `limite − 1` rolagens sem item da raridade mínima, a rolagem seguinte sorteia só entre as entradas dessa raridade ou melhor (respeitando os pesos/chances entre elas) e o contador zera quando um item assim cai.
- **Esperado na simulação** é calculado sem o pity — por isso, com pity ligado, os raros observados ficam um pouco acima do esperado. É o pity fazendo o trabalho dele.

## ⚠️ Limites honestos

- O JSON exportado é **formato próprio do LootForge** (`{app:"lootforge", version, name, tables}`) — não é formato do Godot, Unity ou RPG Maker; para usar no seu jogo, você lê esse JSON e implementa a rolagem (as regras estão documentadas acima).
- Os dados vivem só no **localStorage daquele navegador** — limpar os dados do site apaga os conjuntos; exporte o JSON para backup.
- A simulação é **estatística**: 10.000 aberturas chegam perto do esperado, mas nenhum número de simulações é garantia do que um jogador específico vai dropar.
- Os ícones são **desenhos 16×16 feitos por código**, não sprites originais.
- O exemplo “Tesouros de Aurel” é **genérico, não é cânone** de nenhum jogo.

## 🛠️ Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências. Verificação headless com Playwright (41 checks: chances conferidas à mão, Monte Carlo de 10.000 dentro de 2 p.p. do esperado nos dois modos, pity garantindo exatamente no limite, garantido caindo 200/200, CRUD, import/export com rejeições, autosave e layout a 390px):

```bash
python verify.py   # requer Playwright + Chromium headless
```
