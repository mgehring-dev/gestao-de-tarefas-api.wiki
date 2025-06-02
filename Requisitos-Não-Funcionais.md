é necessário entregar uma documentação técnica detalhando as decisões
arquiteturais e um conjunto de testes automatizados

![image](https://github.com/user-attachments/assets/358e5e9d-9656-40c6-bff4-dd5f01dbc3a6)

Modelo inicial:

![image](https://github.com/user-attachments/assets/5f442590-5f56-4731-9608-6f944b45279b)
Modelo final:

![image](https://github.com/user-attachments/assets/148039d7-c907-485e-a8a7-8b550f9ee85a)

## Linguagem de programação
C# e .NET
## Padrão arquitetural
Estou entre MVC ou Clean Architecture

# Monolito modular
Cada modulo deve se comunicar apenas por interfaces públicas ou contratos de integração

# Princípios SOLID
S – Single Responsibility Principle: Divida responsabilidades. Por exemplo, OrderService cuida do processamento de pedidos, não do envio de e-mails.
O – Open/Closed Principle: Crie abstrações para extensibilidade (IOrderRepository, INotificationService).
L – Liskov Substitution Principle: Use interfaces que respeitam contratos esperados.
I – Interface Segregation: Interfaces pequenas e específicas. Ex: IEmailSender, ISmsSender ao invés de um INotificationSender com 10 métodos.
D – Dependency Inversion: Camada de domínio depende de abstrações, não de implementações. Use interfaces e injeção de dependência.

## Banco de dados
SQL Server