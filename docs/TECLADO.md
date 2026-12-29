# Teste de teclado no Radar

O teste é na página inicial do AcessaBR, não nos portais avaliados.
Com Node.js 22.13 ou superior, execute `npm ci` e `npm run dev` na raiz do
projeto. Abra o endereço local em uma nova aba, sem nada depois de `#`.
Espere os cartões aparecerem. Não use o mouse.

Use `Tab` para avançar e `Shift + Tab` para voltar. A cada passo, confira
se dá para ver onde está o foco. Se uma etapa não puder ser testada com
os dados disponíveis, anote o motivo.

## Do início da página aos cartões

- [ ] Pressione `Tab`. O link **Ir para o conteúdo** aparece. Pressione
  `Enter` e depois `Tab`. O foco chega a **Explorar o radar**, sem passar
  pelos links do cabeçalho.
- [ ] Ative **Explorar o radar** com `Enter`. Use `Tab` até **Todos**.
  Avance pelos filtros **Com críticas**, **Sem achados** e **Indisponíveis**.
  Ative cada um com a barra de espaço. Só o filtro escolhido fica marcado,
  o foco permanece nele e a lista muda ou mostra que não há resultados.
- [ ] Volte a **Todos** com `Shift + Tab` e pressione `Enter`. Vá até
  **Buscar portal** e digite `zzzsemresultado`. A mensagem **Nenhum portal
  corresponde a este filtro** aparece e o foco continua no campo. Apague
  o texto. Os cartões voltam.
- [ ] Use `Tab` para chegar à seta de um cartão. Se houver mais de um,
  escolha o segundo para verificar depois se o foco volta ao cartão certo.
  Anote o nome do portal.

## Abrir e fechar o relatório

- [ ] Pressione `Enter`. O título do relatório corresponde ao portal
  escolhido e o foco está no botão **Fechar relatório**.
- [ ] Percorra a janela com `Tab` e `Shift + Tab`. Os controles da página
  atrás dela não devem receber foco. Se houver uma ocorrência, use `Enter`
  no título para expandir e recolher os detalhes.
- [ ] Com o foco em outro controle do relatório, pressione `Escape`.
  A janela fecha e o foco volta à seta do **mesmo cartão**.
- [ ] Sem navegar para outro cartão, pressione a barra de espaço para
  reabrir o relatório. Pressione `Enter` em **Fechar relatório**. Confirme
  que o foco volta à mesma seta também por esse caminho.

## Se algo não funcionar

Registre a etapa, as teclas usadas, onde esperava encontrar o foco e onde
ele ficou. Inclua a página, a data, o sistema, o navegador e, se usada, a
tecnologia assistiva. Não inclua dados pessoais. Mantenha esse relato
separado dos resultados automáticos, como orienta a
[metodologia de validação manual](METHODOLOGY.md#7-validação-manual).
