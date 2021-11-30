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
| phone | `string` | telefone do cliente  | `"(12) 93905-4979"` |
| password | `string` | senha do cliente  | `"treath_level_midnight"` |
| deviceId | `string` | identificador do aparelho usado no cadastro  | `"1b2c02dee1142906f5f8a470534d1004"` |
| pasteCount | `int` | número de vezes que o cliente copiou texto na página | `3` |
| startTime | `int` | epoch do início do cadastro  | `1631704277016` |
| endTime | `int` | epoch do fim do cadastro | `1631704319110` |
| ip* | `string` | ip do cliente  | `"100.137.184.236"` |
| timezone | `string` | fuso horário do cliente | `"America/Sao_Paulo"` |  
| screenHeight| `int` | altura da tela do dispositivo| `1080` |
| screenWidth| `int` | largura da tela do dispositivo | `2560` |
| browser | `string` | navegador utilizado pelo cliente | `"chrome"` |
| os | `string` | sistema operacional utilizado pelo cliente | `"Windowns 10"` |    
| gpuName | `string` | nome da placa de vídeo | `"radeon 9"` |    
| cpuCores | `int` | quantidade de núcleos da cpu | `4` |     
| keyUps | `int[]` | tempo em que cada tecla foi _solta_ ao digitar `aceito` | `[50,150,250,350,450,550]` |     
| keyDowns | `int[]` | tempo em que cada tecla foi _apertada_ ao digitar `aceito` | `[0,100,200,300,400,500]` |     

\*formato do ip é ipv4.  
