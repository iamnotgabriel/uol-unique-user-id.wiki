## SPRINT01 - Arroz doce
Essa sprint se concentra em criar a essência da solução (cadastro e listagem de usuários únicos) focando na coleta dos dados.
Para identificar usuário únicos será usado o device-id, o que não distingue entre usuários diferentes que usam o mesmo aparelho.

#### Front-end mock de cadastro
Cadastro mock de clientes para um email
Front-end do cadastro pode ser visto [neste link](https://bolmail.netlify.app/)

#### Coleta de parâmetros para identificação
No cadastro mock, coletar parâmetros extras para identificar o usuário. Os parâmetros para identificação serão:
 * [device id](#)
 * [tempo de início e fim do cadastro](#)
 * [contagem de quantas vezes ele colou algum texto no cadastro](#)
#### Backend mock de cadastro
Back-end para permanencia dos cadastros e metadados de cadastro no banco de dados.  
#### Listagem dos cadastros com id único
Listar clientes em uma tabela com o seu identificador único.  
  
#### Releases
 * [front-end](https://github.com/gfborges/uol-unique-user-front-end/releases/tag/v1.0.0)
 * [back-end](https://github.com/gfborges/uol-unique-user-id/releases/tag/v1.0.0)
  
***
## SPRINT02 - Bala de goma
Com base nos parâmetros coletados, usar o algoritmo Apriori para associar novos cadastros com os existêntes.   

#### Limpar dados obtidos
Fazer endpoint para devolver base de dados em csv com cadastro de dados coletados do cadastro.
[linkar issue]
#### Desenvolvimento do modelo
Desenvolver um modelo ML com algoritmo apriori para classificar o usuário com seu id único. 
[linkar issue]

***
## SPRINT03 - Curau de milho
Coletar parâmetros de digitação do usuário

#### Limpar dados obtidos
Limpar e organizar os dados de digitação obtidos durante o cadastro.
[linkar issue]

#### Desenvolvimento do modelo
Desenvolver um modelo ML para reconhecer assinatura de digitação do usuário
[linkar issue]

***
## SPRINT04 - Doce de leite
Essa sprint terá o foco na classificação dos usuários pelo modelo de comportamento

#### Serviço de identificação de digitação
Transformar o ML de comportamento em um serviço.

#### Melhorias no campo de assinatura
Não permitir que texto seja colado ou arrastado para o campo, caso o usuário apague uma letra, todo o campo dever ser apagado.

