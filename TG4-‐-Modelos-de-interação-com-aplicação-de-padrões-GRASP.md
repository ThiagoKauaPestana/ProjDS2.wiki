# TG4 - Modelos de interação com aplicação de padrões GRASP

## Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema, Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

Considerando o caso de uso que especifiquei no TG1 – Aceitar Pedido, construí este diagrama de sequência de projeto utilizando a videoaula do professor como base para aplicar o padrão GRASP.    

![image](https://github.com/user-attachments/assets/0aad1a9d-b9f4-4c7a-ad90-a3feabceb56d)  


## Descreva como os padrões foram aplicados e o motivo de sua utilização.  

### Utilizei três padrões GRASP: Controlador, Criador e Especialista na Informação.

#### Controlador
O padrão Controller foi aplicado por meio da classe ctlPedido, que atua como intermediária entre a interface do usuário (telaPedido) e as regras de negócio. Essa classe é responsável por coordenar as ações do caso de uso, como a verificação de estoque, a criação do objeto Pedido e o acionamento da produção na cozinha. Isso centraliza o controle da lógica de aplicação e evita que a interface (telaPedido) contenha responsabilidades de domínio.

Motivo da aplicação: 
facilita a reutilização e a manutenção, separando claramente a interface da lógica de negócio.

#### Criador
A responsabilidade de criação do objeto Pedido foi atribuída à classe ctlPedido, pois ela possui as informações necessárias para criar a instância e já está fortemente relacionada ao processo. A criação é realizada na mensagem 6: criarPedido.

Motivo da aplicação: 
O padrão Creator recomenda que a criação de um objeto seja feita por uma classe que possui ou usa fortemente esse objeto. Isso promove coesão e evita dependências desnecessárias.

#### Especialista na Informação
A verificação de disponibilidade no estoque é delegada ao objeto Estoque, que é o especialista em manter e fornecer dados sobre os itens disponíveis. Da mesma forma, a responsabilidade de produzir o pedido é atribuída à Cozinha, especialista no processo de preparação.

Motivo da aplicação: 
O uso do Information Expert permite que as responsabilidades sejam atribuídas aos objetos que possuem as informações necessárias, garantindo coesão e baixo acoplamento.