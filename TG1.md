# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso​

​NOME: Thiago Kaua Pestana do Amaral.  
RA: 10420686

## Cenário de negócio / Concepção:​

### ​Sistema Pizzaria
<img src="https://github.com/user-attachments/assets/dc999786-77c6-4bbd-a868-3235438497cf"
width="150px">
(Imagem gerada por inteligência artificial)

### O problema ou oportunidade percebida;​

Muitas pizzarias, especialmente as de pequeno e médio porte, não possuem um sistema eficiente para gerenciar pedidos, entregas e controle de estoque. 
A falta de uma plataforma integrada faz com que atendentes tenham dificuldades para organizar pedidos, evitar erros e tomar decisões estratégicas. 
A razão ou justificativa para esta demanda, Pensando nisso, Nossa equipe tomou a iniciativa de desenvolver um sistema que facilite a interação entre os diferentes atores envolvidos, com o objetivo de otimizar o funcionamento da pizzaria. Além disso, o sistema foi concebido visando sua comercialização para redes de pizzarias.;​

### Problemas comuns incluem: 

- Pedidos desorganizados chegando por múltiplos canais (WhatsApp, telefone e etc.). 
- Falta de controle sobre o estoque, levando a desperdícios ou à venda de pizzas sem ingredientes disponíveis. 
- Erros em pedidos personalizados, que poderiam ser melhor registrados por um sistema. 
- Dificuldade na gestão de entregas e escolha de motoboys. 
- Falta de um histórico detalhado de vendas para análise e planejamento. 

Razão e Justificativa desta demanda:

- Melhor organização e controle dos pedidos: Permitir que o atendente aceite, edite e priorize pedidos, garantindo um fluxo eficiente. 
- Redução de erros e retrabalho: Com um sistema integrado, a comunicação entre atendente, cozinha e entrega será mais clara. 
- Maior controle sobre o estoque: O atendente pode verificar e confirmar a baixa de ingredientes conforme os pedidos são feitos. 
- Decisões estratégicas baseadas em dados: O sistema pode gerar relatórios financeiros e operacionais. 
- Mais autonomia para a pizzaria: Reduzindo a dependência de aplicativos de entrega terceirizados, que cobram altas taxas. 

### A descrição sucinta do produto de software que será produzido;​

O sistema será uma plataforma web integrado juntamente com WhatsApp e telefone por exemplo, para pizzarias, permitindo que o atendente tenha controle total sobre pedidos, estoque, entregas e relatórios financeiros. 

### Identifique os clientes, usuários e demais envolvidos/impactados com o produto;​

- Cliente (Empresa que adquirir o sistema)
- Usuários (Quem irá utilizar o sistema no dia a dia) 

### Exemplo:
- Atendentes: Responsáveis por aceitar pedidos, gerenciar estoque e acompanhar entregas. 
- Cozinheiros: Acessam o sistema para visualizar e atualizar o status dos pedidos. 
- Motoboys: Recebem instruções de entrega e podem atualizar o status do pedido. 
- Gerentes/donos: Utilizam os relatórios financeiros para tomar decisões estratégicas. 


### Identifique os principais critérios de qualidade para o produto.  
​
✔ Facilidade de Uso: Interface intuitiva para que atendentes possam usar sem necessidade de treinamento complexo.     
✔ Automação com Controle Manual: O sistema automatiza sugestões, mas o atendente tem o poder de decisão final.   
✔ Integração com Pagamentos e Entregas: Suporte para Pix, cartão de crédito/débito e integração com aplicativos de entrega.   
✔ Segurança e Estabilidade: Proteção de dados dos clientes e garantia de funcionamento em horários de pico.   
✔ Flexibilidade para Personalização: Permite ajustes manuais, como alterar pedidos, escolher motoboys e decidir quando gerar relatórios.   
✔ Suporte e Atualizações Constantes: Sistema em evolução para atender novas necessidades das pizzarias.   
​

## Modelo de caso de uso:​


### Identificar casos de uso de negócio por ator (cumprir metas do usuário);​

Atendente – Gerencia pedidos, estoques e relatórios financeiros.
Cozinheiro – Visualiza e prepara os pedidos.
Motoboy – Realiza entregas e atualiza o status dos pedidos.
Gerente – Acompanha relatórios e define estratégias.
Cliente Final – Faz pedidos e recebe as pizzas.

### Descrever os casos de uso de forma resumida;​

Atendente
- Aceitar Pedido → O atendente visualiza pedidos recebidos e decide se aceita ou recusa.
- Editar ou Cancelar Pedido → O atendente pode modificar ou cancelar pedidos antes de serem preparados.
- Gerenciar Estoque → O sistema sugere a baixa de ingredientes, mas o atendente confirma a alteração.
- Definir Prioridade de Produção → O atendente pode marcar pedidos como urgentes.
- Escolher Motoboy para Entrega → O sistema sugere um entregador, mas o atendente pode selecionar outro.
- Gerar Relatório Financeiro → O sistema compila dados financeiros, mas o atendente decide se quer visualizar o relatório completo.
- Ativar Promoções → O atendente pode configurar promoções manuais ou aceitar sugestões do sistema.

Cozinheiro
- Visualizar Pedidos em Tempo Real → O cozinheiro recebe uma lista dos pedidos aceitos pelo atendente.
- Marcar Pedido como Pronto → Após a preparação, o cozinheiro atualiza o status do pedido para "Pronto".
- Notificar Finalização do Pedido → O sistema informa ao atendente que o pedido está pronto para retirada ou entrega.

Motoboy
- Receber Rota de Entrega → O motoboy vê o endereço do cliente e a rota sugerida pelo sistema.
- Atualizar Status da Entrega → O motoboy pode marcar um pedido como “Em Rota” ou “Entregue”.

Gerente
- Analisar Relatórios Financeiros → O gerente pode visualizar métricas detalhadas de vendas, estoque e despesas.
- Acompanhar Performance da Equipe → O sistema exibe o tempo médio de atendimento e entrega de pedidos.
- Planejar Compras e Estoque → Com base no histórico de pedidos, o sistema sugere reposição de insumos.

Cliente Final
- Fazer Pedido Online → O cliente pode realizar pedidos pelo site, WhatsApp ou aplicativo.
- Receber Atualizações sobre o Pedido → O cliente recebe notificações sobre o status do pedido.
- Avaliar o Atendimento → O cliente pode dar uma nota e feedback sobre o serviço.

### Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;​

### *Especificação na Pasta TG1 do Repositório*

### Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1
![image](https://github.com/user-attachments/assets/fde97d24-1053-418c-b876-740f13fefdce)


​
