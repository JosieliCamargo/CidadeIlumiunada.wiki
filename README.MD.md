1. Introdução:
  O projeto Cidade Iluminada nasceu com a visão de aprimorar o progresso da iluminação pública, trazendo à melhoria da qualidade de vida dos cidadãos, além de fortalecer a conexão dos usuários com os administradores da rede pública. 
  Os usuários têm um papel de grande valia, pois irão enviar  feedbacks do serviço e também especificar pontos na cidade que não têm ou  precisam de iluminação. 
 Já os órgãos terão uma visão exclusiva do mapa da cidade em tempo real, com todos os pontos de iluminação e indicadores de qualidade.
 Além da inclusão no objetivo 11 da agenda 2030 da ODS: Cidades e comunidades sustentáveis. O projeto também se inclina para a percepção  de cidades inteligentes, uma vez que adota um estilo inovador de governança colaborativa. 

a) Motivação:  Não é de hoje que a segurança é uma preocupação de todos, quem não se sente inseguro em passar por vias com pouca iluminação? , ou pior, sem nenhuma iluminação ?
Pensando nisso, as alunas Josieli Camargo e Rhaísa Soares, alunas no curso de análise e desenvolvimento de sistemas da faculdade Cesusc, criaram o projeto Cidade Iluminada. Este projeto foi idealizado para o aperfeiçoamento das questões de segurança e expansão de cidades inteligentes. 

b)  Business Model Canvas: 


![Modelcanvas](https://github.com/JosieliCamargo/imagens/blob/main/1.png)

Segmento de Clientes: Órgãos públicos, população em geral.

Relacionamento com Clientes: Ferramentas de atendimentos (site e app), priorizar o melhor atendimento ao cliente. 

Canais: Os canais usados serão o site e o aplicativo. 

     Proposta de Valor: Para o órgão público: Auxiliar no mapeamento da iluminação 
      pública, podendo assim verificar pontos que estejam sem iluminação.

     Para a população: Aplicativo para inserir informações (ex: fotos e endereço) caso         
                                    algum ponto não tenha luz ou luzes de postes estejam estragadas.  

Atividades Principais: 
Desenvolver a Idéia
Aprimorar proposta de valor
Desenvolver a documentação
Modelar o projeto
Definir o Protótipo
Realizar a Implementação
Realizar testes
Definir suporte.  

Recursos Principais:
Físicos: Computadores, internet, etc. 
Intelectual: Patentes, registros, marcas, dados.
Humanos: Desenvolvedores.
Financeiros: Investidores

                                    Tecnologias usadas:
React, NodeJS, React Native, MongoDB Atlas. 

Parcerias principais: 
Tester- Márcio 
Órgão público  

Estrutura de custos:
Diretos: Mão de obra.
Indiretos: Depreciação das máquinas, manutenção das máquinas, insumos.
Fixos: Energia elétrica, internet. 
Variáveis: Viagens corporativas – hospedagem, alimentação e transporte, logística. 

                                    Fontes de receitas:
Investidores, prefeituras e órgãos públicos 

c) Visão Geral da Solução:

                       
O propósito da aplicação é desenvolver um sistema intuitivo rápido e de fácil acesso , seu código será proprietário. O software será ratificado em duas partes, uma plataforma web para o órgão público se cadastrar e ter acesso às informações, já o usuário comum além da plataforma web terá disponível um aplicativo mobile. 

A perspectiva do usuário comum é ter acesso a uma plataforma de acesso rápido e fácil, onde ele possa obter informações da rede elétrica, solicitar novos pontos de iluminação e também relatar problemas na rede. 

A perspectiva do órgão público é ter acesso a informações tais como qualidade do serviço e pontos de iluminação que estejam com problema ou até mesmo sem luz em tempo real através de um mapa da cidade. 

Este projeto é uma inspiração para melhoria da iluminação pública nas cidades, nota se que há uma demora significativa na solicitação de pontos de iluminação, e também na resolução de problemas voltados a relatos de falta de luz . Pontos que possuem postes estragados ou até mesmo não possuem iluminação. Pensando em viabilizar uma informação rápida e precisa para o órgão responsável através do mapeamento da cidade, pautando todos os pontos com a iluminação. 
É possível  dessa forma também ter acesso a pontos com baixa iluminação através de sensores de luz. 

