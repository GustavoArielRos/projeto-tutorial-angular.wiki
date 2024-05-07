# Validação de formulário com Reactive Forms

# Colocar o método no form

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/de801298-83a0-4da7-ae61-31cb4c8cb013)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/f53c36d5-10b4-464e-b438-a752d4e7c268)

* vamos declarar um grupo de formulários para angular conseguir mapear os inputs e disparar as validações

* formGroupo vem dos módutos importador "formmodule" e "ReactiveFormsModule"

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/8186c417-c308-4d84-8081-6f288abf8488)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/2652dd22-0939-4228-9c30-4e0b0cf93148)

* momentForm é o nome do formulário

* declarar qual ou a onde é o formulário

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/76ffbc38-ddd5-4388-8261-162b9fad8593)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/98604331-e601-4a28-9bc2-ab094c687746)

* formControlName --> da o nome do atributo no formulário

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/3793ef07-a248-4df0-9037-46b26f7c7c5d)

* isso acima é um div de validação , ela só vai surgir se algo ali nela ocorrer

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/21729631-6adc-42f4-95ab-60da463ae256)

* com isso a gente inicia o formulário o momentForm recebe os dados dessa forma

* agora vamos declarar as validações

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/4565e645-439c-4084-9dad-3818adbf6738)

* basicamente se esses valores não tiverem preenchidos vai da merda, precisa ter algo neles

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/4bf14d09-df37-4b51-84a4-21d7e0902453)

* eu coloquei a exclamação para dizer que esses atributos terão sim valor, lembra que a variável ela ta com !(indicando que pode ter ou não valor)

* agora eu vou "direcionar o erro" para avaliar o erro que a gente quer avaliar "required"

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/b491e22a-e6b8-436a-9005-fe05433b4627)

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/69e3dc1a-1a93-428f-a9e6-7538d7086560)

* cliquei no compartilhar sem colocar o título e já apareceu a mensagem

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/e6b247c3-bf15-4ceb-8def-820d2966dfba)

* é para ficar travado na validação, não enviar nada

* a mesma coisa que eu fiz pro title , vou fazer com o description

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/12cc30cb-0ce8-45fc-95cb-3f1b8e034c11)

# Estilo da validação 

* vamos fazer no global

![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/3d174edf-f458-4de2-89c1-939066e4dedb)


![image](https://github.com/GustavoArielRos/projeto-tutorial-angular/assets/101509337/3a9d5c25-56f0-4d4e-9e2d-4ef153e4fc8b)




