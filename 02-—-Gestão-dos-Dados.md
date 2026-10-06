##

Plano de gestão de dados SESAM no [FioDMP](https://fiodmp.fiocruz.br/BH6IMFS)

## Estrutura recomendada do repositório

```text
SESAM/
├── README.md
├── data/
│   ├── raw/
│      └── documentação da fonte
│   ├── harmonized/
│   ├── derived/
│   └── README.md
├── metadata/
│   ├── datasets/
│   └── variables/
├── R/scripts
├── python/scripts
├── outputs/
│   ├── figures/
│   ├── tables/
│   └── maps/
├── docs/
└── .github/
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

## Código

Todo script deve:

- ter nome descritivo;
- possuir cabeçalho com objetivo;
- informar dependências;
- evitar caminhos absolutos;
- registrar parâmetros;
- gerar logs quando necessário;
- ser versionado no Git.

## Ambientes

Para cada análise, registrar:

- versão do R/Python;
- sistema operacional;
- pacotes;
- versões dos pacotes;
- dependências externas;
- data de execução.

## Controle de versão

Utilizar Git para:

- código;
- documentação;
- metadados;
- workflows;
- arquivos pequenos necessários à reprodução.

Evitar colocar no Git:

- dados brutos grandes;
- dados pessoais;
- dados restritos;
- credenciais;
- tokens;
- arquivos temporários.

## Checklist antes de publicar

- [ ] Fonte identificada
- [ ] Licença verificada
- [ ] Metadados preenchidos
- [ ] Variáveis documentadas
- [ ] Dados sensíveis removidos/protegidos
- [ ] Código versionado
- [ ] Dependências registradas
- [ ] Resultado validado
- [ ] Limitações descritas
- [ ] Citação definida

Qualquer transformação deve ser realizada por código ou procedimento documentado, gerando uma nova versão ou camada.