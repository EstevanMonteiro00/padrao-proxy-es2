# Padrão de Desenvolvimento — Proxy

**Faculdade:** Senac Pelotas  
**Disciplina:** Engenharia de Software II  
**Professor:** Wagner Loch  
**Aluno:** Estevan Monteiro  
**Categoria:** Padrões Estruturais  

## 1. Introdução

O Proxy é um padrão de desenvolvimento estrutural que utiliza um objeto intermediário para controlar o acesso a outro objeto. Ele permite realizar verificações e executar ações antes ou depois de encaminhar uma solicitação ao objeto real.

## 2. História: O barbeiro que não conseguia trabalhar

### Personagem e cenário

Pedro é um barbeiro que possui sua própria barbearia. No início, ele atendia poucos clientes e conseguia organizar seus horários e realizar os cortes sem dificuldades.

### O problema

Com o crescimento da barbearia, cada vez mais clientes começaram a aparecer. Alguns tinham horário marcado, enquanto outros chegavam sem agendamento.

Pedro precisava interromper os cortes constantemente para conferir os horários e verificar quem poderia ser atendido. Isso provocava atrasos e prejudicava a qualidade do atendimento.

### A tentativa ingênua

Pedro tentou resolver o problema utilizando uma agenda e conferindo pessoalmente cada solicitação de atendimento.

Porém, conforme a quantidade de clientes aumentava, as interrupções continuavam acontecendo. Ele precisava dividir sua atenção entre os cortes e a organização dos agendamentos.

### A virada

Pedro decidiu contratar um recepcionista. A partir desse momento, os clientes passaram a solicitar atendimento diretamente ao recepcionista.

O recepcionista verificava os agendamentos e encaminhava ao barbeiro apenas os clientes autorizados. Quando alguém não possuía horário disponível, o próprio recepcionista orientava o cliente.

Assim, Pedro conseguiu continuar realizando seu trabalho sem interrupções desnecessárias.

### A revelação

O recepcionista representa o padrão Proxy, pois atua como um intermediário entre o cliente e o barbeiro.

Ele recebe a mesma solicitação de atendimento que anteriormente era recebida pelo barbeiro, verifica se o acesso é permitido e, quando autorizado, encaminha a solicitação ao responsável pelo serviço.

O barbeiro continua realizando sua função original, sem precisar assumir a responsabilidade pelo controle de acesso.

### A moral

Assim como na barbearia, no desenvolvimento de software podemos utilizar um intermediário para controlar o acesso a determinado objeto ou recurso.

O Proxy é útil quando precisamos verificar permissões, controlar acessos ou adicionar comportamentos sem modificar diretamente o objeto real.

Entretanto, quando não existe necessidade de controle adicional, essa camada intermediária pode aumentar desnecessariamente a complexidade do sistema.

## 3. Relação entre a história e o padrão

| Elemento da história | Elemento do padrão Proxy |
|---|---|
| Cliente da barbearia | Cliente do sistema |
| Contrato de solicitação de atendimento | Interface comum (Subject) |
| Barbeiro | Objeto real (Real Subject) |
| Recepcionista | Proxy |
| Verificação dos agendamentos | Controle de acesso |
| Encaminhamento do atendimento autorizado | Delegação da solicitação ao objeto real |
| Recusa de atendimento não autorizado | Bloqueio de acesso |

## 4. Sem Proxy e com Proxy

### Sem Proxy

Os clientes solicitam atendimento diretamente ao barbeiro. Ele precisa interromper seu trabalho para verificar os agendamentos e controlar o acesso ao serviço.

### Com Proxy

O recepcionista recebe as solicitações, verifica os agendamentos e encaminha apenas os atendimentos autorizados ao barbeiro.

Dessa forma, o controle de acesso fica separado da execução do serviço.

## 5. Aplicações no desenvolvimento de software

- **Proxy de proteção:** controla o acesso a recursos conforme as permissões do usuário.
- **Proxy virtual:** adia a criação ou o carregamento de objetos até que sejam necessários.
- **Proxy remoto:** representa um objeto localizado em outro servidor.
- **Proxy de cache:** armazena resultados para evitar operações repetidas.

A história da barbearia representa principalmente o Proxy de proteção.

## 6. Pontos fortes

- Permite controlar o acesso ao objeto real.
- Separa responsabilidades.
- Pode melhorar a segurança do sistema.
- Permite adicionar verificações sem alterar o objeto real.
- Pode evitar solicitações desnecessárias.

## 7. Pontos fracos

- Adiciona uma camada intermediária ao sistema.
- Pode aumentar a complexidade da implementação.
- Pode gerar atrasos no processamento das solicitações.
- Pode ser desnecessário em sistemas simples.

## 8. Conclusão

O padrão Proxy permite controlar o acesso a um objeto por meio de um intermediário. Na história apresentada, o recepcionista assume a responsabilidade de verificar os agendamentos, permitindo que o barbeiro se concentre na realização dos cortes.

Esse padrão demonstra como a separação de responsabilidades pode contribuir para a organização, a segurança e a manutenção de um sistema.

## 9. Referências

- Refactoring Guru. Proxy. Disponível em: https://refactoring.guru/pt-br/design-patterns/proxy
- GAMMA, Erich et al. Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley, 1994.

## 10. Fontes das imagens

Todas as ilustrações da apresentação foram produzidas com auxílio do ChatGPT (OpenAI), em formato vetorial, especificamente para representar a história da barbearia e o padrão Proxy.

## 11. Apresentação

[Acessar os slides em PDF](./apresentacao-proxy.pdf)
