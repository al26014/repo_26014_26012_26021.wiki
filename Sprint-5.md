# Desenvolvimento da Sprint

Destacam-se dois casos de uso de extrema importância e alta prioridade, pois desempenham papéis fundamentais no funcionamento e eficácia do projeto, impactando diretamente na experiência do utilizador. Esses casos são:

* UC1.2 - Fazer Reserva
* UC2.2 - Analisar Reservas

## UC1.2 - Fazer Reserva

### Narrativa de Caso de Uso 1.2

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Envia Dados Pessoais | Caso os dados pessoais não sejam enviados com sucesso, ele pede ao utilizador para os enviar outra vez|
|2| Indica check-in | Caso a data de check-in seja indisponível, o utilizador será pedido para a selecionar outro dia|
|3| Indica check-out| Caso a data de check-out seja indisponível, o utilizador será pedido para a selecionar outro dia|
|4| Realiza Pedido||

### User Stories de Caso de Uso 1.2
- US 1.2.1: Como estudante, quero marcar a minha estadia na residência para uma data específica.

### Critérios para aceitação do Caso de Uso 1.2
* 1 - Envia Dados Pessoais: Os dados têm de ser enviados de forma correta.
* 2 - Indica check-in: Para realizar check-in terá de ser apresentado ao estudante as datas disponíveis.
* 3 - Indica check-out: Após indicar o check-in será premitido que o estudante indique a data de check-out desejada.
* 4 - Realiza Pedido: -Após revisto o pedido, o sistema deverá permitir que o estudante realize o pedido.
                      -Ao confirmar a reserva o estudante deve receber uma confirmação, caso não haja vagas, o sistema deve notificar o estudante. 

## UC 2.2: Analisar Reserva

### Narrativa de Caso de Uso 2.2

| Número de passo | Fluxo Principal | Fluxo Alternativo | 
|-----------------|--------------|------------|
|1| Analisa informação de possível residente| Caso a informação não esteja correta, informar o estudante que é necessária uma correção|
|2| Verifica data check-in | Caso a data esteja ocupada, informar o estudante sobre o tal|
|3| Verifica data check-out| Caso a data esteja ocupada, informar o estudante sobre o tal|
|4| Regista reserva | |
|5| Realiza análise de reservas | |

### User Stories de Caso de Uso 2.2
- US 2.2.1: Como proprietário, quero analisar e gerir as reservas feitas pelos estudantes. 

### Critérios para aceitação do Caso de Uso 2.2
* 1 - Analisa informação de possível residente: O proprietário deve poder visualizar os dados pessoais e detalhes da reserva.
* 2 - Verifica data check-in: O proprietário deve poder verificar a data de check-in indicada pelo estudante.
* 3 - Verifica data check-out:  O proprietário deve poder verificar a data de check-out indicada pelo estudante.
* 4 - Regista reserva: Após analisar a reserva o proprietário deve poder registar a reserva, confirmando-a.
* 5 - Realiza análise de reservas: O proprietário deve poder realizar relatórios sobre as reservas para análises futuras.

# Mockup Interface
![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/2c2a57f7-b661-489d-bdf8-85c2e4e906b7)

## Mockup para UC1.2
![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/484d3579-08ea-432a-8957-7b399ba844fc)


## Mockup para UC2.2
![image](https://github.com/al26014/repo_26014_26012_26021/assets/120597526/12fe029c-1bee-4136-a863-b7e50bc9abfd)

# Diagrama de Estado: UC1.2 - Fazer Reserva
![Diagrama](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/db832d96-d950-4766-9ba1-8e3151461935)

