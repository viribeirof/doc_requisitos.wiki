   #  1 introdução

O objetivo desta especificação é definir com clareza e precisão as funcionalidades e restrições que terá o sistema a ser desenvolvido, o STACI (Sistema de Transporte Aéreo de Cargas Industriais), e é direcionado à equipe de desenvolvimento de software. Este documento será utilizado e verificado por todas as pessoas envolvidas na elaboração deste sistema, por isso está sujeito a modificações durante sua elaboração até a obtenção de sua aprovação. Assim que isso acontecer, o documento servirá de base para a equipe de desenvolvimento construir o sistema.
O sistema a ser construído tem como objetivo melhorar a forma como o sistema é operado atualmente e aumentar a quantidade de benefícios obtidos com ele. Desta forma, o sistema visa controlar todas as operações desenvolvidas pela transportadora de modo a controlar registros de aviões como datas e horários de voos, cargas suportadas, fabricantes, manutenções; dados sobre empregados e equipes de manutenções; e informações sobre pilotos e modelos de aviões autorizados e dentre outros serviços e regras de negócio necessários da GoAir.

 ## 1.1 Requisitos funcionais

Na sequência, são apresentadas as funções do produto (requisitos funcionais), bem como a classificação de suas prioridades em relação aos subsistemas do STACI.

###  1.1.1. *Lista de funções do subsistema Gerenciar informações de aviões*

| **Código** | **Requisito** | **Prioridade** |
| ----------- | ----------- | ----------- |
| RF01| O sistema deve permitir o cadastro de voos. | [x] Essencial [ ] Desejável [ ] Opcional |
| RF02| O sistema deve permitir o cadastro de fabricante.| [x] Essencial [ ] Desejável [ ] Opcional |
| RF03| O sistema deve permitir a listagem de manutenção.| [x] Essencial [ ] Desejável [ ] Opcional |

Quadro 1 – Descrição das funções do subsistema Gerenciar informações de aviões

 ### 1.1.2 *Lista de funções do subsistema Gerenciar informações de empregados*

| **Código** | **Requisito** | **Prioridade** |
| ----------- | ----------- | ----------- |
| RF09| O sistema deve permitir o cadastro de empregados.| [x] Essencial [ ] Desejável [ ] Opcional |
| RF10| O sistema deve permitir a listagem de empregados.| [x] Essencial [ ] Desejável [ ] Opcional |

Quadro 2 – Descrição das funções do subsistema Gerenciar informações de empregados

### 1.1.3 *Lista de funções do subsistema Gerenciar informações de pilotos*

| **Código** | **Requisito** | **Prioridade** |
| ----------- | ----------- | ----------- |
| RF11| O sistema deve permitir o cadastro de pilotos. | [x] Essencial [ ] Desejável [ ] Opcional |
| RF12| O sistema deve permitir o cadastro de modelos. | [x] Essencial [ ] Desejável [ ] Opcional |
| RF13| O sistema deve permitir a listagem de pilotos.. | [x] Essencial [ ] Desejável [ ] Opcional |

Quadro 3 – Descrição das funções do subsistema Gerenciar informações de pilotos

## 1.2 Requisitos não funcionais

Na sequência, são apresentados os requisitos não funcionais que representam declarações sobre a qualidade do comportamento do software ou, até mesmo, restrições sobre como ele produz um resultado desejado.

### 1.2.1 *Requisitos de software*

|**Requisito** | **Prioridade** |
| ----------- | ----------- | 
| SGBD | MySQL, versão 8.0 ou superior. | 
| Linguagem de programação| Linguagem Java. | 

Quadro 4 – Descrição dos requisitos não funcionais de software

### 1.2.2 *Requisitos de segurança*

|**Requisito** | **Prioridade** |
| ----------- | ----------- | 
| Controle de acesso | O sistema deve ter o controle de acesso por usuário/subsistema. | 

Quadro 5 – Descrição dos requisitos não funcionais de segurança

## 1.3 Requisitos de negócio

Na sequência, são apresentadas os requisitos de negócio responsáveis por descrever as declarações que definem ou restringem aspectos de negócio e que deverão ser implementadas pelo sistema proposto.

| **Código** | **Requisito** | **Descrição** |
| ----------- | ----------- | ----------- |
| RN01| Manutenção única | A manutenção de um avião pode ser realizada somente por uma equipe de cada vez. |
| RN02| Carga máxima | Os aviões de carga somente realizarão os voos quando possuírem a quantidade de carga para transporte igual a sua carga máxima. |
| RN03 | Manutenção preventiva | Todo avião deve receber uma checagem preventiva todo mês para conferência do seu estado geral. |

Quadro 6 – Descrição das regras de negócio
