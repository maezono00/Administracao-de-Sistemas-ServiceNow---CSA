# Lab 1

Para fazer uma filtragem é necessário preencher os campos: Field > Operator > Value

## Lab 1.3.1

Na barra de exibição das tabelas, é exibido todo os caminhos e filtros usados, isso se chama `Bread Crumbs`.
> Por exemplo: `All > Assignment Group > Active = true`.

Para fazer a exibição em lista dos itens de uma categoria, acrescente `.list`
> Por exemplo: `Incidents.list`

Para ir direto para o formulário dessa cartegoria, acrescente `.do`
> Por exemplo: `Incidents.do`

## Lab 1.3.2
Na página home do ServiceNow, é possível ver as tarefas que ninguém atendeu ainda, isso se chama `Unassigned Tasks`. Isso quer dizer que alguém precisa resolver essa tarefa.
> Caso o usuário queira assumir a tarefa pra si, é possível navegar dentro das ``Unassigned Tasks``, selecionar a tarefa deseja e dentro da página da tarefa (mais especificamente em `Record Information`) haverá o botão `Assign to me`.

Dentro da página da task, tem um botão chamado `Agent Assist` ele tem como função verificar se o problema entregue já teve alguma solução antes, tendo uma solução, é possível Anexar (`Attach`) o passo a passo da solução e enviar pro cliente.<br>

Assim que a task estiver resolvida, pressionar o botão `Resolve` (que está na página da task), escrever os comentários necessários e, por fim, pressionar `Resolve`.

## Lab 1.3.3
Na plataforma a central do funcionário se chama `Employee Center`, ela fica dentro do `All > Self-Service > Employee Center`. Uma das coisas que o usuário consegue fazer no `Employee Center` é consultar as requisições feitas.
> Por exemplo: Para consultar os chamados feitos para o setor de TI, é preciso clicar no botão `Technology Services` e, ao carregar a página, clicar no botão `My Requests` (localizado no canto superior direito).

Uma das observações feitas no exercício é que o `Fred Luddy` consegue enxergar mensagens que seriam destianadas apenas para a equipe interna, acontece que isso só foi possível porque ele possui a role `itil` (por participar de grupos de Management).


# Lab 2

## Lab 2.1.1
|Tarefa|Localização|Aplicar alteração|
|:---:|:---:|:---:|
|Alterar Logo<br>(versão Xanadu)|`All > My Company`|Pressionar `Update`|
|Alternar nome da empresa|`Companies` e buscar `Your name here`|Pressionar `Update`|
|Alterar o nome na label do navegador|`All > System Properties > System` e procurar por `Browser tab title`|Pressionar `Save`|

---

- Para alterar a logo na versão `Xanadu` é preciso ir em `All > My Company`, fazer as alterações desejadas e pressionar `Update` para aplicar as alterações.<br>
- Para alterar o nome da empresa na instância, basta ir em `Companies` e buscar `Your name here`, abrir as propriedades, alterar o nome e pressionar `Update`.<br>
- Para atualizar a label que fica na aba do navegador, vá em `All > System Properties > System` e, na janela `System`, buscar por `Browser tab title`,  fazer as alterações desejadas e pressionar `Save` para que as alterações sejam aplicadas.
    > É possível exibir o `System Properties` em formato de lista, basta buscar `sys_properties.list`.

## Módulo 2 Knowldge Check
|Pergunta|Resposta|
|:---:|:---:|
|Ambiente antes de qualquer configuração ou customização|Baseline Implementation|
|Aonde ativar features ou aplicações específicas|`Plugins`, `ServiceNow Store` e `Request from ServiceNow`|
|Propósito do PDI (Personal Developer Instance)|Uma instância de testes independente onde desenvolvedores e usuários em geral podem instalar, configurar, desenvolver e aprender|
|Uso apropriado do Application Scope Picker|Edição e Adaptação do layout de formulário|

# Lab 3
Uma `list` é onde são exibidos os `records` (chamados), geralmente em formato de tabela.
> Cada `linha` representa um `record` e cada `coluna` representa os atributos do `record`.
## Lab 3.1.1
### Adicionando colunas em uma tabela
Em `System Definition > Tables` ficam localizadas todas as tabelas da Instância. Para criar uma nova `coluna` na tabela desejada, é preciso definir alguns parâmetros:
|Parâmetro|Uso|
|:---:|:---:|
|Table|Tabela onde será adicionado a coluna nova|
|Type|Tipo de variável da coluna|
|Label|Nome da coluna|
|Name|Nome da coluna no banco de dados (É definido automaticamente com base no `Label`)|
|Default Value|Qual o valor padrão no `Type`|

