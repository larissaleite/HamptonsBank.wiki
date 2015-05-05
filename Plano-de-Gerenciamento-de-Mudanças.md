# Plano de Gerenciamento de Mudanças

Este documento tem como finalidade identificar os papéis e responsabilidades, definir processos e ferramentas a serem utilizados para o controle de solicitações de mudanças.

#### Papéis e responsabilidades

Papel     | Responsabilidade
--------- | --------------
Solicitante | Responsável por solicitar mudanças no projeto. Pode ser cliente, gerente, desenvolvedor.
Gerente    | Avalia o impacto das mudanças sobre os aspectos do escopo, prazo e custo. Documenta e submete as solicitações ao CCM
Comitê de controle de mudanças   | Responsável por autorizar ou rejeitar as solicitações de mudança

#### Processo de Controle de Mudanças

##### Solicitação da Mudança

Uma mudança pode ser originada por qualquer _stakeholder_. Quem solicita a mudança é chamado de solicitante. Assim que a solicitação é gerada, ela fica com o status de aberta, até que o CCM ou o gerente aceite-a ou recuse-a.

##### Documentar e Submeter

As solicitações devem estar documentadas e descritas no GitHub através do uso de _issues_, com as respectivas labels identificando o estado da solicitação e o tipo da mudança.

##### Tipos de Mudanças

Cada solicitante deve adicionar a `label` correspondente ao tipo de mudança solicitada:

Tipo de Mudança | Label
------------- | --------------
Melhoria | `enhancement`
Bug | `bug`
Nova funcionalidade | `new feature`

##### Estados das solicitações

Cada solicitação contém um estado que também deve ser representado através de uma `label`:

Estado | Label | Descrição
------------- | -------------- | --------------
Aberta | `open` | Mudança solicitada, mas ainda não avaliada pelo CCM ou gerente
Aceita | `accepted` | Mudança aceita pelo CCM ou gerente, pronta para ser implementada
Aceita* | `accepted*` | Mudança implementada, mas que não foi aprovada na validação e dessa forma necessita ser implementada novamente 
Recusada | `rejected` | Mudança recusada pelo CCM ou gerente
Em Progresso | `in progress` | Mudança em desenvolvimento
Implementada | `implemented` | Mudança implementada
Aprovada | `approved` | Mudança validada e aprovada
Integrada | `integrated` | Mudança integrada ao projeto
Finalizada | - | Mudança finalizada 

Quando a mudança for implementada, ela ainda não está finalizada. A issue correspondente deve ser referenciada através de um commit. Após a implementação, a mudança ainda precisa ser validada pela equipe de controle de qualiade. Após a validação, a issue pode ter seu status modificado para aceita*, caso tenha sido encontrado algum problema durante a validação, ou ser aprovada, quando nenhum problema for encontrado. Após ser aprovada, a mudança deve ser integrada ao alguma versão em produção do projeto, a qual deve ser identificada após adicionar a `label`. Nesse caso, ela é considera finalizada, não sendo necessário adicionar uma `label` específica pra esse status, apenas fechar a issue.

##### Aprovação

A aprovação pode ser feita pelo gerente ou pelo CCM. Após a autorização ou aprovação da solicitação da mudança, ela se torna uma tarefa e deve ser escolhida por algum responsável, normalmente, desenvolvedores. A equipe estará formalmente autorizado a iniciar a execução das mudanças.
Se rejeitada, a solicitação é considerada **finalizada** e a issue correspondente deve ser fechada.
A aprovação depende diretamente da análise de viabilidade da mudança, detalhada na sessão seguinte.

##### Analisar viabilidade da mudança

O gerente de mudanças deverá coordenar com a equipe a avaliação do impacto gerado pela solicitação de mudança proposta, conforme a tabela a seguir:

Tipo | Análise
------------- | --------------
Impacto | Avaliar impacto geral da mudança no projeto já existente (baixo, médio, alto)
Custo | Avaliar a variação de custo ajustando o custo final do projeto se necessário
Cronograma | Avaliar a alteração no prazo final do projeto e avaliar riscos associados com a mudança de cronograma
Prazo estimado | Avaliar o tempo destinado à implementação da tarefa
Prioridade | Avaliar prioridade da mudança (`+`, `++`, `+++`)

A prioridade é definida independentemente do tipo da mudança. Cada caso é julgado particularmente.
Ao fim da análise, deve-se dar o parecer de viabilidade da mudança: viável ou não viável, adicionando à issue a label correspondente à prioridade.
A análise de viabilidade da mudança deve seguir o template abaixo:

>### Análise da viabilidade da mudança
>
>- Impacto: baixo
>- Custo: $$
>- Cronograma: nenhuma alteração no cronograma
>- Prazo estimado: 12/04/2016
>
>Viabilidade: **viável**

##### Validar implementação da mudança

Após implementada, o setor de controle de qualidade deve realizar a validação da mudança. Dessa forma, seu status deve passar de **implementada** para **validada**, quando aprovada, ou **aceita***, quando problemas foram detectados e devem ser corrigidos.
A validação da implementação da mudança deve seguir o seguinte template:
>### Validação da implementação da mudança
>
>Tag de testes associada: t01.03
>
>Interessados na validação: @LucasPoke,  @LarissaLeite
>
>Problemas encontrados:
>- Descrição do problema
>  - Responsavel pela validação: @LucasPoke