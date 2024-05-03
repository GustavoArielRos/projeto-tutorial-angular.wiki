# SETUP API

* eu vou pegar a API no github

* link da api no github: https://github.com/matheusbattisti/curso_adonis_api_yt

* agora temos que instalar o node:

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/89559d25-80c5-4968-9da7-38745eaa690f)

* rodar a API

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/e516ff98-a7b6-4d39-a8f2-7691e61bd20c)

* so que isso da merda
* entao a gente faz
* node ace
* node ace generate:key
* depois dar ctrl c + ctrl v no arquivo ".env.example"
* e renomear esse novo arquivo de ".env"
* a gente vai trocar o valor da key nesse arquivo por um que a gente gerou

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/34106b0b-0dc6-4ced-8cfb-2dcbf8959c0d)

* agora vou rodar de novo o código e vai dar certo

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/d7419022-9ba5-4839-8d82-0eec4ca050dd)


* vou baixar o Postman para rodar a API
* link: https://www.postman.com/downloads/

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/9ba6db53-183f-4342-86d5-950abd849f96)

# Usando o POSTMAN

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/c1668bfc-de53-4443-9955-25d2cdf27855)

* deu erro porque não tem a tabela "moments"
* quando faz em adonis coisas não são criadas
* para concertar isso:

* node ace
* node ace migration:run

* ai vamos ter a tabela la:

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/7530bb9f-c68d-43e4-a611-47a59a1e29d2)

* agora se eu rodar de novo vai aparecer os dados vazios

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/2ae4eabc-64b6-49db-8f4f-0fed46bd22f6)





