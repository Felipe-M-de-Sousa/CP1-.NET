# LogiTracker - Sistema de Gestão Logística

Este projeto faz parte da avaliação **CP (Check Point)** do curso de **Sistemas de Análise e Desenvolvimento** na FIAP. O objetivo é aplicar conceitos de Orientação a Objetos, Clean Architecture e modelagem de domínio utilizando C#.

---

## 👥 Integrante

* **Nome:** Felipe Monte de Sousa
* **RM:** 562019

---

## 🏗️ Domínio Escolhido

O sistema **LogiTracker** foca no domínio de **Logística e Transportes**. Ele foi projetado para gerenciar frotas de transportadoras, controlando o vínculo de motoristas e veículos, além de rastrear o status de entregas de cargas específicas.

---

## 🧩 Entidades Modeladas

As seguintes entidades foram implementadas seguindo os princípios de encapsulamento e segurança de dados:

1. **Carrier (Transportadora):** A entidade central que detém a frota de veículos e a equipe de motoristas.
2. **Vehicle (Veículo):** Representa os ativos físicos da transportadora, identificados por placa e modelo.
3. **Driver (Motorista):** Representa os profissionais vinculados à transportadora, com controle de número de habilitação.
4. **Cargo (Carga):** Contém as especificações do item a ser transportado, como descrição, peso (em gramas) e valor monetário.
5. **Delivery (Entrega):** Entidade que orquestra o processo logístico, unindo Veículo, Motorista e Carga em uma operação com data e status.

---

## 🔄 Resumo dos Relacionamentos

A modelagem seguiu rigorosamente o **MER (Modelo Entidade-Relacionamento)** proposto, utilizando propriedades de navegação e listas para representar as cardinalidades:

| Relacionamento | Cardinalidade | Descrição Técnica |
| --- | --- | --- |
| **Carrier ↔ Vehicle** | `1..N` | Uma transportadora possui uma lista de veículos vinculados. |
| **Carrier ↔ Driver** | `1..N` | Uma transportadora possui uma lista de motoristas vinculados. |
| **Vehicle ↔ Delivery** | `1..N` | Um veículo pode realizar várias entregas ao longo do tempo. |
| **Driver ↔ Delivery** | `1..N` | Um motorista pode ser responsável por diversas entregas. |
| **Cargo ↔ Delivery** | `1..1` | Uma carga específica gera exatamente uma operação de entrega. |