### Adicionando uma View configurada
Dentro de `Self-Service > Service Desk > Incident > All` é possível ver todos os chamados disponíveis, porém, no `Menu Hambúrguer > View` é possível ter algumas filtragens pré configuradas (as `Views`), para adicionar uma nova `View`, dentro da tabela (em qualquer coluna) passar o mouse onde terão os três pontinhos, nele, ir em `Configure > List Layout`.<br>
Em `List collector` é possível selecionar as colunas que serão exibidas na `View` selecionada, em `List View` é possível selecionar uma `View` dentro do campo `View name`.
> Caso seja necessário adicionar uma `View`, clicar em `New...` dentro do campo `View name`.

É possível que uma coluna tenha mais de um sub-item (Como por exemplo a coluna `Configuration item`, dentro dessa coluna há outras colunas disponíveis). É possível ver os sub-itens através do `dot walking` (Tem como legenda `Expand selected reference list`). Um indicador visual que a coluna tem mais de um sub-item é a cor do junto de um `[+]`.<br>
Para inserir ou remover um item durante o painel de edição da `View`, basta dar duplo clique ou fazer a navegação dos botões `<` e `>`. É possível também alterar a ordem que as colunas são exibidas.<br>
Após toda a configuração, a nova `View` está disponível no `Menu Hambúrguer` em `View > **Insira nome da View desejada**`.

### Configurando um Application Menu
Em `All > System Definiton > Application Menu` é possível ver todas as funções disponíveis para o `All`. Para adicionar um novo Menu, basta pressionar o botão `New` e inserir os parâmetros desejados, sendo eles:

|Parâmetro|Descrição|
|:---:|:---:|
|Title|Título do menu|
|Roles|Cargos que poderão acessar esse menu<br>*(Por exemplo: se o usuário possui o cargo `itil` e o item pede o cargo `itil`, o usuário em questão poderá usar esse menu.)*|
|Category|Geralmente estará em `Custom Applications`|
|Hint|Uma dica do que se trata o `Application Menu` que está sendo criado|

> Após a criação desse `Application Menu` é importante que seja salvo (clicando com o botão direito e pressionar `Save`) e, após isso, criar um `Módulo`, é como se o `Aplication Menu` fosse um item da lista de funções, já o `Módulo` é a `View` configurada.

Durante a criação do `Módulo` alguns itens devem ser editados, são eles:

|Item|Descrição|
|:---:|:---:|
|Title|Título do Módulo|
|Application Menu|Em qual item do menu esse módulo vai estar presente|
|Order|Posição que o item vai ocupar no menu (quanto mais baixo, mais próximo do início; quanto mais alto, mais no final da lista)|
|Hint|Dica/Descrição do que se trata o Módulo|

Dentro do menu `Módulo`, há duas abas, `Visibility` e `Link Type`.
|Aba|Descrição|
|:---:|:---:|
|Visibility|Opções de visibilidade do módulo|
|Link Type|Como que esse módulo vai se comportar, de onde os parâmetros serão puxados e quais serão puxados.|

Após a criação do `Módulo`, basta pressionar `Submit`.

## Lab 3.2.1
### Adicionar campos em um formulário
> Para essa tarefa, é importante que a `View` esteja em `Default view`!!!

Em `All > Incident > Open` será exibido uma tabela de chamados abertos, para acessar o `Form Builder` é preciso clicar em `New` e, nesse formulário de um novo chamado, clicar com botão direito no cabeçalho e clicar em `Form Builder`.

> O `Form Builder` será aberto em uma aba separada!

Após feitas as alterações desejadas, basta clicar em `Save` e recarregar a página para que as alterações do formulário sejam aplicadas.

## Lab 3.3.1
### Adicionar uma categoria e um valor de referência no formulário
Novamente em `All > Incident > Open`, é preciso abrir um novo formulário em `New`, dentro desse formulário (tanto em Categoria ou Subcategoria) clicar com o botão direito em cima da palavra `Category` ou `Sub-category` e clicar em `Configure Choices`. Dentro de `Configure Choices` são exibidas as categorias já disponíveis, mas, dentro da página, está disponível o campo `Enter New Item`, dentro dele basta escrever a categoria desejada e pressionar `Add`.

