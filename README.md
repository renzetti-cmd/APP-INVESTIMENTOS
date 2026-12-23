# Rendivo

App web de investimentos pessoais, em português, que funciona no celular e no computador.

## O que tem

- **Abertura**: tela laranja com o nome do app e a entrada, com ou sem login e senha. O login vale só no aparelho: não há servidor, a senha não pode ser recuperada e os dados não são criptografados. Serve para afastar curiosos, não substitui o bloqueio do celular.
- **Início**: boas-vindas e quanto você teria se resgatasse hoje, depois do imposto, com o valor antes do imposto, a projeção de 12 meses, suas aplicações e metas, as taxas usadas nas contas, três exemplos para R$ 10 mil e a palavra do dia. O botão de olho esconde os valores e percentuais da sua carteira e metas. Os termos sublinhados abrem uma explicação.
- **Tema claro e escuro**: botão no cabeçalho. No escuro, a página fica preta, com cartões brancos e detalhes em laranja.
- **Simulador**: compara poupança, CDB, LCI/LCA, Tesouro Selic, Tesouro IPCA+, ações, fundos imobiliários e bolsa americana, com o IR já descontado, e mostra quanto é dinheiro seu e quanto é rendimento. Passe o dedo ou o mouse no gráfico para ver cada mês. As taxas digitadas ali são só para teste e não mudam a carteira.
- **Minha carteira**: registre suas aplicações e veja quanto valem hoje e quanto sobraria se resgatasse, depois do IR. Os gráficos em círculo mostram quanto você aplicou, quanto rendeu, quanto vai de imposto e quanto cada tipo pesa. Ações, fundos imobiliários e exterior podem ser lançados por quantidade e preço: o app multiplica, soma novas compras, calcula o preço médio e mostra uma tabela papel por papel.
- **Metas**: diga quanto quer juntar e até quando, e veja quanto guardar por mês. Um círculo mostra quanto falta em cada meta. O botão “Lançar valor” registra o que você guardou ou retirou, com histórico.
- **Taxas automáticas**: Selic, CDI e IPCA 12 meses da API do Banco Central (séries SGS 432, 4389 e 13522).
- **Aprender**: 14 aulas, 4 de base e 10 sobre cada investimento, com exemplo em reais, imposto, erros comuns, passo a passo e uma pergunta no final. Tem também uma tabela comparativa e um glossário. As regras de imposto foram conferidas em dezembro de 2026, incluindo os 5% sobre LCI e LCA emitidas a partir de 2027 (Lei 15.588/2026).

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
