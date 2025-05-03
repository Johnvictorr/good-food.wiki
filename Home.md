# GOOD-FOOD

# 🧾 Descrição do Projeto — Wiki

## 🍔 Sistema de Delivery para Lanchonete (Frontend)

Este projeto é uma aplicação web moderna voltada para o **atendimento de pedidos online** em uma lanchonete. Desenvolvido com **Next.js** e **React.js**, ele proporciona uma navegação fluida e experiência de usuário agradável. O foco inicial está na **interface e experiência do cliente**, permitindo que o usuário navegue pelo cardápio, visualize os detalhes dos produtos, personalize seu pedido e adicione ao carrinho.

> **Observação:** A aplicação ainda **não possui back-end integrado**, sendo o foco atual a construção da interface e das funcionalidades de frontend. O gerenciamento de estado é feito integralmente no client-side com a biblioteca **Zustand**.

---

## 🎯 Objetivos Principais

- Disponibilizar um **cardápio online** acessível por qualquer dispositivo.
- Permitir ao usuário adicionar produtos ao carrinho com **personalizações** (quantidade e observações).
- Organizar e escalar o estado da aplicação com **Zustand**.
- Utilizar uma stack moderna e profissional com:
  - **TypeScript** para segurança de tipos
  - **Tailwind CSS** para estilização ágil e responsiva
  - **shadcn/ui** para componentes acessíveis e visualmente elegantes

---

## 🖥️ Funcionalidades da Interface (MVP)

### 🧾 Tela de Cardápio (`/`)

- Lista os produtos disponíveis (hambúrgueres, refrigerantes, etc.)
- Mostra nome, imagem e preço de cada item
- Permite adicionar rapidamente um item ao carrinho

### 🧃 Tela de Produto Detalhado (`/foodSelected/[id]`)

- Apresenta informações detalhadas do item selecionado
- Permite:
  - Escolher a **quantidade**
  - Adicionar uma **descrição personalizada** (ex: "sem alface", "bem passado")
  - Adicionar o produto ao carrinho com as customizações

### 🛒 Carrinho (Zustand)

- Gerenciamento global do carrinho com **Zustand**
- Mantém os produtos adicionados com quantidade e observações
- gerencia passos até finalizar a compra e enviar para o whatsapp do restaurante

---

## 🧱 Tecnologias Empregadas

| Tecnologia     | Finalidade                                         |
|----------------|-----------------------------------------------------|
| **Next.js**    | Framework para aplicações React com SSR            |
| **React.js**   | Biblioteca principal de construção da UI           |
| **TypeScript** | Tipagem estática e robustez no código              |
| **Tailwind CSS** | Estilização responsiva via classes utilitárias  |
| **Zustand**    | Gerenciamento de estado global (carrinho)          |
| **shadcn/ui**  | Componentes acessíveis e bem estilizados           |

---

## 📁 Organização de Pastas
```
src/
├── app/             # Responsável pela navegação e definição das rotas
├── componentes/     # Agrupa os componentes reutilizáveis da aplicação
├── store/           # Armazena os estados globais
├── data/            # Dados mockados para uso em desenvolvimento
├── lib/             # Configurações e inicializações de bibliotecas externas
├── shadCn/ui/       # Componentes do shadcn/ui utilizados no projeto
```


## 📌 Próximos Passos

- [ ] Integração com um backend para armazenar pedidos e produtos
- [ ] Autenticação de usuário (cliente e admin)
- [ ] Tela de checkout com resumo e envio de pedido
- [ ] Salvar carrinho no `localStorage`
- [ ] Implementação de controle de estoque no futuro

---