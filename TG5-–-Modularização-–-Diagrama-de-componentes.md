# TG5 – Modularização – Diagrama de componentes

## Uso do diagrama de componentes para representar módulos/componentes do sistema.

- Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o
motivo de um componente estar conectado a outro.

![image](https://github.com/user-attachments/assets/beaea67b-572b-4b56-9dce-157e5a2795df)

### Banco de Dados - SGBD

- Conectado ao PDV e ao Estoque que são sistemas independentes que necessitam de um banco para guardar informações da venda e também da quantidade de estoque disponível para o PDV 

### Ponto de Venda - PDV

- Conectado a interface de pagamento (Sistema independente)

### App Motoboy - (Ifood, 99 e etc)

- O Sistema de PDV consome a API do IFood para receber pedidos.


