# Desenvolvimento da Sprint 3

Neste desenvolvimento de sprint foram escolhidos dois casos de uso os quais são necessários para um bom uso da plataforma pelo estudante esses sendo:

* UC1.3 - Cancelar Reserva
* UC1.5 - Modificar Reserva

## UC1.3 - Cancelar Reserva

### Narrativa do caso de uso 1.3

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Insere código de reserva que deseja cancelar| Caso o número da reserva seja inválido, irá ser verificada as reservas a partir da informação do estudante|
|2| Reserva cancelada||

### User Stories do caso de uso 1.3

* US 1.3.1: Como estudante, quero puder ter acesso aos códigos de reserva os quais me pertencem a partir da página de cancela de reserva

### Critérios para aceitação do caso de uso 1.3

* 1 - A informação da reserva tem de ser corretamente removida da base de dados
* 2 - O quarto o qual tinha sido reservado tem de voltar a estar disponível

## UC 1.5: Modificar Reserva

### Narrativa do caso de uso 1.5

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Escolhe a reserva que quer modificar| Caso o número da reserva seja inválido, irá ser verificada as reservas a partir da informação do estudante|
|2| Realiza modificação dos dados os quais deseja| Caso a modificação resulte num erro ela irá retornar ao valor anterior|
|3| Dados da reserva são alterados| |

### User Stories do caso de uso 1.5

* US 1.5.1: Como estudante, quero puder modificar apenas certas partes da reserva sem ter de reescrever tudo outra vez

### Critérios para aceitação do caso de uso 1.5

* 1 - A modificação tem de ser corretamente guardada na base de dados
* 2 - A informação prévia da reserva tem de ser removida

# Mockup Interface

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/9cef849a-f1cd-41e9-9d40-cc09c2798e11)

## Mockup para UC1.3

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/b2ee1588-b596-4859-b49a-79412805387a)

## Mockup para UC1.5

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/41d0e0e1-9c24-44e4-bf0d-46c5ac529707)


# Diagrama de Sequência: UC1.3 - Cancelar Reserva

![Captura de ecrã 2024-01-07 180902](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/b73a28dc-3b3a-48e5-a1ff-ad34e2737e53)


## Diagrama de Classes 

![Captura de ecrã 2023-11-19 212625](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/40ee6b45-f7cc-4a5e-a039-71f2e065564d)





[[Regressar ao home|Home]]