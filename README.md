
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b1b,100:facc15&height=180&section=header&text=Agência%20Vanzoff&fontSize=42&fontColor=ffffff&fontAlignY=35"/>

# Agência Vanzoff — Plataforma Full Stack

**Marketing, tecnologia e soluções digitais**

Plataforma institucional com gerenciamento de conteúdo, blog dinâmico e integração com serviços em nuvem.

![Status](https://img.shields.io/badge/Status-Em%20produção-00c853?style=for-the-badge)
![Full Stack](https://img.shields.io/badge/Projeto-Full%20Stack-facc15?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

<a href="https://agenciavanzoff.com.br/">
  <img src="https://img.shields.io/badge/Acessar%20aplicação-181717?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>

</div>

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Problema, solução e resultado](#-problema-solução-e-resultado)
- [Minha atuação](#-minha-atuação)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Performance e qualidade](#-performance-e-qualidade)
- [Screenshots](#-screenshots)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Execução local](#-execução-local)
- [Segurança e privacidade](#-segurança-e-privacidade)
- [Infraestrutura](#-infraestrutura)
- [Roadmap](#-roadmap)
- [Autor](#-autor)

---

## 📖 Sobre o projeto

A Agência Vanzoff é uma plataforma web Full Stack desenvolvida para atender às necessidades de presença digital de uma empresa de marketing e soluções digitais.

A aplicação centraliza a apresentação institucional, os serviços oferecidos, o portfólio de projetos, a publicação de conteúdos e os canais de comunicação com potenciais clientes.

O sistema foi desenvolvido utilizando React e TypeScript no front-end, Java e Spring Boot no back-end, PostgreSQL para persistência de dados e Cloudinary para gerenciamento de imagens.

Docker e Docker Compose foram utilizados para conteinerização do front-end, back-end e PostgreSQL, testes locais e deploy.

Trata-se de um projeto empresarial publicado em produção, desenvolvido para atender a necessidades reais da agência.

---

## 🎯 Problema, solução e resultado

### Problema

A agência precisava de uma plataforma própria para apresentar seus serviços, divulgar projetos, publicar conteúdos e facilitar o contato com potenciais clientes.

Também existia a necessidade de centralizar o gerenciamento de conteúdos, evitando depender exclusivamente de alterações manuais no código-fonte.

### Solução

Desenvolvimento de uma aplicação Full Stack composta por:

- Interface institucional responsiva.
- API REST desenvolvida com Java e Spring Boot.
- Banco de dados relacional PostgreSQL.
- Blog dinâmico integrado ao back-end.
- Painel administrativo para gerenciamento de conteúdo.
- Integração com Cloudinary para armazenamento de imagens.
- Canais de contato e integração com WhatsApp.
- Hospedagem da aplicação em serviços de nuvem.
- Conteinerização e padronização do ambiente de execução com Docker e Docker Compose.

### Resultado

A plataforma permite centralizar a presença digital da agência e disponibilizar funcionalidades de gerenciamento de conteúdo em uma aplicação integrada.

Na avaliação mobile realizada pelo Google Lighthouse, a página inicial alcançou:

- 96/100 em desempenho.
- 100/100 em boas práticas.
- 92/100 em SEO.
- 80/100 em acessibilidade automatizada.

Os resultados representam indicadores técnicos da página avaliada, sem estimativas de conversão ou impacto financeiro.

---

## 👨‍💻 Minha atuação

Atuei como desenvolvedor Full Stack no desenvolvimento da plataforma institucional da Agência Vanzoff, contribuindo para a implementação de interfaces, funcionalidades administrativas, APIs REST e integração entre as diferentes camadas da aplicação.

As principais competências aplicadas no projeto incluem:

- Desenvolvimento de interfaces com React e TypeScript.
- Implementação de layouts responsivos.
- Desenvolvimento de API REST com Java e Spring Boot.
- Integração entre front-end e back-end.
- Persistência de dados utilizando PostgreSQL.
- Integração com serviços externos de armazenamento.
- Desenvolvimento de funcionalidades administrativas.
- Criação e configuração de Dockerfiles.
- Conteinerização do front-end React e back-end Spring Boot.
- Configuração do PostgreSQL em contêiner e integração de serviços com Docker Compose.
- Utilização de Docker para testes locais e deploy.
- Versionamento de código com Git e GitHub.
- Publicação e configuração da aplicação em nuvem.
- Avaliação de qualidade web com Google Lighthouse.

---

## ✨ Funcionalidades

### Área institucional

- Página inicial responsiva.
- Apresentação da empresa.
- Divulgação dos serviços.
- Portfólio de projetos.
- Navegação entre páginas.
- Canais de contato.
- Integração com WhatsApp.

### Blog

- Exibição dinâmica de publicações.
- Integração com API REST.
- Criação de conteúdos pelo painel administrativo.
- Upload de imagens.
- Integração com Cloudinary.

### Painel administrativo

- Autenticação administrativa.
- Gerenciamento de conteúdos.
- Administração de publicações do blog.
- Gerenciamento de cases e projetos.

### Privacidade

- Interface de consentimento.
- Persistência das preferências no LocalStorage.
- Disponibilização da política de privacidade.

---

## 🛠 Tecnologias

### Front-end

<img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,html,css"/>

| Tecnologia | Finalidade |
|---|---|
| React | Construção da interface |
| TypeScript | Tipagem estática |
| Vite | Ambiente de desenvolvimento e build |
| Tailwind CSS | Estilização e responsividade |
| Axios | Comunicação com a API |
| React Router DOM | Gerenciamento de rotas |

### Back-end

<img src="https://skillicons.dev/icons?i=java,spring,postgresql,maven"/>

| Tecnologia | Finalidade |
|---|---|
| Java 17 | Linguagem do back-end |
| Spring Boot | Desenvolvimento da API REST |
| Spring Data JPA | Acesso e persistência de dados |
| PostgreSQL | Banco de dados relacional |
| Maven | Gerenciamento de dependências e build |
| Cloudinary SDK | Integração com armazenamento de imagens |

### Ferramentas e infraestrutura

<img src="https://skillicons.dev/icons?i=git,github,docker,vscode,vercel"/>

- Git e GitHub — versionamento.
- Docker — criação de imagens e execução de contêineres.
- Docker Compose — configuração e execução de múltiplos serviços.
- Vercel — hospedagem do front-end.
- Render — hospedagem do back-end.
- Neon.tech — banco de dados PostgreSQL em nuvem.
- Cloudinary — gerenciamento de imagens.
- HostGator — domínio e configuração DNS.
- Google Lighthouse — auditoria de qualidade web.

---

## 🏗 Arquitetura

A aplicação utiliza uma arquitetura cliente-servidor, com separação entre interface, processamento, persistência e armazenamento de imagens.

```mermaid
flowchart TD
    U["Usuário / Administrador"]
    F["Front-end — Vercel<br/>React + TypeScript"]
    A["API REST — Render<br/>Java 17 + Spring Boot"]
    J["Spring Data JPA"]
    D[("PostgreSQL — Neon.tech")]
    C["Cloudinary SDK"]
    I["Cloudinary — Imagens"]

    U <-->|HTTPS| F
    F <-->|REST / JSON| A
    A <--> J
    J <--> D
    A <--> C
    C <--> I
```

### 🐳 Ambiente conteinerizado

O Docker e o Docker Compose foram utilizados para configurar e executar os serviços da aplicação em contêineres, contribuindo para a padronização do ambiente de desenvolvimento, testes locais e deploy.

A representação abaixo demonstra conceitualmente a comunicação entre os serviços conteinerizados, distinta da arquitetura de hospedagem em nuvem apresentada anteriormente.

```mermaid
flowchart TD
    U["Usuário / Administrador"]

    subgraph DC["Docker Compose"]
        F["Front-end<br/>React + TypeScript"]
        B["Back-end<br/>Java + Spring Boot"]
        P[("PostgreSQL")]

        F <-->|API REST / JSON| B
        B <--> P
    end

    U <--> F
    B <--> C["Cloudinary"]
```

### Conteinerização

| Serviço | Tecnologia | Responsabilidade |
|---|---|---|
| Front-end | React + TypeScript | Interface da aplicação |
| Back-end | Java 17 + Spring Boot | API REST e regras de negócio |
| Banco de dados | PostgreSQL | Persistência de dados |
| Gerenciamento de serviços | Docker Compose | Configuração e execução dos contêineres |

### Benefícios da utilização do Docker

- Padronização do ambiente de execução.
- Isolamento dos serviços da aplicação.
- Facilidade na configuração do ambiente local.
- Gerenciamento de múltiplos contêineres.
- Reprodutibilidade do ambiente de desenvolvimento.
- Suporte aos processos de testes e deploy.

### Fluxo de comunicação

1. O usuário acessa a aplicação hospedada na Vercel.
2. O front-end realiza requisições HTTP utilizando Axios.
3. A API Spring Boot processa as requisições.
4. O Spring Data JPA realiza as operações de persistência.
5. O PostgreSQL armazena os dados da aplicação.
6. O Cloudinary gerencia as imagens enviadas pelo sistema.
7. A API retorna os dados necessários para a interface.

### Organização do back-end

A organização em camadas busca separar as responsabilidades da aplicação:

| Camada | Responsabilidade |
|---|---|
| Controllers | Recebimento das requisições HTTP |
| Services | Processamento e regras de negócio |
| Repositories | Acesso aos dados |
| Entities | Representação dos dados persistidos |
| Config | Configurações da aplicação |

---

## 📊 Performance e qualidade

<div align="center">

![Performance](https://img.shields.io/badge/Performance-96%2F100-00c853?style=for-the-badge)
![Accessibility](https://img.shields.io/badge/Accessibility-80%2F100-ffa400?style=for-the-badge)
![Best Practices](https://img.shields.io/badge/Best%20Practices-100%2F100-00c853?style=for-the-badge)
![SEO](https://img.shields.io/badge/SEO-92%2F100-00c853?style=for-the-badge)

</div>

A página inicial foi avaliada utilizando o Google PageSpeed Insights em ambiente mobile simulado.

### Resultados da avaliação

| Indicador | Pontuação | Classificação |
|---|---:|---|
| Desempenho | 96/100 | Bom |
| Acessibilidade | 80/100 | Precisa melhorar |
| Boas práticas | 100/100 | Bom |
| SEO | 92/100 | Bom |

### Evidência da avaliação

<div align="center">

<img src="./Docs/images/pagespeed-mobile.png" width="85%" alt="Resultado da auditoria mobile da Agência Vanzoff"/>

</div>

**Data da avaliação:** 21/12/2026  
**Modalidade:** Mobile  
**Ferramenta:** Google PageSpeed Insights / Lighthouse

[Consultar relatório original](https://pagespeed.web.dev/analysis/https-agenciavanzoff-com-br/8qbu9mpdf24gsf3471e5uh?form_factor=mobile)

### Oportunidades de melhoria

- Investigar os diagnósticos de acessibilidade.
- Avaliar contraste, navegação por teclado e elementos interativos.
- Investigar o Largest Contentful Paint (LCP).
- Avaliar o impacto da interface de consentimento no carregamento inicial.
- Realizar auditorias na versão desktop.
- Registrar comparativos após futuras otimizações.

> Os resultados representam uma auditoria automatizada em laboratório da página inicial, podendo variar conforme as condições do teste. Não representam medições de usuários reais, certificação de acessibilidade ou garantia de segurança.

---

## 🖼 Screenshots

### Página inicial

<img src="./Docs/images/home.png" width="100%" alt="Página inicial da Agência Vanzoff"/>

### Serviços

<img src="./Docs/images/servicos.png" width="100%" alt="Apresentação dos serviços da agência"/>

### Portfólio

<img src="./Docs/images/portfolio.png" width="100%" alt="Portfólio de projetos da agência"/>

### Blog dinâmico

<img src="./Docs/images/blog.png" width="100%" alt="Blog integrado ao back-end"/>

### Contato

<img src="./Docs/images/contato.png" width="100%" alt="Página de contato da agência"/>

### Autenticação

<img src="./Docs/images/login.png" width="100%" alt="Tela de autenticação administrativa"/>

### Painel administrativo

<img src="./Docs/images/admin.png" width="100%" alt="Painel de gerenciamento de conteúdos"/>

### Responsividade

<div align="center">

<img src="./Docs/images/mobile.png" width="280" alt="Versão mobile da Agência Vanzoff"/>

</div>

---

## 📂 Estrutura do projeto

```text
Nosso-Site/
│
├── client/           # Aplicação React
│   ├── src/
│   └── package.json
│
├── server/           # Aplicação Spring Boot
│   └── pom.xml
│
├── Docs/
│   └── images/       # Screenshots e evidências
│
└── README.md
```

O projeto mantém o front-end e o back-end em diretórios separados, permitindo que cada aplicação seja desenvolvida e publicada de forma independente.

---

## 💻 Execução local

### 1. Clonar o repositório

```bash
git clone https://github.com/VanzoffDEV/Nosso-Site.git
cd Nosso-Site
```

### 🐳 Opção A — Execução com Docker

#### Pré-requisitos

- Git.
- Docker.
- Docker Compose.
- Credenciais necessárias ao back-end.
- Arquivos Dockerfile e Docker Compose do projeto.

#### Configurar o ambiente

Configure as variáveis de ambiente necessárias para a conexão com o banco de dados e integração com o Cloudinary.

```env
DB_URL=sua_url_de_conexao_postgresql
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha

CLOUDINARY_CLOUD_NAME=seu_cloud_name
CLOUDINARY_API_KEY=sua_api_key
CLOUDINARY_API_SECRET=seu_api_secret
```

#### Validar a configuração

No diretório que contém o arquivo Compose, execute:

```bash
docker compose config --quiet
```

#### Construir e iniciar os contêineres

```bash
docker compose up --build -d
```

#### Verificar os serviços em execução

```bash
docker compose ps
```

#### Visualizar os logs

```bash
docker compose logs -f
```

#### Encerrar os contêineres

```bash
docker compose down
```

> Os comandos pressupõem que os Dockerfiles e o arquivo Compose estejam disponíveis. As portas, variáveis de ambiente e configurações devem ser verificadas nos respectivos arquivos do projeto.

---

### ⚙️ Opção B — Execução sem Docker

#### Pré-requisitos

- Git.
- Node.js e npm.
- Java JDK 17.
- Maven.
- Banco de dados PostgreSQL.
- Conta no Cloudinary.

#### 1. Configurar o back-end

```bash
cd server
```

Configure as variáveis de ambiente necessárias:

```env
DB_URL=sua_url_de_conexao_postgresql
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha

CLOUDINARY_CLOUD_NAME=seu_cloud_name
CLOUDINARY_API_KEY=sua_api_key
CLOUDINARY_API_SECRET=seu_api_secret
```

As variáveis devem estar disponíveis no ambiente de execução do Spring Boot.

Instale as dependências e compile o projeto:

```bash
mvn clean install
```

Inicie a aplicação:

```bash
mvn spring-boot:run
```

#### 2. Configurar o front-end

Em outro terminal, a partir da raiz do repositório:

```bash
cd client
npm install
```

Confira a configuração da URL da API utilizada pelo Axios e ajuste para o endereço do back-end local.

Inicie o front-end:

```bash
npm run dev
```

Acesse o endereço exibido pelo Vite, geralmente:

```text
http://localhost:5173
```

---

## 🔐 Segurança e privacidade

O projeto possui funcionalidades relacionadas à autenticação administrativa e à privacidade dos usuários.

Entre os recursos documentados estão:

- Autenticação para acesso administrativo.
- Configuração de credenciais por variáveis de ambiente.
- Interface de consentimento.
- Persistência de preferências no LocalStorage.
- Política de privacidade.

Credenciais do PostgreSQL e do Cloudinary devem permanecer exclusivamente no ambiente do back-end.

Nunca publique senhas, chaves de API, tokens ou arquivos contendo credenciais no repositório.

A implementação de consentimento e política de privacidade não representa, isoladamente, uma certificação de conformidade com a LGPD.

---

## ☁️ Infraestrutura

### Hospedagem e serviços em nuvem

| Serviço | Plataforma | Responsabilidade |
|---|---|---|
| Front-end | Vercel | Hospedagem da interface |
| Back-end | Render | Hospedagem da API REST |
| Banco de dados | Neon.tech | Persistência PostgreSQL |
| Imagens | Cloudinary | Armazenamento de mídia |
| Domínio | HostGator | Gerenciamento DNS |

### Conteinerização e ambiente de execução

| Ferramenta | Responsabilidade |
|---|---|
| Docker | Conteinerização da aplicação |
| Dockerfile | Definição e construção das imagens |
| Docker Compose | Gerenciamento dos serviços conteinerizados |
| Git e GitHub | Controle de versão |

Docker e Docker Compose também foram utilizados para testes locais, padronização do ambiente e deploy da aplicação.

**Aplicação em produção:**

https://agenciavanzoff.com.br/

---

## 🚀 Roadmap

### Implementado

- [x] Desenvolvimento da interface institucional.
- [x] Layout responsivo.
- [x] Integração com API REST.
- [x] Back-end utilizando Java e Spring Boot.
- [x] Persistência com PostgreSQL.
- [x] Integração com Cloudinary.
- [x] Blog dinâmico.
- [x] Painel administrativo.
- [x] Interface de consentimento.
- [x] Criação e configuração de Dockerfiles.
- [x] Conteinerização do front-end React.
- [x] Conteinerização do back-end Spring Boot.
- [x] Configuração do PostgreSQL em contêiner.
- [x] Integração dos serviços com Docker Compose.
- [x] Testes locais utilizando Docker.
- [x] Utilização de Docker para deploy.
- [x] Publicação em produção.
- [x] Auditoria de desempenho mobile.

### Próximas evoluções

- [ ] Elevar a pontuação de acessibilidade para 90 ou mais.
- [ ] Investigar oportunidades de melhoria no LCP.
- [ ] Realizar testes manuais de acessibilidade.
- [ ] Documentar endpoints com Swagger/OpenAPI.
- [ ] Ampliar a cobertura de testes automatizados.
- [ ] Criar pipeline de CI/CD para validações.
- [ ] Realizar auditoria de desempenho desktop.
- [ ] Registrar comparativos de desempenho.
- [ ] Documentar a modelagem do banco de dados.

---

## 👨‍💻 Autor

<div align="center">

### Abelardo Vanzoff

**Desenvolvedor Full Stack | Estudante de ADS**

Projeto desenvolvido para aplicar conhecimentos de engenharia de software, desenvolvimento Full Stack, integração de sistemas e conteinerização de aplicações em um contexto empresarial real.

<a href="https://github.com/VanzoffDEV">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/abelardo-vanzoff-9042b3196/">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="https://vanzoffdev.vercel.app/">
  <img src="https://img.shields.io/badge/Portfólio-2563eb?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>
<a href="https://agenciavanzoff.com.br/">
  <img src="https://img.shields.io/badge/Agência%20Vanzoff-facc15?style=for-the-badge&logo=googlechrome&logoColor=black"/>
</a>

<br/><br/>

**Transformando ideias em experiências digitais.**

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:facc15,100:1e1b1b&height=110&section=footer"/>
