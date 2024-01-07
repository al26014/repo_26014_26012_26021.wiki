# Modelo de Casos de Uso

## Diagrama de caso de uso de pedidos de reserva (UC1)
![UC1](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/1abe9400-b173-4d4a-aaff-ed704d783137)

Descrição de cada caso de uso:
* UC1.1: Login - Para aceder a qualquer recurso no site, deve ter conta e fazer login.
* UC1.2: Fazer Reserva - Permite que o estudante se registe utilizando os seus dados, depois poderá escolher as suas datas de check-in e check-out, após a reserva estar concluída será atríbuido um código à reserva.
* UC1.3: Cancelar Reserva - Permite que o estudante cancele uma reserva existente a partir do código desta.
* UC1.4: Modificar Reserva - Permite que o estudante modifique uma reserva existente através do seu código, podendo alterar apenas as partes desejadas.
* UC1.5: Realizar Pagamento - Permite que o estudante escolha um método de pagamento (MBWAY, Transferência bancária, Cartão VISA, etc.)  para pagar pelas reservas e pedidos de manutenção realizados.
* UC1.6: Consultar Reserva - Permite que o estudante consulte detalhes da reserva existente a partir do código de reserva.

## Diagrama de caso de uso de gestão de reservas (UC2)
![Captura de ecrã 2023-11-05 191506](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/9b717868-561b-47e6-ac24-9c82ca6c8d5b)

Descrição de cada caso de uso:
* UC2.1: Login - Para aceder a qualquer recurso no site, deve ter conta e fazer login.
* UC2.2: Analisar Reservas - Permite que o proprietário analise as solicitações de reserva antes de tomar ações.
* UC2.3: Verificar Disponibilidade - Permite que o proprietário verifique a disponibilidade de quartos.
* UC2.4: Gerenciar Check-in - Permite que o proprietário registe o check-in de estudantes na residência.
* UC2.5: Gerenciar Check-out - Permite que o proprietário registe o check-out de estudantes na residência.
* UC2.6: Receber Pagamento - O proprietário recebe o pagamento efetuado pelo estudante.

## Diagrama de caso de uso de manutenção e gestão dos serviços de excelência (UC3)
![UC3](https://github.com/al26014/repo_26014_26012_26021/assets/121576969/8e9159aa-c478-4148-bf89-b355139fd1b7)


Descrição de cada caso de uso:
* UC3.1: Login - Para aceder a qualquer recurso no site, deve ter conta e fazer login.
* UC3.2: Receber Solicitações de Manutenção - Permite que o técnico receba e gerencie solicitações de manutenção dos estudantes ou do proprietário.
* UC3.3: Atender Solicitações de Manutenção - Permite que o técnico veja detalhes das solicitações de manutenção.
* UC3.4: Registar Atividades de Manutenção - Permite que o técnico registe todas as atividades de manutenção realizadas, isto inclui os detalhes sobre o trabalho realizado e quais materiais foram utilizados e a quantidade dos mesmos.
* UC3.5: Receber Solicitações de Serviços de Excelência - Permite que o técnico receba e gerencie solicitações de de serviços de excelência dos estudantes.
* UC3.6: Programar e Executar Serviços de Excelência - Permite que o técnico programe e execute os serviços de excelência solicitados.
* UC3.7: Receber Pagamento - O técnico recebe o pagamento efetuado pelo estudante.

## Regras de Negócio
* RN.01 - Regras de comportamento dos estudantes durante a estadia na residência.

* RN.02 - Pagamento das mensalidades deve ser efetuado até ao último dia de cada mês, caso haja atraso no pagamento multas poderão ser aplicadas.

* RN.03 - O acesso ao website e às informações da residência é restrito a estudante e pessoal autorizado.

* RN.04 - O pagamento da manutenção ao técnico só é efetuado após a realização do trabalho.

* RN.05 - Estudantes podem cancelar reservas sem custos até um determinado prazo antes do check-in, caso estas sejam canceladas após esse prazo custos de cancelamento serão aplicados. 

## Requisitos Não Funcionais

* RNF.01: O sistema deve ser capaz de responder dentro de 2 segundos, garantindo uma resposta rápida aos usuários. 

* RNF.02: Os dados pessoais e financeiros dos usuários devem ser protegidos e cumprir as regulamentações de privacidade. 

* RNF.03: O serviço deve estar disponível 24 horas por dia, 7 dias por semana. 

* RNF.04: O sistema deve ser intuitivo e de fácil utilização.

* RNF.05: O sistema deve ser capaz de lidar com picos de demanda durante períodos de alta temporada.

## Pressupostos e Restrições 

PR.01 - Haverá um número suficiente de residências disponíveis para aluguel por parte dos proprietários ou parceiros imobiliários.

PR.02 - Não existirão problemas financeiros do lado do estudante, assegurando que este consiga pagar pelo alojamento.
 
PR.03 - Há uma restrição orçamentária que afeta o investimento disponível para desenvolvimento da plataforma e suporte ao cliente.
 
PR.04 - Haverá uma comunicação eficaz com os proprietários das residências para garantir a precisão das informações nas listagens.


[[Regressar ao home|Home]]