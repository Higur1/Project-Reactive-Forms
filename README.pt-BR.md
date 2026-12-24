# Reactive Forms, gerenciamento de usuários

[English](README.md) | Português

![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-21-00897B?logo=angular&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

Aplicação Angular para gerenciamento de usuários com Reactive Forms, componentes modulares, services e tipagem forte em TypeScript. Cobre listagem de usuários, visualização detalhada e edição de dados pessoais, telefones, endereços e dependentes, com validação de formulários em tudo.

## Funcionalidades

- Listagem de usuários e visualização de informações detalhadas
- Edição de informações gerais, telefones de contato e endereços
- Gerenciamento de dependentes
- Validação com Reactive Forms
- Diálogos de confirmação e containers de botões reutilizáveis
- Interfaces para respostas de cidades, estados e países

## Tecnologias

| Tecnologia | O que faz aqui |
|---|---|
| Angular 21 | A aplicação, arquitetura modular |
| Reactive Forms | Estado e validação dos formulários |
| Angular Material 21 | Componentes de interface |
| Tailwind CSS 3 | Estilização utilitária |
| TypeScript | Tipagem forte com interfaces e enums |

## Estrutura do projeto

```
src/app/
  components/   Lista de usuários, telas de informação e edição
  services/     Lógica de negócio e acesso a dados
  interfaces/   Tipos de usuário, formulário e respostas de localização
  enums/        Enumerações compartilhadas
  pipes/        Formatação de exibição
```

## Como rodar

```bash
pnpm install
pnpm start
```

Depois abra `http://localhost:4200`.

## Autor

**Higor Amaral Hungria**, desenvolvedor backend com foco em Java e Spring Boot, também trabalhando com TypeScript, Node.js e Angular.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
