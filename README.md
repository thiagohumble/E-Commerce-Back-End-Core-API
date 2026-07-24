# 🚀 Java & SAP Commerce (Hybris) Upskilling Roadmap

Bem-vindo ao meu repositório de estudos e evolução técnica em **Java & SAP Commerce Cloud (Hybris)**!

Este repositório documenta minha jornada de especialização técnica no ecossistema Back-End enterprise. O objetivo principal deste plano é aprofundar meu domínio em Java e Spring Boot para atuar com alta performance na arquitetura back-end do **SAP Hybris**, complementando minha atuação e experiência prática com **Angular** e **Spartacus (Composable Storefront)**.

---

### 👤 Sobre Mim & Contexto do Plano

Atualmente, atuo no desenvolvimento de soluções e-commerce utilizando **Angular e SAP Commerce Cloud (Spartacus / Headless)**. Com ampla vivência no ecossistema Front-End Web, este plano de estudos visa conectar o ciclo completo de desenvolvimento e-commerce, permitindo que eu entregue código sólido tanto nas aplicações de storefront quanto nas extensões e regras de negócio do **Core Back-End (Hybris)** na minha atuação profissional atual.

---

### 📊 Planejamento de Carga Horária & Datas

O plano foi estruturado para ser executado com constância e disciplina, divididos em blocos diários de **1h30 (Segunda a Sexta)** e blocos práticos de **2h30 aos Sábados**.

* **Carga Horária Total Prevista:** 126 Horas
* **Previsão de Início:** Julho / 2026
* **Previsão de Conclusão:** Outubro / 2026
* **Ritmo de Estudo:** ~10 horas / semana

---

### 📚 Trilha de Estudos (Roadmap)

A trilha foca na stack Java Enterprise necessária para sustentar a arquitetura do Hybris (Orientação a Objetos, Design Patterns, Spring Framework e Persistência de Dados).

| Status | Trilha / Formação | Carga Horária | Foco Principal |
| :---: | :--- | :---: | :--- |
| 🔄 **Em Andamento** | **1. Aprenda a programar em Java com POO** | 36h | Fundamentos de Java, Classes, Interfaces, Herança, Polimorfismo e Collections. |
| ⏳ **Pendente** | **2. Boas Práticas em Java & Design Patterns** | 30h | Princípios SOLID, Clean Code, Refatoração e Padrões (Factory, Strategy, Facade, DTO). |
| ⏳ **Pendente** | **3. Java e Spring Boot** | 32h | Injeção de Dependências, APIs RESTful, Spring MVC e Configurações Enterprise. |
| ⏳ **Pendente** | **4. Integre aplicações Java com Banco de Dados** | 28h | Persistência de Dados, ORM e mapeamentos (conceitos essenciais para ImpEx/TypeSystem). |

---

### 🛠️ Projeto de Aplicação Prática: *E-Commerce Back-End Core API*

Ao finalizar as trilhas de estudo, desenvolverei um projeto prático e autônomo para consolidar os conceitos aprendidos e simular um mini-ecossistema do SAP Hybris.

#### 🎯 Objetivo do Projeto
Construir uma **API RESTful de E-Commerce** com **Spring Boot** que sirva de Back-End headless para uma aplicação Angular/Spartacus, aplicando os padrões de arquitetura utilizados em plataformas de grande porte.

#### 🧱 Funcionalidades & Arquitetura do Projeto
* **Type System / Mapeamento de Domínio:** Modelagem de Catálogo, Produtos, Variantes, Preços e Estoque.
* **Gerenciamento de Carrinho e Pedidos:** Regras de negócio para adição de itens, cálculo de frete e status de pedido (*Checkout Flow*).
* **Camada de Facades & DTOs:** Separação rígida entre os serviços de domínio e os dados expostos para a camada do Front-End (simulando a estrutura de *Facades/Populators* do Hybris).
* **Persistência de Dados:** Integração com banco de dados via JPA/Hibernate e scripts de carga inicial de dados (simulando o conceito de *ImpEx*).
* **Boas Práticas:** Testes unitários, tratamento global de exceções e princípios de SOLID.

---

### 💻 Ambiente de Desenvolvimento (Setup)

* **OS:** Windows + WSL 2 (Ubuntu)
* **IDE:** IntelliJ IDEA Community / Sublime Text 4
* **Runtime:** Java JDK 21 (gerenciado via SDKMAN!)
* **Build Tool:** Maven / Gradle
