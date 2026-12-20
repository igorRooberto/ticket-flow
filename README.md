<h1 align="center">🎟️ Ticket Flow</h1>

<div align="center">

![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.2-brightgreen?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-Build-blue?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square)
![Flyway](https://img.shields.io/badge/Flyway-Migrations-CC0200?style=flat-square)
![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-orange?style=flat-square)

</div>

## Sobre o Ticket Flow

Ticket Flow é uma API REST desenvolvida com Java 21 e Spring Boot para gerir eventos, lotes de bilhetes, reservas e pedidos de forma organizada e segura. O projeto foi pensado para simplificar o fluxo de venda de bilhetes e garantir consistência nas reservas, oferecendo recursos essenciais como:

- Criação e consulta de eventos e respetivos lotes de bilhetes via **[EventController](ticket_flow/src/main/java/com/igor/Ticket_flow/view/controller/EventController.java)** e **[TicketLotController](ticket_flow/src/main/java/com/igor/Ticket_flow/view/controller/TicketLotController.java)**.
- Gestão de reservas e criação de pedidos com **[ReservationController](ticket_flow/src/main/java/com/igor/Ticket_flow/view/controller/ReservationController.java)** e controlo automático de expiração (**[ReservationExpirationScheduler](ticket_flow/src/main/java/com/igor/Ticket_flow/services/ReservationExpirationScheduler.java)**).
- Versionamento de esquema de base de dados com **Flyway** (`V1__create_initial_tables.sql`) e validação de entidades com **PostgreSQL** e **JPA/Hibernate**.
- Arquitetura orientada a casos de uso (`services/`), separação clara de DTOs de entrada/saída (`view/dto/`) e validações com **Jakarta Validation**.
- Tratamento global de exceções centralizado em **[GlobalExceptionHandler](ticket_flow/src/main/java/com/igor/Ticket_flow/exceptions/handler/GlobalExceptionHandler.java)**.
- Documentação visual do modelo de dados incluída no repositório (`MER_sistema_ingressos.png` e `MR_sistema_ingressos.png`).

Ticket Flow é estruturado, consistente e oferece uma base sólida para sistemas modernos de gestão de bilhetes e eventos.
