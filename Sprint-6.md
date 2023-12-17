# Desenvolvimento da Sprint 2

Destacam-se dois casos de uso de extrema importância e alta prioridade, pois desempenham papéis fundamentais no funcionamento e eficácia do projeto, impactando diretamente na experiência do utilizador. Esses casos são:

* UC1.6 - Consultar Reserva
* UC3.4 - Registar Atividades de Manutenção

## UC1.6 - Consultar Reserva

### Narrativa do caso de uso 1.6

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Log-in no sistema| Log-in inválido|
|2| Insere número de reserva| Número de reserva inválido|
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
|1| Verifica Pedidos| Não existem pedidos|
|2| Marca data de manutenção| Data indisponível|
|3| Regista atividade de manuntenção||

### User Stories do caso de uso 3.4

* US 3.4.1: Como técnico, quero poder registar as atividades a partir de qualquer tipo de dispositivo.

### Critérios para aceitação do caso de uso 3.4

* 1 - Verifica Pedidos: Os pedidos têm todos de ser apresentados e seguindo a ordem cronológica
* 2 - Marca data de manutenção: O site terá de apresentar um calendário para marcar a data da manutenção.
* 3 - Regista atividade de manuntenção: Se a data estiver disponível a manutenção será registada e o estudante será informado acerca do mesmo.

# Mockup Interface

![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/5f4b9ca0-bef5-49c4-aa58-3dd9d743dfe6)

## Mockup para UC1.6



## Mockup para UC3.4



# Diagrama de Sequência: UC3.4 - Registar Atividades de Manutenção

[[Regressar ao home|Home]]