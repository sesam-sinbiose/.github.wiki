## Arquitetura geral

A arquitetura do SESAM deve separar **dados brutos**, **dados harmonizados**, **dados analíticos** e **produtos finais**.

```text
FONTES ORIGINAIS
      |
      v
01_raw
      |
      |-- documentação da fonte
      |-- controle de versão
      v
02_harmonized
      |
      |-- nomes padronizados
      |-- códigos territoriais
      |-- datas
      |-- taxonomia
      |-- unidades
      |-- metadados
      v
03_outputs
      |
      |-- mapas
      |-- figuras
      |-- tabelas
      |-- relatórios
      |-- documentação
04_code
      |
      |-- scripts_harmonização
      |-- scripts_indicadores
      |-- scripts_outputs

```

## Dimensão dos dados

- Environmental

-  Biodiversity

- Epidemiological

-  Socioeconomic

- Ecological Interactions

## Unidade espacial

Sempre que possível, cada registro espacial deve possuir:

- identificador territorial;
- tipo de unidade espacial;
- código oficial IBGE;
- nome padronizado;
- latitude/longitude;
- sistema de referência espacial;
- resolução espacial;
- data ou período de referência.

## Unidade temporal

As datas devem ser armazenadas em formato padronizado e acompanhadas de informação sobre sua resolução:

- dia;
- mês;
- ano;
- período;
- série temporal.

## Identificadores

Utilizar identificadores estáveis para:

- espécies;
- municípios;
- estados;
- territórios;
- registros;
- fontes;
- variáveis;
- versões de datasets.

## Regra de ouro

**Nunca sobrescrever o dado original.**

Qualquer transformação deve ser realizada por código ou procedimento documentado, gerando uma nova versão ou camada.