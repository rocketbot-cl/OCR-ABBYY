



# OCR ABBYY
  
OCR de página inteira para mais de 200 idiomas com a tecnologia ABBYY FineReader e o Cloud OCR SDK.  

*Read this in other languages: [English](Manual_OCR-ABBYY.md), [Português](Manual_OCR-ABBYY.pr.md), [Español](Manual_OCR-ABBYY.es.md)*
  
![banner](imgs/Banner_OCR-ABBYY.png o jpg)
## Como instalar este módulo
  
Para instalar o módulo no Rocketbot Studio, pode ser feito de duas formas:
1. Manual: __Baixe__ o arquivo .zip e descompacte-o na pasta módulos. O nome da pasta deve ser o mesmo do módulo e dentro dela devem ter os seguintes arquivos e pastas: \__init__.py, package.json, docs, example e libs. Se você tiver o aplicativo aberto, atualize seu navegador para poder usar o novo módulo.
2. Automático: Ao entrar no Rocketbot Studio na margem direita você encontrará a seção **Addons**, selecione **Install Mods**, procure o módulo desejado e aperte instalar.  



## Como usar este modulo

Crie uma conta no ABBYY Cloud OCR SDK e obtenha as credenciais exigidas pelo servico. No Rocketbot Studio, configure o comando ABBYY OCR Cloud com sua URL e suas credenciais e informe o arquivo PDF que deseja processar. Se utilizar o robo de exemplo, substitua a URL e as credenciais pelas suas.

Consulte a [documentacao da API ABBYY OCR Cloud](https://www.ocrsdk.com/documentation/api-reference/) para obter detalhes do servico.

## Descrição do comando

### OCR ABBYY Cloud
  
Extrair texto de arquivo
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Arquivo||file.pdf|
|Projeto||12345678|
|Senha||12345678|
|URL da API||https://cloud-westus.ocrsdk.com|
|Resultado||Resultado|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|
