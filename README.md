# 🌱 Sistema Especialista — Doenças do Feijoeiro

## 📌 Sobre o Projeto

Projeto acadêmico desenvolvido na disciplina de Inteligência Artificial.

O projeto consiste no desenvolvimento de um Sistema Especialista (SE)
para auxiliar na identificação de doenças do feijoeiro, utilizando
técnicas de Inteligência Artificial Simbólica e Engenharia do Conhecimento.

O sistema foi desenvolvido utilizando a ferramenta Expert SINTA,
com uma base de conhecimento construída a partir de pesquisas
bibliográficas, entrevistas e validações realizadas com um
especialista em Agronomia.

A aplicação busca auxiliar agricultores, profissionais da área e
usuários sem formação técnica na identificação de possíveis doenças,
contribuindo para a detecção precoce e a tomada de decisão no
contexto agrícola.

## 🎯 Objetivos

- Aplicar conceitos de Inteligência Artificial e Sistemas Especialistas;
- Adquirir, organizar e representar o conhecimento de um especialista;
- Construir uma base de conhecimento baseada em regras de produção;
- Auxiliar na identificação de doenças do feijoeiro;
- Desenvolver uma interface interativa e acessível ao usuário;
- Validar o conhecimento adquirido por meio de estudos de caso
  e entrevistas com o especialista;
- Aplicar a Inteligência Artificial na resolução de problemas reais.

## 🛠️ Tecnologias e Conceitos Utilizados

- Expert SINTA;
- Inteligência Artificial Simbólica;
- Sistemas Especialistas;
- Engenharia do Conhecimento;
- Regras de Produção (IF-THEN);
- Árvores de Decisão;
- Base de Conhecimento;
- Motor de Inferência;
- Fatores de Certeza.

## 🌾 Domínio da Aplicação

O domínio de aplicação do sistema é a Agronomia, com foco
na identificação de doenças que afetam as plantas de feijão.

A detecção precoce de doenças representa um desafio para os
produtores agrícolas. Dessa forma, o sistema busca auxiliar
na identificação de possíveis doenças com base nos sintomas
observados nas diferentes partes da planta.

### Público-alvo

- Agricultores;
- Produtores rurais;
- Profissionais da Agronomia;
- Estudantes;
- Usuários com ou sem conhecimento técnico na área.

## 🔍 Doenças Identificadas

O sistema possui uma base de conhecimento que contempla
19 grupos de doenças do feijoeiro.

| Nº | Doença |
|---|---|
| 1 | Antracnose |
| 2 | Mancha Angular |
| 3 | Ferrugem |
| 4 | Mancha de Alternaria |
| 5 | Oídio |
| 6 | Sarna |
| 7 | Crestamento Bacteriano Comum |
| 8 | Murcha de Curtobacterium |
| 9 | Mela do Feijoeiro |
| 10 | Podridão Radicular Seca |
| 11 | Murcha de Fusarium |
| 12 | Mofo Branco |
| 13 | Podridão Radicular de Rhizoctonia |
| 14 | Podridão do Colo |
| 15 | Podridão Cinzenta do Caule |
| 16 | Mosaico Dourado do Feijoeiro |
| 17 | Vírus do Mosqueado Suave do Caupi |
| 18 | Mosaico Comum e Mosaico Comum Necrótico |
| 19 | Mosaico Rugoso |

## 🧠 Engenharia do Conhecimento

O processo de aquisição do conhecimento foi realizado por
meio de métodos explícitos, incluindo:

- Pesquisa bibliográfica;
- Estudo e análise de documentação;
- Consulta a artigos científicos e materiais técnicos;
- Entrevistas com especialista;
- Levantamento de sintomas e características das doenças;
- Validação e refinamento do conhecimento adquirido.

### 1. Aquisição Inicial do Conhecimento

Nesta etapa, foram realizadas entrevistas desestruturadas
com o especialista, buscando compreender o domínio da aplicação,
identificar os principais sintomas das doenças e esclarecer
os termos técnicos utilizados na Agronomia.

