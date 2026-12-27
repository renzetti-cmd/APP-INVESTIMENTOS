# Rendivo

App web de investimentos pessoais, em português, que funciona no celular e no computador.

## O que tem

- **Abertura**: tela clara com o R do Rendivo em camadas, que se move com o toque, e a entrada, com ou sem login e senha. O login vale só no aparelho: não há servidor, a senha não pode ser recuperada (dá para guardar uma dica) e os dados não são criptografados. Serve para afastar curiosos, não substitui o bloqueio do celular.
- **Início**: boas-vindas e o saldo já sem o imposto, com o valor antes do imposto, a projeção de 12 meses, suas aplicações e metas. No fim da página, blocos que abrem com um toque mostram quanto vira guardar de R$ 100 a R$ 3.000 por mês em um CDB por 5, 10 ou 15 anos (a malha é o total e cresce com ele; a linha branca é o que foi guardado e a verde, o que rendeu), as taxas usadas nas contas, três exemplos para R$ 10 mil e a palavra do dia. O botão de olho esconde os valores e percentuais da sua carteira e metas. Os termos sublinhados abrem uma explicação.
- **Tema claro e escuro**: botão no cabeçalho. No claro, tudo é claro, com no máximo um bloco preto com degradê laranja por tela. No escuro, a página e os cartões ficam escuros, com detalhes em laranja.
- **Simulador**: compara poupança, CDB, LCI/LCA, Tesouro Selic, Tesouro IPCA+, ações, fundos imobiliários e bolsa americana, com o IR já descontado, e mostra quanto é dinheiro seu e quanto é rendimento. O gráfico compara até três investimentos lado a lado, em colunas: passe o dedo ou o mouse para ver cada momento. No cenário pessimista, bolsa e fundos caem forte no último ano. As taxas digitadas ali são só para teste e não mudam a carteira. Cada aporte paga imposto pelo tempo que ele ficou investido, e o resultado também aparece em poder de compra de hoje. O botão “Transformar em meta” leva os números, inclusive o rendimento, para a aba Metas.
- **Minha carteira**: registre suas aplicações e veja quanto valem hoje e quanto sobraria se resgatasse, depois do IR. Os gráficos em círculo mostram quanto você aplicou, quanto rendeu, quanto vai de imposto e quanto cada tipo pesa. Ações, fundos imobiliários e exterior podem ser lançados por quantidade e preço: o app multiplica, soma novas compras, calcula o preço médio e mostra uma tabela papel por papel. A partir de dois papéis do mesmo tipo, eles ficam em um cartão só, que abre em linhas curtas; com dez ou mais, dá para procurar pelo nome. “Vender” e “Resgatar” registram a saída, inclusive parcial, e guardam o resultado no histórico. “Atualizar preços” muda todos os preços de uma vez. O imposto de ações considera a isenção para vendas de até R$ 20 mil no mês; o prejuízo de umas desconta do lucro das outras. Na renda fixa, a conta usa o CDI, a inflação e a poupança de cada mês, com o IOF dos primeiros 30 dias. Se o banco mostrar outro número, “Valor do banco” acerta o saldo, e a conta segue dali. Você também pode informar o vencimento e o banco: a Início avisa a partir de 30 dias antes, a conta para na data do vencimento e a Carteira avisa quando o total em um banco passa do limite do FGC, de R$ 250 mil. Se a aplicação foi renovada, registre o resgate e adicione de novo. Se dois lançamentos parecem do mesmo banco ou da mesma aplicação, o app pergunta, e você decide se quer juntar. “Mês a mês” mostra o valor no fim de cada mês, até 12 meses, e o ganho do mês atual, sem contar dinheiro novo como ganho. A renda fixa é calculada para trás; os preços de ações e fundos são guardados a partir do primeiro uso desta versão. Em “Dividendos e rendimentos” você anota o que caiu na conta, sem mudar o saldo nem o ganho.
- **Metas**: diga quanto quer juntar e até quando, e veja quanto guardar por mês. Um círculo mostra quanto falta em cada meta. O botão “Lançar valor” registra o que você guardou ou retirou, com histórico. O valor guardado cresce com o rendimento informado na meta. A meta mostra quanto já foi guardado no mês e quanto falta. Ao criar ou editar, o resultado aparece enquanto você digita, e dá para testar o contrário: quanto consegue guardar por mês e quando chega lá.
- **Taxas automáticas**: Selic, CDI e IPCA 12 meses da API do Banco Central (séries SGS 432, 4389 e 13522). Os índices de cada mês desde 1995 ficam no app (séries 12, 433, 25 e 195), e os meses novos são buscados sozinhos.
- **Aprender**: 20 aulas em 6 etapas, do primeiro passo até os investimentos de maior risco, divididas em passos curtos. Cada investimento mostra ganhos, o que pode dar errado, quem garante, como começar, exemplo em reais, uma pergunta no final e a fonte oficial. Tem atalhos por necessidade, uma escala de risco do Rendivo, um teste para reconhecer golpes, uma tabela comparativa e um glossário. As regras de imposto foram conferidas em dezembro de 2026, incluindo os 5% sobre LCI e LCA emitidas a partir de 2027 (Lei 15.588/2026).

Os dados da carteira e das metas ficam salvos só no aparelho (localStorage). Em "Seus dados", na aba Carteira, você baixa uma cópia e pode trazê-la de volta neste ou em outro aparelho. O app lembra de guardar uma cópia nova a cada 30 dias.

## Como publicar (GitHub Pages)

1. No repositório, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1 ou 2 minutos o app fica em `https://<seu-usuario>.github.io/APP-investimentos/`.
4. No celular, abra esse endereço e use "Adicionar à tela inicial" para instalar como app.

## Arquivos

- `index.html`: o app inteiro (HTML, CSS e JavaScript).
- `manifest.json`, `icon.svg`, `icons/`, `sw.js`: deixam o app instalável, com ícone próprio na tela de início, e abrindo sem internet.

Simulação educativa e simplificada, não é recomendação de investimento.
