# GET /api/users
Lista todos os usuários cadastrados.
Retorna uma lista de objetos conforme a tabela a baixo:
| campo |  tipo | descrição  | exemplo |
|  --- |  --- | ---  | --- |
| name |  string | nome do cliente  | "Michael Scott" |
| email | string | email do cliente  | "michael.scott@dunder.mufflin.com" |
| phone | string | telefone do cliente, somente números  | "1239054979" |
| password | string | senha do cliente  | "treath_level_midnight" |
| uniqueId | string | id único do cliente  | "b00478ahdv" |

# POST /api/users
Cria um novo usuário.
| campo |  tipo | descrição  | exemplo |
|  --- |  --- | ---  | --- |
| name |  string | nome do cliente  | "Michael Scott" |
| email | string | email do cliente  | "michael.scott@dunder.mufflin.com" |
| phone* | string | telefone do cliente  | "1239054979" |
| password | string | senha do cliente  | "treath_level_midnight" |
* o telefone deve conter somente números.

