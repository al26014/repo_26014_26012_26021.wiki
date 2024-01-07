# Desenvolvimento da Sprint 2

Destacam-se dois casos de uso de extrema importância e alta prioridade, pois desempenham papéis fundamentais no funcionamento e eficácia do projeto, impactando diretamente na experiência do utilizador. Esses casos são:

* UC1.6 - Consultar Reserva
* UC3.4 - Registar Atividades de Manutenção

## UC1.6 - Consultar Reserva

### Narrativa do caso de uso 1.6

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Log-in no sistema| Caso o log-in seja inválido, é oferecido ao utilizador a habilidade de alterar a sua palavra-passe|
|2| Insere número de reserva| Caso o número da reserva seja inválido, irá ser verificada as reservas a partir da informação do estudante|
|3| Verifica detalhes de reserva||

### User Stories do caso de uso 1.6

* US 1.6.1: Como estudante, quero puder ter acesso à minha reserva a partir da internet a qualquer dado momento.

### Critérios para aceitação do caso de uso 1.6

* 1 - Log-in no sistema: O sistema terá de verificar corretamente se a informação de log-in registada sobre o cliente e o log-in submetido são iguais. 
* 2 - Insere número de reserva: O número de reserva, em caso de estar errado, avisa o estudante à cerca do mesmo.
* 3 - Verifica detalhes de reserva: Após verificar o número da reserva o site irá ter de mostrar de forma correta os detalhes da reserva ao estudante.

## UC 3.4: Registar Atividades de Manutenção

### Narrativa do caso de uso 3.4

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Indicar Pedido| Caso o pedido não exista, serão indicados os pedidos os quais existem para escolher a partir desses|
|2| Função cumprida| Caso haja problemas a guardar a informação respetiva à função cumprida, será inserido na base de dados uma mensagem de erro default|
|3| Materiais utilizados| Caso os materiais utilizados não estejam na base de dados, permita que estes sejam adicinados|
|3| Regista atividade de manuntenção||

### User Stories do caso de uso 3.4

* US 3.4.1: Como técnico, quero poder registar as atividades cumpridas a partir de qualquer tipo de dispositivo.

### Critérios para aceitação do caso de uso 3.4

* 1 - Indicar Pedido: O estudante terá de ser avisado em caso do técnico indicar como feita a sua atividade.
* 2 - Função cumprida: A informação sobre a função cumprida terá ser guardada de forma correta.
* 3 - Materiais utilizados: A lista de materiais utilizados terá de ser guardada de forma correta.
* 4 - Regista atividade de manuntenção: A atividade de manuntenção irá ser registada, guardando dentro desta mesma a função e os materiais utilizados.

# Mockup Interface

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/5f4b9ca0-bef5-49c4-aa58-3dd9d743dfe6)

## Mockup para UC1.6

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/42d4b62c-2981-408c-beea-0c6c5beaa867)


## Mockup para UC3.4

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/95f25828-98af-49c9-a5b1-079e3a456ad7)


# Diagrama de Sequência: UC3.4 - Registar Atividades de Manutenção

![sprint6](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/f2d3176b-ef31-48b1-b0b6-deb929de1fc5)


[[Regressar ao home|Home]]