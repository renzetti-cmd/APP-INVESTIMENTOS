# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Público principal (confirmado pelo dono): brasileiros iniciantes em investimentos, que precisam de explicações simples.

O app funciona no celular e no computador e pode ser instalado na tela de início.

## Product Purpose

App de investimentos pessoais em português. A tarefa mais importante (confirmada pelo dono) é **acompanhar a carteira**: abrir e ver logo quanto se tem hoje e quanto sobraria depois do imposto.

Simulador, metas, taxas do dia e a seção Aprender existem hoje como apoio a essa tarefa.

## Operating Context

- A pessoa registra à mão o que já aplicou. O app não se conecta a bancos nem corretoras.
- Renda fixa: o valor de hoje é estimado com o CDI, a inflação e a poupança de cada mês (Banco Central). A pessoa pode informar o saldo bruto que o banco mostra, e a conta segue a partir dele.
- Vencimento e banco são opcionais. Depois do vencimento, a estimativa para na data, e a aplicação continua no total até a pessoa registrar o resgate. O app não supõe renovação.
- Limite do FGC (R$ 250 mil por pessoa em cada instituição ou grupo, conferido em dezembro de 2026): o app soma, antes do imposto, só poupança, CDB, RDB, LCI e LCA com o banco preenchido. Bancos do mesmo grupo com nomes diferentes não são reconhecidos.
- Mês a mês: o ganho do mês não conta depósitos nem resgates. Meses sem preço guardado aparecem sem registro, nunca com valor inventado. Dividendos são anotados à parte, pelo valor que caiu na conta.
- Ao salvar um lançamento parecido com outro (só poupança, CDB, RDB, LCI e LCA), o app pergunta se é o mesmo banco e se é a mesma aplicação. A pessoa decide: juntar em um cartão, manter separado ou tirar o que foi lançado em dobro. Nada é unido sozinho, e cada depósito mantém data e imposto próprios.
- Ações, fundos imobiliários e exterior: a pessoa informa o valor atual que aparece na corretora.
- Selic, CDI e IPCA 12 meses vêm da API do Banco Central (séries SGS 432, 4389 e 13522). Os índices de cada mês, desde 1995, ficam dentro do app (séries 12, 433, 25 e 195), e os meses novos são buscados e guardados no aparelho.

## Capabilities and Constraints

Como o app é hoje (observado no código):

- Slogan, usado na tela de abertura: “Quanto seu dinheiro vale de verdade.” Frase das boas-vindas na Início: “Cada real guardado te deixa mais perto dos seus planos.”
- Cinco seções: Início, Simulador, Carteira, Metas e Aprender.
- Arquivo único `index.html` com HTML, CSS e JavaScript, sem etapa de build. O README orienta a publicação no GitHub Pages.
- Dados da carteira e das metas salvos só no aparelho (localStorage), com backup manual por copiar e colar.
- Abre sem internet (`sw.js`). A versão do cache deve mudar a cada atualização do app.
- Temas claro e escuro, e botão para esconder os valores.
- As estimativas de renda fixa usam os índices mensais, já consideram o IOF dos primeiros 30 dias e não consideram taxas do banco.

O dono não marcou como regra fixa: dados só no aparelho, publicação gratuita e simples, e funcionamento sem internet. São características atuais; confirme antes de mudar qualquer uma delas.

## Brand Commitments

- Cores preto, branco e laranja: identidade do app, devem ser mantidas (confirmado pelo dono).
- Nome: "Rendivo" (escolhido pelo dono em 23/12/2026). O repositório e o endereço continuam como APP-INVESTIMENTOS.
- Ícone próprio em `icon.svg` e `icons/`.

## Evidence on Hand

- Taxas reais do Banco Central.
- Não há no projeto depoimentos, número de usuários, prêmios nem parcerias. Não inventar.
- Aviso existente no README: "Simulação educativa e simplificada, não é recomendação de investimento."

## Product Principles

1. A carteira vem primeiro: quanto tenho hoje e quanto sobra depois do imposto.
2. Escrever para quem está começando: explicar os termos em linguagem simples.
3. Deixar claro o que é estimativa e o que é valor informado pela pessoa.
