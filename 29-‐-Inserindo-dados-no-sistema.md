# Inserindo dados no sistema

* precisamos enviar o componente formulario para o componente pai
* acessa o service

# colocar upload de imagem

* Sempre que for alterado algo a gente usa o "change"

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/5e7d3e43-d7cf-4a29-bc35-1fb3556ab537)

* patchValue --> inserir algo no formulário que não seja pelos "atributos" (id,title , desciption...)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/35c09dd5-63e2-4ff1-aa3c-bfdc0571483c)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/ca3e4806-1b38-4d38-8c29-ea11fd63c3d4)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/0628d840-af09-46d6-b89e-3e4416753f78)

# Emitir o evento para o componente pai

* no caso  o componente pai vai ser a página

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/85a88514-5b5d-4f6e-a01e-e958a5165630)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/2d34b7cf-6299-4b8d-92f6-0364f8791b56)

* agora vamo voltar pro moment

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/8e26a80c-81b2-4bcb-a0fe-e8790c9421ce)

* eu quero enviar um "onSubmit" e ele é um EventEmitter do tipo "Moment", o eventemitter é usado para emitir eventos personalizados, usado bastante em arquitetura pai e filho

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/e1573532-7987-4fb8-9fab-cef58e374249)

* ai o "new-moment" componente pai, vai receber esses dados

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/7969cd4c-b4af-4498-82f1-df65707b92c5)

* OBS: description da interface moment é uma string 

* async --> é porque esse método vai ter interação com API


![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/e1336b2d-ea14-41d1-bffb-5c6f1e6341e4)

* nessa parte acima eu basicamente estou recebendo os dados do formulário (component moments) e adicionando na variável criada nesse método
* porém agora esse método precisa também realizar outros passos que são esses:

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/2e88d145-33f3-40ab-8762-36e5c12e187e)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/d99954f5-6463-4524-8517-b77ba528db4d)

* vamos usar a URL de API em vários locais, então a gente tem que deixar ela em um local para não ficar toda hora fazendo ela

* vou criar o enviroments onde vai ter a URL

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/8b100124-2d66-4c1a-bb32-b75f8b47efb7)

* aqui onde fica a URL base

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/b18d40c9-ff24-4f67-9eb4-6e064b6ab002)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/75a37f3d-6f0d-4721-8adc-3e509cf878d3)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/cb8f3bfb-10e4-4cf3-9ffc-91ff29f4206a)

# Voltando para o componente pai

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/2d109c7a-06d4-4258-bb88-fe972fae644a)

# Vamos ligar a API

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/335b0fe6-53b8-4e91-bf1f-5ea92fc1a1ee)

* eu usei la o site , upei , porém com imagem tava dizendo que era muito grande então eu enviei seu imagem e deu certo

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/48f8fbe6-b434-404d-be28-e25ac1ff439a)


* vai ser um pouco intenso agora de entender hahahaa