> **Importante!!**<br>Caso esteja sendo adicionada uma `Sub-category`, é preciso que a `Category` já esteja selecionada!!!<br><br>Por exemplo: para criar uma `Sub-category` pra `Category` Hardware, é preciso já deixar a categoria **Hardware** selecionada e, aí sim, abrir o menu `Configure Choices` no `Sub-category`.

### Auto-atribuição de incidentes
Para que seja feita a auto-atribuição de incidentes, é preciso que o grupo desejado já esteja devidamente configurado com seus respectivos membros do grupo e as roles.<br>
Caso precise criar um novo, basta ir em `All > System Security > Users and Groups > Groups` e clicar em `New`.<br>
Será aberto um formulário sobre esse grupo, insira o nome do grupo, clique em `Save`. Após salvar, é possível inserir os membros através do botão `Edit` na aba de membros. Na aba de cargos é possível adicionar as roles, também, com o botão `Edit`.

### Adicionar serviço para treinamento como um Business Service
Com o grupo desejado devidamente configurado, é preciso abrir a lista de chamados inserindo na barra de pesquisa `cmdb_ci_service.list` e pressionar `Enter`.<br>
Será exibido a lista de chamados e, para abrir um novo chamado, basta clicar em `New` e preencher os seguintes campos:

|Nome do campo|O que preencher|
|:---:|:---:|
|Name|Nome do chamado|
|Owned by|Pessoa responsável por atender o chamado|
|Approval Group|Componente que atribui as tarefas no grupo|
|Support Group|Grupo responsável por dar suporte ao chamado|
|Change Group|Grupo responsável por implementar as mudanças|

### Knowledge Check
|Pergunta|Resposta|
|:---:|:---:|
|Qual tipo de campo aparece como um Check Box no formulário?|True/False|
|Como identificar o campo Choice?|Seta para baixo|
|Quais os três componentes para um filter condition?|Field, Operator e Value|
|O que limita os valores disponíveis de um campo?|Dependent Field (O campo dependente limita o que aparece no campo abaixo)|
|Como identificar um campo de Referência?|Ícone da Lupa (Magnifying Glass)|

# Lab 4

### Atributos dos campos de uma tabela

|Nome do componente|Pra quê serve|
|:---:|:---:|
|Field Label|O nome do campo que o usuário enxerga (Ex: First Name)|
|Field Name|O nome do campo dentro do sistema (Ex: first_name)|
|Field Data|Valor inserido dentro do campo|

> Exemplo: Tabela usuários<br>Na tabela usuários, enxergamos os campos `First Name`, `Last Name` e `Location`, no sistema eles são reconhecidos como: `first_name`, `last_name` e `location`.

|First Name|Last Name|Location|
|:---:|:---:|:---:|
|João|Silva|Brazil|

## Lab 4.1.1
### Criação de uma nova tabela, coluna
Em `All > System Definition > Tables` será exibida uma lista de tabelas presentes no sistema, para adicionar uma tabela, basta clicar em `New`. Devem ser preenchidos alguns campos:

|Nome do campo|Pra que serve|
|:---:|:---:|
|Label|Nome para o usuário identificar a tabela|
|Name|Nome da tabela para o sistema|
|Extends table|Se necessário, inserir o nome da tabela pai|

> Após preencher os campos, pressionar `Submit`

Para criar uma coluna dentro dessa tabela, é preciso estar com a tabela desejada aberta, verificar se a aba `Columns` está selecionada e pressionar `New`. Após pressionar `New`, alguns parâmetros devem ser preenchidos:

|Parâmetro|Pra que serve|
|:---:|:---:|
|Type|Tipo de variável da coluna|
|Columns label|Nome da coluna que o usuário consegue ler|
|Columns name (automaticamente preenchido)|Nome da coluna usado no sistema|
|Max Lenght|Tamanho máximo de informações inseridas por registro da coluna|

Para editar as colunas presentes da tabela, clique nos três pontinhos do cabeçalho e selecione `Configure > List Layout`, a interface exibida para editar as colunas da tabela se chama `List Collector`.
> Feitas as alterações, pressionar em `Submit`.

## Lab 4.2.1
### Regras de controle de acesso
É um formulário onde controle o que os usuários do sistema são permitidos a fazer, nesse formulário tem um campo chamado `Decision Types`, esse formulário tem como opções: `Allow if` e `Deny unless`. O `Deny unless` é analisado primeiro e o `Allow if` por último.

