Bem Vindo ao Projeto Cidade Iluminada 

# 1  INTRODUÇÃO
O projeto Cidade Iluminada nasceu com a visão de aprimorar o progresso da iluminação pública, trazendo à melhoria da qualidade de vida dos cidadãos, além de fortalecer a conexão dos usuários com os administradores da rede pública. 
  Os usuários têm um papel de grande valia, pois irão enviar  feedbacks do serviço e também especificar pontos na cidade que não têm ou  precisam de iluminação. 
 Já os órgãos terão uma visão exclusiva do mapa da cidade em tempo real, com todos os pontos de iluminação e indicadores de qualidade.
 Além da inclusão no objetivo 11 da agenda 2030 da ODS: Cidades e comunidades sustentáveis. O projeto também se inclina para a percepção  de cidades inteligentes, uma vez que adota um estilo inovador de governança colaborativa. 


## 1.1 MOTIVAÇÃO
| * Não é de hoje que a segurança é uma preocupação de todos, quem não se sente inseguro em passar por vias com pouca iluminação? , ou pior, sem nenhuma iluminação ?
Pensando nisso, as alunas Josieli Camargo e Rhaísa Soares, alunas no curso de análise e desenvolvimento de sistemas da faculdade Cesusc, criaram o projeto Cidade Iluminada. Este projeto foi idealizado para o aperfeiçoamento das questões de segurança e expansão de cidades inteligentes.*|
 
## 1.2 BUSINESS MODEL CANVAS

![modelcanvas](https://github.com/JosieliCamargo/imagens/blob/main/1.png)



## 1.3 VISÃO GERAL DA SOLUÇÃO
·O propósito da aplicação é desenvolver um sistema intuitivo rápido e de fácil acesso , seu código será proprietário. O software será ratificado em duas partes, uma plataforma web para o órgão público se cadastrar e ter acesso às informações, já o usuário comum além da plataforma web terá disponível um aplicativo mobile. 

A perspectiva do usuário comum é ter acesso a uma plataforma de acesso rápido e fácil, onde ele possa obter informações da rede elétrica, solicitar novos pontos de iluminação e também relatar problemas na rede. 

A perspectiva do órgão público é ter acesso a informações tais como qualidade do serviço e pontos de iluminação que estejam com problema ou até mesmo sem luz em tempo real através de um mapa da cidade. 

Este projeto é uma inspiração para melhoria da iluminação pública nas cidades, nota se que há uma demora significativa na solicitação de pontos de iluminação, e também na resolução de problemas voltados a relatos de falta de luz . Pontos que possuem postes estragados ou até mesmo não possuem iluminação. Pensando em viabilizar uma informação rápida e precisa para o órgão responsável através do mapeamento da cidade, pautando todos os pontos com a iluminação. 
É possível  dessa forma também ter acesso a pontos com baixa iluminação através de sensores de luz. 

Pelo número de integrantes ser pequeno inicialmente o ambiente de trabalho será home office com reuniões semanais, podendo conter 2 ou 3 reuniões presenciais para ajustes. 
O preço final do produto irá passar por mais pesquisas para ser definido. 


# 2 DETALHAMENTO DO PROCESSO DE DESENVOLVIMENTO DE SOFTWARE
Especificação de Requisitos
Engenharia de Sistema
Análise de Requisitos
Especificação de Sistema
Projeto de Sistema
Projeto Arquitetural
Projeto de Interface
Projeto Detalhado
Programação (Codificação)
Codificação
Verificação e Integração (Verificação)
Teste de Unidade e Módulo
Integração
Manutenção e Evolução

![alt text](https://github.com/pjuliaa/Imagens/blob/main/Trello.png)

# 3 ESPECIFICAÇÃO DE REQUISITOS

Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como, por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de negócio (RNs) e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação da aplicação.

A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo com a descrição abaixo:

· Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados impreterivelmente.

· Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.

· Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

## 3.1 ATORES
| *Ator* | *Descrição* |
| ----------- | ----------- |
| Instituição | Instituições de ensino. |
| Estudante independente | Estudantes que não estão vinculados a uma instituição de ensino. |
| Estudante dependente | Estudantes que estão vinculados a uma instituição de ensino. |

## 3.2 REQUISITOS FUNCIONAIS
|RF01-O sistema deve permitir o cadastro de conta institucional para acessar o sistema|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RF02-O sistema deve permitir o cadastro de conta estudantil para acessar o sistema|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RF03-O sistema deve permitir a autenticação de conta institucional para acessar o sistema|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RF04-O sistema deve permitir a autenticação de conta estudantil para acessar o sistema|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RF05-O sistema deve permitir o acesso de informações de desempenho dos alunos por meio da conta instituição contratante|
| ---------------- |
|*Prioridade:* ( x ) Desejável ( ) Essencial ( ) Importante|

|RF06-O sistema deve permitir a contratação de conta institucional pela plataforma via Pix, boleto, e cartão de crédito|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RF07-O sistema deve permitir a contratação de conta estudantil pela plataforma via Pix, boleto, e cartão de crédito|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RF08-O sistema deve permitir que sejam feitos relatórios estatísticos de desempenho estudantil por meio quiz|
| ---------------- |
|*Prioridade:* ( ) Desejável ( ) Essencial ( x ) Importante|


## 3.3 REQUISITOS NÃO FUNCIONAIS
|RNF01- O sistema deve operar via interface web|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF02- O sistema deve armazenar informações em banco de dados MySQL|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF03- O back-end do sistema deve ser desenvolvido em node.js|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF04- O front-end do sistema deve ser desenvolvido em react|
| ---------------- |
|*Prioridade:* ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF05- Todos os controles de interface devem ter um campo de ajuda associado|
| ---------------- |
|*Prioridade:* ( x ) Desejável ( ) Essencial ( ) Importante|

## 3.4 REGRAS DE NEGÓCIO
|RN01- O cliente terá 7 dias de teste gratuito para os recursos da plataforma|
| ---------------- |
|*Prioridade:* ( x ) Desejável ( ) Essencial ( ) Importante|

|RN02- O estudante deverá efetuar o quiz para acessar o conteúdo da plataforma|
| ---------------- |
|*Prioridade:* ( x ) Desejável ( ) Essencial ( ) Importante|


# 4 DIAGRAMAS DE CASOS DE USO
![alt text](https://github.com/pjuliaa/Imagens/blob/main/Captura%20de%20tela%202022-11-16%20220722.png)

# 5 REFERENCIAS
1- https://www.markdownguide.org/cheat-sheet/









