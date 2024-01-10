# Sistema de Agendamento de Reservas de Hotel

## Visão Geral
Este sistema permite que usuários façam, modifiquem e cancelem reservas de hotel, enquanto fornece aos gerentes de hotel ferramentas para gerenciar a disponibilidade de quartos e reservas.

## User Stories

### Para Usuários
1. **Como um usuário,** eu quero criar uma conta e fazer login, para que eu possa acessar minhas informações pessoais e reservas.
2. **Como um usuário,** eu desejo visualizar a lista de hotéis disponíveis, para que eu possa escolher um hotel que atenda às minhas necessidades.
3. **Como um usuário,** eu quero buscar hotéis por localização, data e tipo de quarto, para encontrar opções que se encaixem nos meus planos de viagem.
4. **Como um usuário,** eu desejo fazer reservas de quartos de forma fácil, para garantir minha estadia no hotel escolhido.
5. **Como um usuário,** eu preciso ser capaz de visualizar, modificar e cancelar minhas reservas, para gerenciar minhas viagens de forma eficiente.

### Para Gerentes de Hotel
1. **Como um gerente de hotel,** eu quero adicionar e gerenciar informações sobre meu hotel, para que os hóspedes possam encontrar todas as informações necessárias.
2. **Como um gerente de hotel,** eu preciso atualizar a disponibilidade dos quartos, para refletir as mudanças em tempo real.
3. **Como um gerente de hotel,** eu desejo ter acesso a relatórios de reservas e ocupação, para melhor planejar e gerenciar o hotel.

## Requisitos Não Funcionais (Narrados como User Stories)
1. **Como um desenvolvedor,** eu quero garantir que o sistema seja seguro e proteja os dados pessoais dos usuários.
2. **Como um administrador de sistemas,** eu preciso que o sistema suporte até 10.000 usuários simultâneos sem degradar o desempenho.
3. **Como um usuário,** eu espero que o sistema responda rapidamente, idealmente em menos de 2 segundos, para buscas e reservas.
4. **Como um usuário,** eu desejo uma interface intuitiva e fácil de usar, para que eu possa realizar minhas tarefas sem dificuldades.

## Regras de Negócio
1. **Reservas** são possíveis apenas quando há disponibilidade.
2. **Taxa de reserva** é cobrada e reembolsável se o cancelamento ocorrer até 48 horas antes do check-in.
3. **Preços dos quartos** variam de acordo com a temporada e a antecedência da reserva.
4. **Cancelamentos** com menos de 48 horas de antecedência não são reembolsáveis.

## Tecnologias Utilizadas
- **Back-end:** Node.js, Express
- **Front-end:** React
- **Banco de Dados:** MongoDB
- **Servidor:** AWS
