# Bem vindx à wiki do UX-Inspector!
O UX-Inspector é uma extensão do Google Chrome para fazer uma inspeção automática no código HTML de uma página Web. A inspeção é feita principalmente com base nos princípios de usabilidade de Nielsen, de certa forma que o relatório gerado é dividido de acordo com esses princípios, relatando alertas e/ou informações que podem ser relevantes para o usuário. Além disso, a ferramenta propõe o uso de atributos HTML customizados para melhorar a qualidade da análise feita. A seguir será explicado como a extensão realiza essa inspeção e como usar os atributos propostos:

## Funcionalidades
O UX-Inspector analisa cada funcionalidade da página buscando pelo atributo `uxi-func`, ou seja, são inspecionados todo o código dentro dos elementos com o atributo. Então, a extensão espera que cada funcionalidade da página esteja envelopada por um elemento com o atributo HTML em questão. Por exemplo: `uxi-func="salvarDados"`.

## Princípios
### Ajuda e documentação
Para realizar a inspeção de acordo com esse princípio, a ferramenta conta os elementos HTML com que possuem o atributo `uxi-help`. É esperado que o elemento com esse atributo possua uma mensagem de ajuda para o usuário que utilizará a funcionalidade.

### Encontrar e se recuperar de erros
Para esse princípio, a extensão busca por elementos que possuam uma mensagem de erro para o usuário caso ele comenta algum, e também busca por elementos que permitam que o usuário se recupere de algum erro cometido, por exemplo um botão de desfazer ação. É esperado que para a primeira busca os elementos possuam o atributo `uxi-error`, e para a segunda busca o atributo `uxi-undo-error`.

### Visibilidade do estado do sistema
Para a inspeção desse princípio, a ferramenta apresenta a quantidade de elementos responsáveis pela visibilidade do estado do sistema, a quantidade de elementos responsáveis por apresentar _feedback_ ao usuário e, também, apresenta a quantidade de elementos de ação presentes na funcionalidade. Os elementos que representam a visibilidade de estado do sistema são identificados pelo atributo `uxi-state`. Já os elementos que apresentam _feedback_ são detectados pelo atributo `uxi-feedback`. Por fim, os elementos de ação são divididos em 4:
* Elemento para finalizar tarefa principal: reconhecido pelo atributo `uxi-finishing-action`;
* Elemento de ação primária: reconhecido pelo atributo `uxi-primary-action`;
* Elemento de cancelar ação: reconhecido pelo atributo `uxi-cancel-action`;
* Elemento que permite ao usuário realizar uma ação irreversível: `uxi-permanent-action`.

### Prevenção de erros
Para realizar a inspeção de acordo com esse princípio, a ferramenta conta os elementos HTML com que possuem o atributo `uxi-alert`. É esperado que o elemento com esse atributo possua uma mensagem de alerta para o usuário, para tentar evitar que um erro seja cometido ao utilizar a funcionalidade.

### Flexibilidade e eficiência do uso
Para realizar a inspeção de acordo com esse princípio, a ferramenta procura ver quais são os possíveis caminhos para que o usuário possa realizar a ação principal da funcionalidade, e quantos passos são necessários para finalizar cada um deles. Para fazer esses cálculos a extensão se baseia na busca pelos elementos que possuem o atributo `uxi-path`. Para calcular quantos caminhos a funcionalidade tem, a ferramenta analisa o valor atribuído ao atributo, sendo que cada caminho pode ser representado por um número e cada elemento pode fazer parte de mais de um caminho. Por exemplo: `<button uxi-path="1"></button>` esse botão faz parte do caminho 1, ou `<button uxi-path="1, 2"></button>` esse botão faz parte do caminho 1 e 2. E para calcular quantos passos são necessários para se finalizar cada caminho a extensão conta quantos elementos de cada caminho estão presentes na funcionalidade. Dessa forma, cada elemento que possui o atributo `uxi-path` faz parte de um, ou mais, caminhos e representa um passo deles.

### Consistência e padronização | Liberdade de controle fácil para o usuário
Para a inspeção desses princípios não foi necessário propor novos atributos HTML.