Pelo número de integrantes ser pequeno inicialmente o ambiente de trabalho será home office com reuniões semanais, podendo conter 2 ou 3 reuniões presenciais para ajustes. 
O preço final do produto irá passar por mais pesquisas para ser definido. 
 2. Detalhamento do Processo de Desenvolvimento de Software:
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

3. Especificação de Requisitos: Seção que descreve, de forma organizada os 
     itens que  caracterizam a finalidade de uso do sistema, divididos em: 
a) Atores: 
ADM
ÓRGÃO PÚBLICO 
USUÁRIO COMUM 

                                    b) Requisitos Funcionais:

RF 01: O sistema deve permitir a captura de informação externas obtidas pelo 
 mapeamento feito por drone

RF 02: O sistema deve permitir que usuários sejam cadastrados, classificando-os como:
usuário comum ou órgão público 

RF 03: O órgão público poderá avaliar os registros fotográficos, 
submetidos ao sistema, das atividades realizadas pelos usuários 

RF 04: O sistema permitirá ao órgão público o cadastro, 
a edição e exclusão de eventos do sistema ( verificar os eventos) 

RF 05: O sistema deve permitir o cadastro do usuário comum solicitando os seguintes
campos:
NOME COMPLETO:
CPF:
EMAIL:
ENDEREÇO:
DATA NASCIMENTO:

 RF 06: O sistema deve permitir a submissão de registros fotográficos do evento feitos pelo usuário.

RF 07: O sistema deve permitir o cadastro do órgão público solicitando os seguinte
campos:
RAZÃO SOCIAL:
CNPJ:
EMAIL:
ENDEREÇO:

                                   c) Requisitos não Funcionais: 

RNFT 01: O sistema deve ser desenvolvido utilizando plataforma web para o órgão público
 e versão mobile para usuário comum

RNFT 02: O front-end da plataforma web deve ser desenvolvido em React, e o back-end em NodeJS

RNFT 03: O sistema deve armazenar os dados em um banco de dados na nuvem (MongoDB atlas)

RNFT 04:  A interface deve ser agradável e de fácil utilização

RNFT 05: O sistema deve permitir autenticação do sistema com login e senha

RNFT 06: O sistema deve  permitir a redefinição de senha através do email cadastrado

RNFT 07: A versão mobile de ser desenvolvida utilizando React Native


d) Regras de Negócio: 

O software  somente será entregue ao órgão público que realizar o pagamento.
Serão aceitos pagamentos em dinheiro, cartões de crédito, cartão de débito. 
As informações serão atualizadas semanalmente para o órgão público. 
O mapeamento será feito através de drones. 
O software estará de acordo com as leis LGPD e as leis vigentes do seu ramo. 
Tratamento dos dados 
Securidade de dados 
4. Diagramas de Casos de Uso:

![Modelcanvas](https://github.com/JosieliCamargo/imagens/blob/main/use-case.png)



 Seção contendo a relação dos principais processos do sistema.  O diagrama deve ser pensado do ponto de vista do usuário usando o sistema, e deve  consistir em uma unidade funcional coerente. 
5. Referências: 
https://icmcjunior.com.br/desenvolvimento-de-software/?gclid=Cj0KCQiA1NebBhDDARIsAANiDD0eufcjWG7SBogi0KMd4SzErzShQ4OMrSNF8PpKQ9TR6swdmnFNlwIaAv1tEALw_wcB
https://classroom.google.com/c/NDg4NzAyMjA4NzY2/m/NDkwNDk5OTA3OTUw/details
https://classroom.google.com/c/NDg4NzAyMjA4NzY2/m/NTUyMjg3OTkwMDgw/details
https://classroom.google.com/c/NDg4NzAyMjA4NzY2/a/NTQ5NTI2MDMwMTgy/details
https://classroom.google.com/c/NDg2ODQ4NTc0MTEw/m/MzYzNDM2MjE0MjY0/details


