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