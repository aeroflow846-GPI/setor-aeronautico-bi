<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
<br />

<p>Nós da equipe <b>AeroFlow</b>, estudantes do curso de GPI na FATEC SJC, estamos comprometidos com o desenvolvimento do projeto "Setor Aeronáutico BI" neste repositório. O objetivo do projeto é construir um dashboard interativo e com filtragem de dados para analisar o ecossistema do setor aeronáutico de São José dos Campos e região.</p>

# Objetivo do Projeto
Este projeto tem como objetivo tratar e enriquecer dados do setor aeronáutico com base na RAIS, desenvolvendo um dashboard que apresente a distribuição geográfica das empresas, a geração de empregos, o perfil sociodemográfico dos colaboradores e a evolução temporal dos indicadores, apoiando a tomada de decisão baseada em informações quantitativas.

## Índice
♦ [Integrantes do projeto](#integrantes-do-projeto) <br />
♦ [Product Backlog](#product-backlog) <br />
♦ [Backlog por Sprint](#backlog-por-sprint) <br />
♦ [Documentação das Sprints](#documentação-das-sprints) <br />
♦ [Tecnologias Utilizadas](#tecnologias-utilizadas) <br />

## Integrantes do projeto

| Integrante | Papel | Responsabilidades |
|---|---|---|
| Thiago | Product Owner | Priorização do backlog, alinhamento com o cliente e apresentação do material produzido |
| Júlia | Scrum Master | Acompanhamento das sprints, formatação do Power BI, relacionamento entre CEPs e empresas, atualização da base de dados e tratamento dos dados da RAIS e do ViaCEP |
| Gustavo | Desenvolvimento | Levantamento e tratamento da base RAIS |
| Vitor | Desenvolvimento | Levantamento e tratamento da base RAIS |
| Isabelle | Desenvolvimento | Elaboração do sumário e documentação |
| Amanda | Desenvolvimento | Elaboração do sumário e documentação |

Fonte: Equipe AeroFlow (2026).

## Product Backlog

| Prioridade | ID | User Story |
|---|---|---|
| Alta | US01 | Como cliente, quero visualizar a localização das empresas do setor aeronáutico em São José dos Campos para entender sua distribuição no território. |
| Alta | US02 | Como cliente, quero visualizar a quantidade de vínculos empregatícios do setor para entender sua relevância na economia local. |
| Alta | US03 | Como cliente, quero conhecer o perfil dos colaboradores (gênero e faixa etária) para entender quem atua no setor. |
| Alta | US04 | Como cliente, quero visualizar as faixas salariais do setor para compreender o padrão de remuneração. |
| Alta | US05 | Como cliente, quero visualizar o grau de escolaridade dos colaboradores para entender o nível de qualificação exigido. |
| Média | US06 | Como cliente, quero que os dados das empresas sejam complementados a partir do CEP para identificar sua localização. |
| Média | US07 | Como cliente, quero filtrar as informações por empresa, ocupação e período para realizar análises específicas. |
| Média | US08 | Como cliente, quero visualizar gráficos claros e interativos para facilitar a interpretação dos dados. |
| Baixa | US09 | Como cliente, quero acompanhar a evolução temporal dos indicadores para identificar tendências. |

## Backlog por Sprint

### Sprint 1 — concluída ✅

| Prioridade | ID | User Story |
|---|---|---|
| Alta | US01 | Como cliente, quero visualizar a localização das empresas do setor aeronáutico em São José dos Campos para entender sua distribuição no território. |
| Alta | US02 | Como cliente, quero visualizar a quantidade de vínculos empregatícios do setor para entender sua relevância na economia local. |
| Média | US08 | Como cliente, quero visualizar gráficos claros e interativos para facilitar a interpretação dos dados. |

### Sprint 2 — concluída ✅

| Prioridade | ID | User Story |
|---|---|---|
| Alta | US03 | Como cliente, quero conhecer o perfil dos colaboradores (gênero e faixa etária) para entender quem atua no setor. |
| Alta | US04 | Como cliente, quero visualizar as faixas salariais do setor para compreender o padrão de remuneração. |
| Alta | US05 | Como cliente, quero visualizar o grau de escolaridade dos colaboradores para entender o nível de qualificação exigido. |
| Média | US06 | Como cliente, quero que os dados das empresas sejam complementados a partir do CEP para identificar sua localização. |

### Sprint 3 — em andamento 🔄

| Prioridade | ID | User Story |
|---|---|---|
| Média | US07 | Como cliente, quero filtrar as informações por empresa, ocupação e período para realizar análises específicas. |
| Média | US08 | Como cliente, quero visualizar gráficos claros e interativos para facilitar a interpretação dos dados. |
| Baixa | US09 | Como cliente, quero acompanhar a evolução temporal dos indicadores para identificar tendências. |

## Documentação das Sprints

### Sprint 1
Na Sprint 1, tivemos nosso primeiro contato com a base RAIS. O projeto consiste em um dashboard voltado para o setor aeronáutico, criado em parceria com o Observatório de Desenvolvimento de São José dos Campos - SP e a Fatec. Seu propósito é integrar empresas, colaboradores e localidade, facilitando o acesso à informação e fortalecendo a interatividade dentro do ecossistema aeronáutico local.

https://canva.link/wpgzey7jvw9dtjc
https://youtube.com/@aeroflow-x8g?si=W_WNBgEO48EWG4c-

<img width="1012" height="569" alt="image" src="https://github.com/user-attachments/assets/4d096bc8-7e7d-4c3d-8563-b5334fb59836" />

### Sprint 2
Na Sprint 2, foi realizada a etapa de enriquecimento da base de dados utilizando a API do ViaCEP, permitindo a consulta automatizada de informações a partir dos CEPs cadastrados. Com o uso da linguagem SQL, os dados foram tratados, organizados e relacionados para obter o possível nome e localização das empresas vinculadas ao setor aeronáutico. Após o processamento, as informações foram consolidadas em uma planilha estruturada, servindo como base para análises posteriores e para a construção dos painéis de visualização do projeto.

<img width="960" height="634" alt="image" src="https://github.com/user-attachments/assets/6e88ead2-e69e-4f6f-9aff-11dc5b754eea" />
<img width="1234" height="676" alt="image" src="https://github.com/user-attachments/assets/6b547909-6ef4-4d60-8501-b04b88066603" />

### Sprint 3
Em andamento: filtragem dos dados por empresa, ocupação e período, construção dos gráficos interativos do dashboard e acompanhamento da evolução temporal dos indicadores.

## Tecnologias Utilizadas
<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=github,mysql&theme=light" height="48"/>
  </a>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" height="28" />
</p>

- Base de dados RAIS
- API ViaCEP
- SQL (tratamento e relacionamento dos dados)
- Power BI (construção do dashboard)

</body>
</html>
