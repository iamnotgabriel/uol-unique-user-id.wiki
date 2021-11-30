### /ml/device
Esse todos os end-points que começam esse prefixo são os endpoints do modelo feito para associar dados de um aparelho com ids existentes usando o algoritmo apriori.

### POST /ml/device/predict
Recebe um objeto JSON com os dados do aparelho e devolve uma regra com o deviceId associado, os motivos da associação e confiança no resultados.
#### request body
|propriedade| tipo | descrição| exemplo |
| --- | --- | --- | --- |
| screenHeight | `string` | altura da tela | `768` |
| screenWidth | `string` | largura da tela | `1366` |
| gpuName | `string` | modelo da placa de video | `radeon r9` |
| os | `string` | sistema operacional | `Windows 10` |
| ip | `string` | IPv4 | `100.100.100.122` |
| browser | `string` | navegador usado no cadastro | `chrome` |
#### reponse
Devolve a regra com maior número de parâmetros e maior confiança.
#### Rule
|propriedade| tipo | descrição| exemplo |
| --- | --- | --- | --- |
| antecedent | `string[]` | lista de parâmetros da regra | `["768", "1366", "chrome", "189.122,211.089", "Windows 10"]` |
| consequent | `string` | deviceId | `98109hadoifh9809qerniuf8798` |
| confidence | confidence | freq. do antecendente e consequente divido pela freq. do antecedente  | 1.0 |

### GET /ml/device/rules
Lista todas as regras geradas pelo modelo Apriori.
#### reponse
Devolve lista de regra no mesmo formato do [endpoint de predict](https://github.com/gfborges/uol-unique-user-id/wiki/Machine-Learning#post-mldevicepredict).  
Array([regra](https://github.com/gfborges/uol-unique-user-id/wiki/Machine-Learning#rule)>

### POST /ml/dbscan/predict
Classifica o a assinatura do usuário.
#### request
```sh
curl --location --request POST 'https://unique-user-ml.herokuapp.com/ml/dbscan/predict' \
--header 'Content-Type: application/json' \
--data-raw '{
    "keyups": [50,150,250,350,450,500],
    "keydowns": [0,100,200,300,400,550]
}'
```
#### response
```
{
    "id": "5b4838043f",
}
```