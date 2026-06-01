# 📅 Cronograma de Estudos: Roteiro Semanal

Este cronograma foi planejado considerando **2 horas diárias** de estudo focado, totalizando **10 horas por semana** de segunda a sexta-feira. Sinta-se à vontade para adaptar os dias ao seu ritmo.

---

## 🗓️ Semana 1: JavaScript Moderno (ES6+) & TypeScript Foundations

> [!NOTE]
> O objetivo desta semana é garantir que você não tenha lacunas na base de JavaScript moderno antes de entrar de cabeça no React, além de compreender como o TypeScript ajuda a evitar erros comuns no front-end.

### ☀️ Segunda-feira: Arrow Functions, Destructuring e Modules
*   **Foco**: Sintaxe enxuta e modularização.
*   **O que estudar**:
    *   Diferenças entre funções tradicionais e `arrow functions` (escopo do `this`).
    *   Desestruturação de Arrays e Objetos (`destructuring`).
    *   Imports/Exports nomeados e default (`modules`).
*   **Prática**: Refatorar um script antigo para usar apenas ES6+.

### ☀️ Terça-feira: Métodos de Array e Manipulação de Dados
*   **Foco**: Programação funcional e imutabilidade.
*   **O que estudar**:
    *   Diferença entre métodos mutáveis e imutáveis.
    *   Domínio completo de `map()`, `filter()`, e `reduce()`.
    *   Operadores `spread` (`...`) e `rest` para cópia de dados.
*   **Prática**: Criar funções que filtrem e transformem uma lista complexa de objetos.

### ☀️ Quarta-feira: Assincronismo no JavaScript (Promises e Async/Await)
*   **Foco**: Como lidar com operações assíncronas.
*   **O que estudar**:
    *   O ciclo de vida de uma `Promise` (`pending`, `fulfilled`, `rejected`).
    *   Sintaxe moderna com `async`/`await`.
    *   Tratamento de erros robusto com `try/catch`.
*   **Prática**: Fazer requisições usando `fetch()` em uma API pública e manipular o retorno.

### ☀️ Quinta-feira: TypeScript Básicos (Tipos, Interfaces e Funções)
*   **Foco**: Entender como o TypeScript funciona no fluxo de desenvolvimento.
*   **O que estudar**:
    *   Tipagem estática: tipos primitivos (`string`, `number`, `boolean`, `any`).
    *   Declaração e uso de `interfaces` e `types`.
    *   Tipagem de parâmetros de funções e retornos.
*   **Prática**: Reescrever os exercícios de JavaScript dos dias anteriores em arquivos `.ts`.

### ☀️ Sexta-feira: TypeScript Avançado para Front-End
*   **Foco**: Tipagem de Arrays e Objetos dinâmicos.
*   **O que estudar**:
    *   Tipagem de Arrays (`Array<Type>` vs `Type[]`).
    *   Tipagem de objetos complexos e opcionais.
    *   Diferenças práticas entre `Type` e `Interface`.
*   **Prática**: Criar um arquivo de tipos que represente a estrutura de dados de uma loja online.

---

## 🗓️ Semana 2: React de Verdade

> [!NOTE]
> Foco total na arquitetura do React: como os dados fluem, como os componentes se atualizam e como gerenciar estados de forma performática.

### ☀️ Segunda-feira: Componentes, Props e Componentização
*   **Foco**: Anatomia de um componente e reusabilidade.
*   **O que estudar**:
    *   Estrutura de componentes funcionais.
    *   Passagem de dados via `props` (incluindo `children`).
    *   Regras de componentização: quando quebrar um componente em partes menores?
*   **Prática**: Criar uma biblioteca básica de componentes visuais (Botão, Card, Input).

### ☀️ Terça-feira: State (Estado) e Ciclo de Vida
*   **Foco**: Como a interface reage a interações.
*   **O que estudar**:
    *   O hook `useState`: o que é o estado e por que ele inicia re-renderizações.
    *   Imutabilidade no estado do React (nunca modificar o estado diretamente).
    *   Ciclo de renderização do componente.
*   **Prática**: Criar um componente de contador ou um formulário interativo de cadastro.

### ☀️ Quarta-feira: Hooks Essenciais (`useEffect`)
*   **Foco**: Efeitos colaterais e sincronização.
*   **O que estudar**:
    *   O hook `useEffect` e seu array de dependências (vazio, com variáveis, sem array).
    *   Funções de limpeza (cleanup function) para evitar memory leaks.
    *   Busca de dados dentro do `useEffect`.
*   **Prática**: Criar um componente que carrega dados de uma API pública assim que é montado na tela.

### ☀️ Quinta-feira: Fluxo de Dados e Elevação de Estado (State Lifting)
*   **Foco**: Compartilhamento de dados entre componentes.
*   **O que estudar**:
    *   Fluxo de dados unidirecional do React (de pai para filho).
    *   Técnica de elevação de estado (`lifting state up`) para componentes irmãos se comunicarem.
*   **Prática**: Criar uma lista de tarefas onde o formulário (filho) adiciona itens a uma lista (pai).

### ☀️ Sexta-feira: TypeScript aplicado ao React
*   **Foco**: Garantir segurança de tipos nos componentes.
*   **O que estudar**:
    *   Como tipar as `props` de um componente usando Interfaces.
    *   Tipagem de eventos comuns do DOM (ex: `React.ChangeEvent<HTMLInputElement>`).
    *   Tipagem do hook `useState`.
*   **Prática**: Adicionar tipagem completa TypeScript aos componentes desenvolvidos durante a semana.

