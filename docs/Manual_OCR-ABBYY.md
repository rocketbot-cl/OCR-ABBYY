



# OCR ABBYY
  
Full-page OCR for 200+ languages using ABBYY FineReader OCR technology and Cloud OCR SDK.  

*Read this in other languages: [English](Manual_OCR-ABBYY.md), [Português](Manual_OCR-ABBYY.pr.md), [Español](Manual_OCR-ABBYY.es.md)*
  
![banner](imgs/Banner_OCR-ABBYY.png o jpg)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  

## How to use this module

Create an account in ABBYY Cloud OCR SDK and obtain the credentials required by the service. In Rocketbot Studio, configure the ABBYY OCR Cloud command with your service URL and credentials, then provide the PDF file to process. If you use the included example robot, replace its URL and credentials with your own.

See the [ABBYY OCR Cloud API documentation](https://www.ocrsdk.com/documentation/api-reference/) for service details.


## Description of the commands

### OCR ABBYY Cloud
  
Extract text from file
|Parameters|Description|example|
| --- | --- | --- |
|File||file.pdf|
|Project||12345678|
|Password||12345678|
|API URL||https://cloud-westus.ocrsdk.com|
|Result||result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|