### 2. Estruturação do Conhecimento

As informações coletadas foram organizadas para a construção
da base de conhecimento, das árvores de decisão e das regras
de produção utilizadas pelo sistema.

### 3. Validação e Refinamento

As regras inicialmente elaboradas foram apresentadas ao
especialista para avaliação, correção e refinamento.

Também foram realizadas demonstrações do sistema e simulações
de estudos de caso, verificando a coerência entre os resultados
obtidos e o conhecimento do especialista.

## 📐 Representação do Conhecimento

A representação do conhecimento foi realizada utilizando
regras de produção (IF-THEN), associando condições observadas
na planta a possíveis conclusões.

### Estrutura das Regras

```text
SE [condição]
E [condição]
ENTÃO [conclusão]
CNF [coeficiente de certeza]
```

O sistema possui 19 regras principais, construídas a partir
do conhecimento adquirido durante as pesquisas e entrevistas.

### Árvore de Decisão

A árvore de decisão foi utilizada para organizar os sintomas,
as condições e os possíveis diagnósticos, auxiliando na
estruturação da base de conhecimento.

<!-- Adicionar imagem da árvore de decisão -->
<!-- ![Árvore de decisão](images/arvore-decisao.png) -->

## ⚙️ Funcionamento do Sistema

O sistema apresenta uma interface interativa baseada em
perguntas e respostas.

A sequência de perguntas prioriza os sintomas mais facilmente
identificáveis pelo usuário, considerando as características
observadas nas diferentes partes da planta.

O funcionamento ocorre da seguinte maneira:

1. O usuário inicia uma consulta;
2. O sistema apresenta perguntas relacionadas aos sintomas;
3. O usuário informa as características observadas na planta;
4. O motor de inferência avalia as regras da base de conhecimento;
5. O sistema apresenta uma possível doença;
6. São apresentadas informações e recomendações relacionadas
   ao resultado.

### Fluxo de Funcionamento

```mermaid
flowchart TD
    A[Início da consulta] --> B[Identificação dos sintomas]
    B --> C[Perguntas e respostas]
    C --> D[Motor de inferência]
    E[Base de conhecimento] --> D
    D --> F[Possível diagnóstico]
    F --> G[Recomendações ao usuário]
```

## 💻 Interface do Sistema

A interface foi desenvolvida utilizando o Expert SINTA,
com perguntas formuladas em linguagem acessível, buscando
reduzir as dificuldades relacionadas ao vocabulário técnico.

### Interface Inicial

<!-- ![Interface inicial](images/interface-inicial.png) -->

### Base de Conhecimento e Regras

<!-- ![Base de conhecimento](images/regras.png) -->

### Interação com o Usuário

<!-- ![Perguntas e respostas](images/perguntas.png) -->

### Resultado da Consulta

<!-- ![Resultado](images/diagnostico.png) -->

### Recurso de Ajuda

O sistema disponibiliza o botão "Por quê?", permitindo ao
usuário consultar informações adicionais e explicações
sobre as perguntas apresentadas.

<!-- ![Recurso de ajuda](images/ajuda.png) -->

## 🧪 Estudos de Caso

Foram realizadas simulações de situações observadas em
lavouras de feijão para avaliar o funcionamento do sistema.

### Estudo de Caso 1 — Mancha Angular

**Sintomas apresentados:**

- Manchas marrons nas folhas;
- Manchas angulares com regiões amareladas;
- Lesões alongadas no caule;
- Manchas circulares escuras nas vagens.

**Resultado:** Mancha Angular
(*Pseudocercospora griseola*).

<!-- ![Estudo de caso 1](images/mancha-angular.png) -->

### Estudo de Caso 2 — Antracnose

**Sintomas apresentados:**

