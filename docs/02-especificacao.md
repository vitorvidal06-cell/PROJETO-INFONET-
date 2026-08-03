# 02 — Levantamento e Especificação dos Requisitos

## 1. Requisitos de Usuário vs. Requisitos de Sistema

### 1.1 Requisito de Usuário (RU)

**[RU01]** A equipe da ONG precisa de um sistema que permita organizar o processo de adoção, desde o cadastro e divulgação dos animais até a análise das fichas de interesse e o agendamento de entrevistas ou visitas presenciais.

### 1.2 Requisitos de Sistema (RS)

**[RS01]** O sistema deve permitir que usuários autorizados da ONG cadastrem, editem e consultem informações dos animais, incluindo fotos, espécie, porte, idade aproximada, temperamento, vacinação, castração e status de adoção.

**[RS02]** O sistema deve permitir que interessados consultem o catálogo de animais disponíveis, apliquem filtros de pesquisa e preencham uma Ficha de Interesse com dados de contato e informações sobre sua moradia, possibilitando que a equipe autorizada analise, aprove ou recuse a solicitação e registre o agendamento de entrevistas ou visitas presenciais.

---

## 2. Requisitos Funcionais (RF)

### [RF01] Cadastro de Animais

O sistema deve permitir que **voluntários ou gestores autorizados da ONG** possam cadastrar animais resgatados, informando espécie, porte, idade aproximada, temperamento e demais informações necessárias.

### [RF02] Cadastro de Fotos dos Animais

O sistema deve permitir que **voluntários ou gestores autorizados da ONG** possam adicionar e atualizar fotos dos animais cadastrados.

### [RF03] Registro de Informações de Saúde

O sistema deve permitir que **voluntários, gestores ou veterinários autorizados** possam registrar e consultar informações relacionadas à vacinação e castração dos animais.

### [RF04] Consulta ao Catálogo

O sistema deve permitir que **adotantes interessados** possam navegar pelo catálogo de animais disponíveis para adoção e visualizar suas informações e fotos.

### [RF05] Filtro de Animais

O sistema deve permitir que **adotantes interessados** possam filtrar os animais do catálogo por espécie, porte, idade aproximada e características de temperamento.

### [RF06] Preenchimento da Ficha de Interesse

O sistema deve permitir que **adotantes interessados** possam preencher e enviar uma Ficha de Interesse contendo seus dados de contato e informações sobre sua moradia.

### [RF07] Análise das Fichas

O sistema deve permitir que **voluntários ou gestores autorizados da ONG** possam visualizar e analisar as Fichas de Interesse enviadas pelos adotantes.

### [RF08] Aprovação ou Recusa

O sistema deve permitir que **voluntários ou gestores autorizados da ONG** possam aprovar ou recusar uma Ficha de Interesse após sua análise.

### [RF09] Agendamento de Entrevistas e Visitas

O sistema deve permitir que **voluntários ou gestores autorizados da ONG** possam registrar e agendar entrevistas ou visitas presenciais relacionadas ao processo de adoção.

### [RF10] Controle do Status de Adoção

O sistema deve permitir que **voluntários ou gestores autorizados da ONG** possam atualizar o status dos animais, identificando se estão disponíveis, em processo de adoção, reservados ou adotados.

---

## 3. Requisitos Não-Funcionais (RNF) Mensuráveis

### [RNF01] Desempenho

O sistema deve carregar a página de catálogo e as imagens principais dos animais em até **3 segundos**, em condições de acesso por uma conexão móvel 4G com velocidade mínima de **10 Mbps**, para pelo menos **95% das requisições**.

### [RNF02] Responsividade e Usabilidade

O sistema deve apresentar uma interface responsiva e funcional em dispositivos móveis com largura de tela entre **320 px e 1920 px**, sem necessidade de rolagem horizontal, permitindo que o usuário consulte o catálogo e preencha a Ficha de Interesse.

### [RNF03] Tempo de Resposta

O sistema deve responder às operações de consulta e navegação no catálogo em até **2 segundos** para pelo menos **95% das requisições**, considerando uma carga de até **100 usuários simultâneos**.

### [RNF04] Segurança e Privacidade

O sistema deve proteger os dados pessoais dos adotantes durante a transmissão utilizando **HTTPS com TLS 1.2 ou superior** e deve restringir o acesso aos dados das Fichas de Interesse exclusivamente a usuários autenticados e autorizados da ONG.

### [RNF05] Controle de Acesso

O sistema deve implementar controle de acesso baseado em perfis, garantindo que somente usuários autorizados possam acessar informações administrativas e dados pessoais dos adotantes, com pelo menos **3 perfis de acesso**: administrador/gestor, voluntário e veterinário.

### [RNF06] Otimização de Imagens

As imagens dos animais publicadas no catálogo devem ser automaticamente otimizadas e comprimidas pelo sistema, com tamanho máximo de **500 KB por imagem exibida no catálogo**, sempre que a qualidade visual mínima definida pela ONG for preservada.

### [RNF07] Disponibilidade

O sistema deve apresentar disponibilidade mínima de **99% ao mês**, desconsiderando períodos previamente programados para manutenção.

### [RNF08] Proteção de Dados

O sistema deve permitir que dados pessoais dos adotantes sejam acessados somente por usuários autorizados e deve disponibilizar mecanismos para solicitação de **correção ou exclusão de dados pessoais**, conforme os direitos aplicáveis previstos na LGPD.
