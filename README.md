# APP-investimentos

App web de investimentos pessoais, em português, que funciona no celular e no computador.

## O que tem

- **Início**: patrimônio líquido com projeção de 12 meses, taxas do dia, resumo da carteira, comparador de R$ 10 mil, metas e palavra do dia. Botão de olho esconde os valores.
- **Tema claro e escuro**: botão no cabeçalho. No escuro, a página alterna faixas pretas, brancas e laranja.
- **Simulador**: compara poupança, CDB, LCI/LCA, Tesouro Selic, Tesouro IPCA+, ações, fundos imobiliários e bolsa americana, com o IR já descontado.
- **Minha carteira**: registre suas aplicações e veja quanto valem hoje e quanto sobraria se resgatasse, depois do IR.
- **Metas**: diga quanto quer juntar e até quando, e veja o aporte mensal necessário.
- **Taxas automáticas**: Selic, CDI e IPCA 12 meses da API do Banco Central (séries SGS 432, 4389 e 13522).
- **Aprender**: o que é cada investimento, impostos, liquidez, risco e um glossário.

Os dados da carteira e das metas ficam salvos só no aparelho (localStorage). Use "Backup" na aba Carteira para levar os dados para outro aparelho.

## Como publicar (GitHub Pages)

1. No repositório, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1 ou 2 minutos o app fica em `https://<seu-usuario>.github.io/APP-investimentos/`.
4. No celular, abra esse endereço e use "Adicionar à tela inicial" para instalar como app.

## Arquivos

- `index.html`: o app inteiro (HTML, CSS e JavaScript).
- `manifest.json`, `icon.svg`, `icons/`, `sw.js`: deixam o app instalável, com ícone próprio na tela de início, e abrindo sem internet.

Simulação educativa e simplificada, não é recomendação de investimento.
