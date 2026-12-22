



# OCR ABBYY
  
OCR de página completa para más de 200 idiomas con la tecnología ABBYY FineReader y Cloud OCR SDK.  

*Read this in other languages: [English](Manual_OCR-ABBYY.md), [Português](Manual_OCR-ABBYY.pr.md), [Español](Manual_OCR-ABBYY.es.md)*
  
![banner](imgs/Banner_OCR-ABBYY.png o jpg)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  



## Como usar este modulo

Cree una cuenta en ABBYY Cloud OCR SDK y obtenga las credenciales requeridas por el servicio. En Rocketbot Studio, configure el comando ABBYY OCR Cloud con su URL y sus credenciales, y proporcione el archivo PDF que desea procesar. Si utiliza el robot de ejemplo, reemplace la URL y las credenciales por las suyas.

Consulte la [documentacion de la API ABBYY OCR Cloud](https://www.ocrsdk.com/documentation/api-reference/) para obtener detalles del servicio.


## Descripción de los comandos

### OCR ABBYY Cloud
  
Extrae texto de un archivo.
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Archivo||archivo.pdf|
|Proyecto||12345678|
|Contraseña||12345678|
|URL de API||https://cloud-westus.ocrsdk.com|
|Resutlado||resultado|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|
