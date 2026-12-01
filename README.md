# Banco de Tempo Universitário – Front-end

Interface web de uma plataforma de Banco de Tempo para o ambiente universitário, desenvolvida como Trabalho de Conclusão de Curso em Tecnologias da Informação e Comunicação (UFSC, campus Araranguá).

> **Este repositório contém apenas o front-end.**
> * O back-end está em **[Infinitevoid0/time-bank-universitario-backend](https://github.com/Infinitevoid0/time-bank-universitario-backend)**.
> * O código completo (front-end, back-end e banco de dados) está em **[Infinitevoid0/TIME-BANK-UNIVERSITARIO](https://github.com/Infinitevoid0/TIME-BANK-UNIVERSITARIO)**.

## Sobre o projeto

TCC: *Desenvolvimento de uma Plataforma Web de Banco de Tempo para o Ambiente Universitário: Foco na Arquitetura Front-End e Interface do Usuário.*
Autor: Gabriel Guterro F. B. S. de Souza. Orientadora: Profa. Aline de Brittos Valdati.

O trabalho foi dividido em três frentes: front-end (este repositório), [back-end](https://github.com/Infinitevoid0/time-bank-universitario-backend) (Gerhardt, 2026) e engenharia de requisitos (Scotti, 2026).

## Versões

| Versão | Tag | Descrição |
|---|---|---|
| v1 | `v1.0.0` | Versão avaliada com estudantes em 04/11/2026 (primeiro ciclo) |
| v2 | `v2.0.0` | Segundo ciclo de desenvolvimento. Ainda não avaliada com usuários |

Para abrir uma versão específica: `git checkout v1.0.0` ou `git checkout v2.0.0`.

### Mudanças da v2
* Avisos de eventos da troca no cabeçalho
* Página Conversas, com atalho para cada troca
* Guia "Como funciona?", em cinco passos
* Explicação das horas no diálogo de pedido e na mensagem de horas insuficientes
* Botão para mostrar e ocultar a senha no login e no cadastro
* Histórico da troca solicitado apenas por participantes e pela moderação
* Cabeçalho reorganizado para telas de 360 px, com novos ícones

## Tecnologias
* **React 19**
* **Vite** (build e HMR)
* **Tailwind CSS v4** (estilização)
* **Axios** (comunicação HTTP com a API RESTful)
* **React Router DOM** (navegação SPA)
* **Lucide React** (ícones)
* **Nginx** (servidor de arquivos estáticos em produção/Docker)

## Como executar

O front-end consome a API REST do back-end, que está no [repositório do back-end](https://github.com/Infinitevoid0/time-bank-universitario-backend). Para usar a plataforma de ponta a ponta, suba o back-end por lá. Para subir a aplicação inteira (front-end, back-end e PostgreSQL), use o `docker-compose` do [repositório completo](https://github.com/Infinitevoid0/TIME-BANK-UNIVERSITARIO).

### Desenvolvimento local (sem Docker)

Pré-requisitos: Node.js 24 ou superior e NPM.

```bash
npm install
npm run dev
```

Acesse `http://localhost:5173`.

### Build de produção
```bash
npm run build
```
Os arquivos otimizados ficam em `./dist`.

### Docker (apenas o front-end)
```bash
docker build -t banco-tempo-frontend .
docker run -d -p 5173:80 --name frontend-app banco-tempo-frontend
```
A aplicação fica em `http://localhost:5173`.

## Como citar
SOUZA, Gabriel Guterro Flor Bittencourt Silveira de. *Desenvolvimento de uma Plataforma Web de Banco de Tempo para o Ambiente Universitário: Foco na Arquitetura Front-End e Interface do Usuário.* Trabalho de Conclusão de Curso (Tecnologias da Informação e Comunicação), Universidade Federal de Santa Catarina, Araranguá, 2026.

## Licença
A definir.
