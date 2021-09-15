### GET /api/users
Lista todos os usuários cadastrados.
Retorna uma lista de objetos conforme a tabela a baixo:
| campo |  tipo | descrição  | exemplo |
|  --- |  --- | ---  | --- |
| name |  `string` | nome do cliente  | `"Michael Scott"` |
| email | `string` | email do cliente  | `"michael.scott@dunder.mufflin.com"` |
| phone | `string` | telefone do cliente, somente números  | `"1239054979"` |
| uniqueId | `string` | id único do cliente  | `"1b2c02dee1142906f5f8a470534d1004"` |

### POST /api/users
Cria um novo usuário.
| campo |  tipo | descrição  | exemplo |
|  --- |  --- | ---  | --- |
| name | `string` | nome do cliente  | `"Michael Scott"` |
| email | `string` | email do cliente  | `"michael.scott@dunder.mufflin.com"` |
| phone* | `string` | telefone do cliente  | `"1239054979"` |
| password | `string` | senha do cliente  | `"treath_level_midnight"` |
| deviceId | `string` | identificador do aparelho usado no cadastro  | `"1b2c02dee1142906f5f8a470534d1004"` |
| pasteCount | `int` | número de vezes que o cliente copiou texto na página | `3` |
| startTime | `int` | epoch do início do cadastro  | `1631704277016` |
| endTime | `int` | epoch do fim do cadastro | `1631704319110` |
| ip** | `string` | ip do cliente  | `"2809:431:jkak:6cee:12b2:c8gg:ceee:4555"` |
| timezone | `string` | fuso horário do cliente | `"America/Sao_Paulo"` |  
  
\* o telefone deve conter somente números.  
**formato do ip é ipv6.  
