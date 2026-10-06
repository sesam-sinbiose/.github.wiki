## Padrão

O SESAM adotará como referência a **ISO 19115-1:2014 — Geographic information**, especialmente para conjuntos de dados geográficos.

## Documentação da fonte

Para cada fonte, registrar:

- nome;
- instituição responsável;
- URL ou referência;
- versão/data de acesso;
- período coberto;
- área coberta;
- unidade de observação;
- indicadores;
- resolução espacial;
- resolução temporal;
- licença;
- restrições;
- limitações;
- método de processamento;
- responsável pela integração.

## Ficha de metadados — modelo

| Campo | Descrição |
|---|---|
| `dataset_id` | Identificador único |
| `title` | Nome do conjunto |
| `abstract` | Resumo |
| `creator` | Responsável |
| `institution` | Instituição |
| `date_created` | Data de criação |
| `date_updated` | Data de atualização |
| `version` | Versão |
| `spatial_extent` | Extensão espacial |
| `temporal_extent` | Extensão temporal |
| `crs` | Sistema de referência |
| `spatial_resolution` | Resolução espacial |
| `temporal_resolution` | Resolução temporal |
| `variables` | Variáveis |
| `quality` | Informação de qualidade |
| `lineage` | Linhagem |
| `license` | Licença |
| `access` | Nível de acesso |
| `citation` | Forma de citação |

## Recomendações

Cada repositório deve possuir:

1. arquivo de dados;
2. dicionário de dados;
3. metadados;
4. README;
5. script de processamento;
6. versão;
7. informação sobre licença e acesso.

Dados sensíveis ou restritos devem possuir **metadados públicos mesmo quando o arquivo de dados não puder ser disponibilizado**.
