### PRD - Projeto Detalhado
## Diagrama da Solução

![](https://github.com/robopoo/clustini/blob/master/Rasp_cluster_component.png)

## Personas
1. Mychel - Engenheiro de Infraestrutura - responsável por montar e configurar a infraestrutura do cluster. Formado pelo ITA em Engenharia de Computação, tem pensamento analítico porém prático.
2. Platini - Engenheiro de Software - responsável por criar scripts e o sistema web. Formado em Ciência da Computação na USP, tem raciocínio lógico avançado com foco em na resolução de problemas.
3. Antonacio - Cliente - responsável por requisitar funcionalidades do cluster. Tem perfil arrojado, implicando em gerar pressão na equipe para entregas maiores e mais rápidas constantemente.

## Definição da Arquitetura de Software 
A arquitetura do cluster é baseada em MASTER-SLAVE, enquanto no sistema web é utilizado o padrão MVC - Model View Control.

## Descrição da Tecnologia Utilizada
Para montagem do cluster foi utilizada placas Raspberry PI 3 Model B. Para o sistema web é utilizada a plataforma JAVAEE 7, JSF 2.1, RichFaces 3.x, Banco de dados Oracle 11g, Servidor de Aplicação WildFly 10.

## Telas do Sistema
A tela do sistema é composta em um campo de upload para o arquivo que será procesado pelo cluster.
![](https://github.com/robopoo/clustini/blob/master/Screen_upload.png)

## Descrição dos Padrões de Projeto Utilizados
Pela simplicidade do sistema web, não se justificou a utlização de padrões de projeto.