---

## 🗓️ Semana 3: Next.js e Arquitetura Moderna

> [!NOTE]
> Transição para o framework Next.js. O foco é entender as melhorias de performance e a nova estrutura do App Router.

### ☀️ Segunda-feira: Estrutura do Next.js e App Router
*   **Foco**: Entender as pastas e o roteamento baseado em arquivos.
*   **O que estudar**:
    *   Estrutura de pastas do Next.js (pasta `app`).
    *   Criação de páginas (`page.tsx`) e rotas dinâmicas (`[id]/page.tsx`).
    *   Uso de componentes de layout (`layout.tsx`).
*   **Prática**: Configurar um novo projeto Next.js e criar uma estrutura básica de rotas (Home, Sobre, Contato).

### ☀️ Terça-feira: Server Components vs Client Components
*   **Foco**: A maior mudança de paradigma do React moderno.
*   **O que estudar**:
    *   Diferenças entre React Server Components (RSC - padrão) e Client Components (`"use client"`).
    *   Quando utilizar cada um (RSC para SEO e performance, Client para interatividade).
    *   Regras de importação e hidratação.
*   **Prática**: Criar um componente híbrido onde o container busca dados no servidor e um botão interativo gerencia o estado no cliente.

### ☀️ Quarta-feira: Data Fetching no Next.js
*   **Foco**: Como buscar dados de forma otimizada.
*   **O que estudar**:
    *   Requisições assíncronas diretamente em Server Components (usando `async/await` no componente).
    *   Mecanismo de caching e revalidação de dados (`revalidate`).
    *   Carregamentos parciais com arquivos `loading.tsx` e limites de suspense.
*   **Prática**: Criar uma página que lista postagens de um blog fictício buscando de uma API via Server Component.

### ☀️ Quinta-feira: Roteamento Avançado e Navegação
*   **Foco**: Transições fluidas e controle de navegação.
*   **O que estudar**:
    *   O componente `<Link>` do Next.js (pré-carregamento automático).
    *   Navegação programática com o hook `useRouter`.
    *   Manipulação de parâmetros de busca com `useSearchParams`.
*   **Prática**: Criar um sistema de filtro de produtos simples que atualiza os parâmetros da URL.

### ☀️ Sexta-feira: Deploy, SEO e Otimizações
*   **Foco**: Colocar o projeto no ar da melhor forma possível.
*   **O que estudar**:
    *   Configurações de SEO usando metadados estáticos e dinâmicos no Next.js.
    *   Otimização de imagens com o componente `<Image>`.
    *   Deploy contínuo na Vercel integrado ao GitHub.
*   **Prática**: Fazer o deploy do projeto criado durante a semana na plataforma Vercel e validar a pontuação de SEO.

---

## 🗓️ Semana 4: Consumo de APIs, Autenticação e Integração

> [!NOTE]
> A semana final consolida a conexão com servidores externos e a proteção de rotas, que é o coração de aplicações de produção.

### ☀️ Segunda-feira: Consumo de APIs REST Completo
*   **Foco**: Robustez no tratamento de dados externos.
*   **O que estudar**:
    *   Manipulação avançada de requisições HTTP (GET, POST, PUT, DELETE).
    *   Configuração de cabeçalhos (headers) nas requisições.
    *   Organização de serviços/API clients (padrão repository ou services).
*   **Prática**: Criar uma integração completa com uma API de tarefas ou de produtos (CRUD).

### ☀️ Terça-feira: Estados de Loading e Erro no Front-End
*   **Foco**: Experiência do usuário (UX) em conexões instáveis.
*   **O que estudar**:
    *   Tratamento de estados visuais para: Carregamento (`loading`), Sucesso (`success`), Lista Vazia (`empty`) e Erro (`error`).
    *   Uso de Skeletons animados em vez de loaders genéricos.
    *   Tratamento global de erros de rota no Next.js (`error.tsx`).
*   **Prática**: Construir uma lista de dados que exiba um skeleton bonito enquanto carrega e uma tela amigável caso a requisição falhe.

### ☀️ Quarta-feira: Autenticação JWT e Segurança
*   **Foco**: Como funciona o fluxo de login seguro.
*   **O que estudar**:
    *   O fluxo de autenticação baseada em tokens (JWT).
    *   Onde salvar o token com segurança (Cookies seguros vs LocalStorage).
    *   Envio do token no cabeçalho `Authorization: Bearer <token>`.
*   **Prática**: Criar uma tela de login simples que envia credenciais para um endpoint simulado, salva o token e gerencia o estado de autenticado.

### ☀️ Quinta-feira: Rotas Protegidas e Middleware
*   **Foco**: Bloquear acessos não autorizados.
*   **O que estudar**:
    *   Uso do arquivo `middleware.ts` do Next.js para proteger rotas no servidor.
    *   Redirecionamento automático de usuários não autenticados.
    *   Gerenciamento do estado global do usuário logado (React Context).
*   **Prática**: Configurar um middleware que impede que o usuário acesse a rota `/dashboard` se ele não tiver o token de autenticação ativo.

### ☀️ Sexta-feira: Projeto de Consolidação e Próximos Passos
*   **Foco**: Finalização e portfólio.
*   **O que estudar**:
    *   Revisão de todos os conceitos aplicados nos projetos práticos.
    *   Otimizações de performance (Lighthouse).
    *   Planejamento do desenvolvimento dos projetos sugeridos no README.
*   **Prática**: Estruturar os repositórios dos projetos finais, criar READMEs profissionais e planejar o cronograma de desenvolvimento deles.
