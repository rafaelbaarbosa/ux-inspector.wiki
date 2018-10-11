# Bem vindx à wiki do UX-Inspector!
O UX-Inspector é uma extensão do Google Chrome para fazer uma inspeção automática no código HTML de uma página Web. A inspeção é feita principalmente com base nos princípios de usabilidade de Nielsen, de forma que o relatório gerado é dividido de acordo com esses princípios, relatando alertas e/ou informações que podem ser relevantes para o usuário. Além disso, a ferramenta propõe o uso de atributos HTML customizados para melhorar a qualidade da análise feita. Os atributos propostos são:

![Atributos HTML propostos](https://user-images.githubusercontent.com/17559048/46809708-7b4ecf00-cd45-11e8-95c7-a2668a93f0b5.png)

A seguir será explicado como a extensão realiza essa inspeção e como usar os atributos propostos:

## Funcionalidades
O UX-Inspector analisa cada funcionalidade da página buscando pelo atributo `uxi-func`, de forma que todo o código dentro dos elementos com o atributo é inspecionado. Logo, a extensão espera que cada funcionalidade da página esteja envelopada por um elemento com o atributo HTML em questão.

Por exemplo:
```html
<section uxi-func="salvarDados">
  ...
</section>
```

## Princípios
### Ajuda e documentação
**Descrição:** manter ao alcance do usuário itens de auxílio para a compreensão de funcionalidades.

**Inspeção utilizando os atributos propostos:** A ferramenta busca os elementos HTML com que possuem o atributo `uxi-help`, os links que possuem o atributo `rel="help"`, e os considera como mensagens de ajuda. É esperado que o elemento com `uxi-help` possua instruções de auxílio para o usuário que utilizará a funcionalidade, ou que o link levará o usuário para uma página que o ajude a encontrar a informação necessária.

Por exemplo:
```html
<span uxi-help>Mensagem de ajuda!</span>

<a href="google.com" rel="help">saiba mais!</a>
```

**Inspeção utilizando HTML puro:** A ferramenta busca por elementos HTML que podem auxiliar o usuário no compreendimento da funcionalidade, ou por elementos que não estão sendo utilizados corretamente de forma que possa prejudicar esse entendimento da seguinte forma:
* Verifica a existência de algum elemento `nav` na funcionalidade, pois esse elemento deve ser usado para auxiliar na navegação do usuário;
* Busca por `inputs` sem `placeholder`, pois prejudica o entendimento do `input`;
* Busca por `inputs` sem `label`, pois prejudica o entendimento do `input`;
* Busca por imagens sem texto alternativo, pois prejudica a acessibilidade da funcionalidade.

### Encontrar e se recuperar de erros
**Descrição:** permitir que um usuário consiga perceber que cometeu um erro e que ele consiga repará-lo.

**Inspeção utilizando os atributos propostos:** A extensão busca por elementos que possuam uma mensagem de erro para o usuário caso ele comenta algum, e também busca por elementos que permitam que o usuário se recupere de algum erro cometido, por exemplo um botão de desfazer ação. É esperado que para a primeira busca os elementos possuam o atributo `uxi-error`, e para a segunda busca o atributo `uxi-undo-error`.

Por exemplo:
```html
<span uxi-error>Preencha todos os campos do cadastro antes de submeter o formulário.</span>

<button uxi-undo-error>Desfazer ação</button>
```

**Inspeção utilizando HTML puro:** Para esse princípio a ferramenta apenas realiza a inspeção de acordo com os atributos propostos.

### Visibilidade do estado do sistema
**Descrição:** informar ao usuário o status de sua posição dentro do sistema.

**Inspeção utilizando os atributos propostos:** A ferramenta apresenta a quantidade de elementos responsáveis pela visibilidade do estado do sistema, a quantidade de elementos responsáveis por apresentar _feedback_ ao usuário e, também, apresenta a quantidade de elementos de ação presentes na funcionalidade. Os elementos que representam a visibilidade de estado do sistema são identificados pelo atributo `uxi-state`. Já os elementos que apresentam _feedback_ são detectados pelo atributo `uxi-feedback`. Por fim, os elementos de ação são divididos em 4:
* Elemento para finalizar tarefa principal: reconhecido pelo atributo `uxi-finishing-action`;
* Elemento de ação primária: reconhecido pelo atributo `uxi-primary-action`;
* Elemento de cancelar ação: reconhecido pelo atributo `uxi-cancel-action`;
* Elemento que permite ao usuário realizar uma ação irreversível: `uxi-permanent-action`.

Por exemplo:
```html
<span uxi-state>Carregando...</span>

<span uxi-feedback>Formulário enviado!</span>

<button uxi-finishing-action>Finalizar cadastro</button>

<button uxi-primary-action>Finalizar primeira página do cadastro</button>

<button uxi-cancel-action>Cancelar</button>

<button uxi-permanent-action>Apagar conta</button>
```

**Inspeção utilizando HTML puro:** A ferramenta busca pelo elemento `title` na página, pois apresentar um título na aba da página em questão é importante para informar ao usuário em que posição do sistema ele está.

### Prevenção de erros
**Descrição:** evitar que o usuário cometa algum erro, seja ele por um deslize ou por um engano ao não entender corretamente alguma funcionalidade.

**Inspeção utilizando os atributos propostos:** A ferramenta conta os elementos HTML com que possuem o atributo `uxi-alert`. É esperado que o elemento com esse atributo possua uma mensagem de alerta para o usuário, para tentar evitar que um erro seja cometido ao utilizar a funcionalidade.

Por exemplo:
```html
<span uxi-alert>Cuidado! Essa ação é irreversível!</span>
```

**Inspeção utilizando HTML puro:** A ferramenta busca situações em que, se o HTML for usado de forma correta, erros podem ser evitados. As situações que a extensão busca são:
* `Inputs` sem o atributo `type` com um valor atribuído, pois nesse caso não seria possível evitar que o usuário preencha um `input` com um valor indesejado, por exemplo, preencher um campo "Data" com um texto.
* Formulários que não possuem um elemento com o atributo `type="submit"`, pois nesse caso não seria possível para o usuário enviar o formulário preenchido.
* Formulários que possuem nenhum `input` com o atributo `required`, pois nesse caso seria possível enviar um formulário sem nenhum campo preenchido.

### Flexibilidade e eficiência do uso
**Descrição:** permitir que usuários leigos consigam executar uma ação com eficiência e que usuários com um maior conhecimento do sistema consigam utilizá-lo de forma mais eficiente e ágil.

**Inspeção utilizando os atributos propostos:** A ferramenta procura ver quais são os possíveis caminhos para que o usuário possa realizar a ação principal da funcionalidade, e quantos passos são necessários para finalizar cada um deles. Para fazer esses cálculos a extensão se baseia na busca pelos elementos que possuem o atributo `uxi-path`. Para calcular quantos caminhos a funcionalidade tem, a ferramenta analisa o valor atribuído ao atributo, sendo que cada caminho pode ser representado por um número e cada elemento pode fazer parte de mais de um caminho. E para calcular quantos passos são necessários para se finalizar cada caminho a extensão conta quantos elementos de cada caminho estão presentes na funcionalidade. Dessa forma, cada elemento que possui o atributo `uxi-path` faz parte de um, ou mais, caminhos e representa um passo deles.

Por exemplo:
```html
<section uxi-func="cadastro">
  ...
  <button uxi-primary-action uxi-path="1">Realizar passo número 1</button>
  ...
  <button uxi-primary-action uxi-path="2">Realizar passo número 1</button>
  ...
  <button uxi-finishing-action uxi-path="1, 2">Finalizar ação</button>
</section>
```
Essa funcionalidade possui 2 caminhos de 2 passos para ser finalizada.

**Inspeção utilizando HTML puro:** Para esse princípio a ferramenta apenas realiza a inspeção de acordo com os atributos propostos.

### Consistência e padronização | Liberdade de controle fácil para o usuário
**Descrição consistência e padronização:** manter a consistência visual e de interação e seguir os mesmos padrões em diferentes contextos.

**Descrição liberdade de controle fácil para o usuário:** permitir que o usuário possa desfazer ou refazer alguma ação dentro do sistema, sem nunca impedir que ele execute uma tarefa que ele deseje.

**Inspeção utilizando os atributos propostos:** Para a inspeção desses princípios não foram propostos novos atributos HTML.

**Inspeção utilizando HTML puro:** A ferramenta busca por elementos HTML usados corretamente que influenciam na qualidade da funcionalidade de acordo com esses dois princípios da seguinte maneira:
* Busca por elementos interativos `(audio, img, input, menu, object, video, a, button, details, embed, iframe, label, select, textarea)` que não estão utilizando o atributo `tabindex`, ele indica em que posição sequencial do teclado, feita pela tecla `Tab`, o elemento está, e, além disso, se ele pode (ou não) receber esse foco de entrada. Elementos interativos devem utilizar esse atributo para não prejudicar a acessibilidade da funcionalidade.
* Busca por links quebrados, ou seja, que levam para uma página que não existe, pois nesse caso a interação e a liberdade do usuário na funcionalidade é prejudicada.