- Necrose nas nervuras das folhas;
- Lesões alongadas de coloração avermelhada;
- Lesões circulares deprimidas nas vagens;
- Enrugamento das vagens novas;
- Manchas escuras nas sementes.

**Resultado:** Antracnose
(*Colletotrichum lindemuthianum*).

<!-- ![Estudo de caso 2](images/antracnose.png) -->

## 🤝 Participação do Especialista

O desenvolvimento do sistema contou com a colaboração
do engenheiro agrônomo Paulo Cesar Lopes, profissional
especialista do IDR-IAPAR.

Foram realizadas cinco reuniões entre outubro e novembro
de 2025, envolvendo:

- Compreensão do domínio da aplicação;
- Validação dos materiais de referência;
- Esclarecimento de termos técnicos;
- Revisão das regras de produção;
- Demonstração e testes do sistema;
- Refinamento e validação da base de conhecimento.

## 📊 Resultados Obtidos

O sistema foi avaliado por meio de estudos de caso e
validações realizadas com o especialista.

Os testes realizados demonstraram a capacidade do sistema
de relacionar os sintomas informados às doenças contempladas
na base de conhecimento.

O projeto também demonstrou a possibilidade de utilizar
Sistemas Especialistas como ferramentas de apoio à tomada
de decisão no setor agrícola.

A aplicação possui caráter acadêmico e não substitui
a avaliação de um profissional especializado.

## 🚧 Desafios Encontrados

- Compreensão do domínio da Agronomia;
- Aquisição e organização do conhecimento especializado;
- Conversão de termos técnicos em linguagem acessível;
- Identificação de sintomas semelhantes entre diferentes doenças;
- Construção e refinamento das regras de produção;
- Estruturação da árvore de decisão;
- Limitações da interface do Expert SINTA.

## 🔮 Melhorias Futuras

- Inclusão de imagens ilustrativas dos sintomas;
- Modernização da interface;
- Desenvolvimento de uma versão web ou mobile;
- Ampliação da base de conhecimento;
- Atualização das informações sobre doenças e cultivares;
- Realização de testes com agricultores e profissionais da área.

## 🚀 Como Executar

### Pré-requisitos

- Software Expert SINTA;
- Arquivo da base de conhecimento do projeto.

### Execução

1. Faça o download dos arquivos deste repositório;
2. Abra o Expert SINTA;
3. Carregue a base de conhecimento do sistema;
4. Inicie uma consulta;
5. Responda às perguntas apresentadas;
6. Visualize o resultado da consulta.

## 📖 Principais Referências

- WENDLAND; LOBO JUNIOR; FARIA (2018).
- CANALE; RIBEIRO; CASTILHOS; WORDELL FILHO (2021).
- AIRES (2023).
- CHINELATO (2024).
- Materiais técnicos e científicos da Embrapa.
- Entrevistas com especialista em Agronomia.

## 💡 Conhecimentos Adquiridos

Durante o desenvolvimento do projeto, foram aplicados e
aprofundados conhecimentos relacionados a:

- Inteligência Artificial Simbólica;
- Desenvolvimento de Sistemas Especialistas;
- Engenharia do Conhecimento;
- Aquisição e representação do conhecimento;
- Construção de bases de conhecimento;
- Regras de produção;
- Árvores de decisão;
- Mecanismos de inferência;
- Levantamento de requisitos;
- Pesquisa científica;
- Testes e validação de sistemas;
- Comunicação interdisciplinar;
- Trabalho em equipe;
- Resolução de problemas.

## 🎓 Informações Acadêmicas

- **Disciplina:** Inteligência Artificial
- **Trabalho:** Projeto 03 — Sistema Especialista
- **Domínio:** Agronomia, IA, Sistema Especialista
- **Ano:** 2025

## 👩‍💻 Autoras

- Gisele Vitória Cassuboski
- Bruna Luiza Stefaneli Eyng

### Especialista colaborador

- Paulo Cesar Lopes — Engenheiro Agrônomo, IDR-IAPAR.
