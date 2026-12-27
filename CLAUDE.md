# Rendivo: regras do projeto

Leia também `PRODUCT.md` (público, propósito, marca e princípios) e `README.md` (funções do app). Eles são a fonte da verdade sobre o produto.

## Com quem você fala

O dono é o Diego. Ele não é programador: explique em português, em linguagem simples, o que mudou e como conferir. Antes de uma mudança grande, diga em poucas linhas o que pretende fazer.

## Como o app é feito

- App web em um arquivo só: `index.html` (HTML, CSS e JavaScript), sem etapa de build. Não troque essa estrutura sem combinar antes.
- `sw.js` faz o app abrir sem internet. Mude a versão em `CACHE` a cada atualização que for publicada.
- `manifest.json`, `icon.svg` e `icons/` deixam o app instalável.
- O endereço e o repositório continuam como APP-INVESTIMENTOS.

## Cuidados

- **Dados das pessoas:** carteira, metas e login ficam só no aparelho (localStorage, com chaves que começam por `appinv.`). Nunca renomeie as chaves nem mude o formato sem converter os dados antigos, porque isso apagaria a carteira de quem já usa.
- **Contas de imposto e rendimento:** ao mudar um cálculo, confira com um exemplo em reais e mostre a conta. Confirme regras de imposto em fonte oficial.
- **Aviso:** mantenha "Simulação educativa e simplificada, não é recomendação de investimento."
- **Senhas e chaves:** nunca grave no código.

## Jeito de trabalhar

- Teste no tamanho de celular (393 x 852) e no computador, nos temas claro e escuro.
- Trabalhe em etapas pequenas, para o Diego acompanhar pela prévia.
- Não envie ao GitHub sem o Diego pedir. A branch `main` é a que publica o app.
- Quando uma decisão mudar o produto, atualize `PRODUCT.md` ou `README.md`.

## Equipe de agentes

O Diego quer ação e rapidez: pouco raciocínio, poucos passos. O coordenador é a sessão principal: planeja em poucas linhas, chama os agentes de `.claude/agents/`, mostra a prévia e publica.

Um passa o serviço para o outro, em sequência, com um `Recado:` curto:

**Executor** (faz, e é o único que edita) → **Revisor** (confere código e contas) → **Testador** (testa na tela)

- **Pequeno** (texto, cor, um botão, correção simples): só o coordenador, sem agentes.
- **Médio** (uma tela ou função): executor e testador.
- **Grande, ou que mexe com dinheiro ou dados salvos:** os três, em sequência. O `auditor-final` só entra aqui, antes de publicar.
- Se houver erro, o executor corrige uma vez e só esse ponto é conferido de novo.
- O Diego vê na prévia e aprova uma vez. O coordenador sobe a versão do `CACHE`, publica e confere o site no ar.

O painel que mostra os agentes trabalhando ao lado do celular abre com `node .claude/painel.mjs`, em http://localhost:5650 (só no computador do Diego).