> No ACL (Access Control Lists), tanto em nível de `Tabela` como em nível de `Campo`, ele compara da mais **específica** para a **geral**.

No ServiceNow tem a opção `Elevate Role`.

Para que o `Deny Unless` tenha efeito de fato em um formulário, é preciso adicionar o campo `Applies to` com o `Form Builder`, assim, é possível inserir as condições necessárias pro `Deny Unless` funcionar.

É possível permitir que o campo de uma tabela esteja limitado a dar `Update` (Write). Para isso, é preciso que já esteja criada a `role` específica para o caso, logo, é possível, no `Access Control (ACL)`, editar a regra desejada, inserir o campo desejado ao lado do `Name` (Nome da tabela) e, no campo `Role` da página, adicionar a `role` desejada.<br>
Para facilitar quais usuários terão acesso a essa `role`, é interessante criar um grupo, cadastrar a `role` e inserir os usuários desejados no grupo, portanto, ao ser adicionado no grupo, o usuário automaticamente receberá a `role`.
> Após fazer a alteração no `Access Control`, ir com o botão direito no cabeçalho do formulário e pressionar `Insert and Stay`, dessa forma, será criado o conjunto de regras específico pro campo esperado.

## Lab 4.3.1
### Importando data
Ao importar data para o ServiceNow, o arquivo ficará no `Import Set Table`, no aguardo para qual tipo de informação esse arquivo se transformará. Um detalhe importante, antes de fazer a importação desses dados, é preciso configurar a tabela da plataforma, deixando/inserindo somente as colunas presentes no dado a ser importado.<br>
A importação é feita através do `All > System Import Sets > Load Data`, selecionando `Create Table` para criar uma tabela que receberá os dados temporariamente e carregar o arquivo pretendido. Feita a importação, ir em `All > System Import Sets > Create Transform Map`, dar um nome ao `Transform Map`, indicar a tabela temporária criada e depois a tabela de que receberá esses dados de fato.<br>
> Antes de concluir a transferência desses dados, deve ser feito um mapeamento de colunas. O mapeamento dessas colunas pode ser feito de maneira automática com o `Auto Map Matching Fields`, porém, nem todos os campos serão reconhecidos de forma automática. Para fazer o mapeamento manualmente, é através do `Mapping Assist`. Feito o mapeamento, é dado `Save` e na tela do `Transform Map`, é dado o `Transform` para aplicar a transferência dos dados.

### Atualizando a data importada
Para acrescentar dados, importando diretamente de algum arquivo externo, é preciso configurar o `Transform Map` para que não ocorra a importação de dados repetidos. O ServiceNow possui uma ópção que mescla automaticamente os dados com base em alguma coluna em específico, essa opção se chama `Coalesce`, escolhendo a coluna correta e deixando o `Coalesce` como `true`, será feito automaticamente a mescla caso o dado já exista na tabela.
> Para escolher a coluna ideal para deixar o `Coalesce` em `true`, deve-se analisar qual das colunas da tabela serve como um identificador  daquele dado.

### Limpando os dados da tabela temporária
Nem todas as informações da tabela importada inicialmente são usadas de fato, portanto, concluído todo o processo de importação, uma boa prática é fazer a limpeza dessa tabela temporária. O comando para fazer essa limpeza estará em `All > System Import Sets > Import Set Tables > Cleanup`, serão exibidas todas as tabelas disponíveis no sistema, deve ser selecionada a tabela que os dados serão limpos e deixar marcada a opção `Delete data only`. Feito isso, pressionar `Cleanup`.

## Lab 4.4.1
### Explorando estrutura de dados
O ServiceNow possui uma função que mostra visualmente quais tabelas usaram como base outras, essa função se chama `Show Schema Links`, localizado na área `Related Links` dentro da tabela selecionada em `All > System Definition > Tables`.

# Lab 5


## Lab 5.1.1
Para consultar quais Artigos estão como `Unpublished`, basta ir em `All > Knowledge > Articles > Unpublished`. 
> Essa consulta é útil para quando se importa um artigo e sem querer o pop-up, que indica o ID do Artigo publicado, é fechado. Direto desse pop-up era possível abrir o artigo e fazer as edições necessárias para publicá-lo.

## Lab 5.2.1

## Lab 5.3.1

# Lab 6

## Lab 6.1.1

