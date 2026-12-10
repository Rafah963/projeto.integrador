# DermaCheck — Projeto Integrador (Aponti Academy · Trilha Análise de Dados)

Análise de dados de lesões de pele para responder a pergunta principal do desafio:

> Quais características e padrões presentes nos dados estão associados à identificação de lesões cutâneas potencialmente suspeitas, e como esses padrões podem apoiar a detecção precoce e o encaminhamento?

**Grupo:** Fabio, Jefferson, Luana, Ewerton, Hilana, Evaldo e Severo.

## Principais resultados

- **Dados:** 6 bases públicas (HAM10000, ISIC 2019, MILK10k, PAD-UFES-20, Derm7pt e Fitzpatrick17k). São 42.395 imagens, que viram 24.323 lesões, divididas em 8 tipos.
- **Lesão suspeita:** melanoma, carcinoma basocelular, carcinoma espinocelular ou ceratose actínica.
- **Padrões:**
  - as lesões suspeitas aumentam com a idade e aparecem mais em pele exposta ao sol;
  - os sintomas relatados pelo paciente são o que mais separa suspeitas de benignas.
- **Modelo (regressão logística):** comparamos com árvore de decisão e random forest. A nota final saiu do teste, com lesões que o modelo nunca viu.
  - **Modelo A** (idade, sexo e local do corpo):
    - recall de 90%;
    - especificidade de 50%;
    - ROC-AUC de 0,79.
  - **Modelo B** (com sintomas):
    - precisão de 94%;
    - ROC-AUC de 0,88;
    - recall de 82%, num teste de só 267 lesões.
- **Taxas e comparações:** 44,9% das lesões são suspeitas, mas a taxa vai de 4,9% abaixo de 30 anos a 68,9% aos 75 ou mais (14 vezes). Em pele exposta ao sol, é 62,8%, contra 32,4% em pele coberta. Sangrar é 18 vezes mais comum nas suspeitas do que nas benignas.
- **Nossa base × Brasil (INCA):** o melanoma é 3,4% dos cânceres de pele no Brasil, mas 31,7% na base. Por isso as taxas servem para comparar grupos, não para estimar a frequência na população.
- **Explicabilidade:** sangrar multiplica por 8 a chance de a lesão ser suspeita, e coçar, por 6. Sem os sintomas, o modelo vira uma regra de idade.

## Estrutura do repositório

```
├── documentos/      relatório final, slides, roteiro, folha de estudo e storytelling (PDF)
├── notebooks/       código documentado, já executado com os resultados
├── saida/           base tratada, dicionário, indicadores e resultados do modelo (CSV)
├── DermaCheck_planilha.xlsx
└── requirements.txt
```

## Entregas (seção 22 do material de apoio)

| Entrega | Onde está |
| --- | --- |
| 22.1 Base tratada | `saida/base_por_lesao.csv` |
| 22.2 Dicionário de dados | `saida/dicionario_de_dados.csv` e aba "Dicionário de dados" da planilha |
| 22.3 Análise exploratória | `notebooks/02_analise_exploratoria.ipynb` |
| 22.4 Indicadores | `saida/indicadores_registros.csv`, aba "Indicadores" da planilha e dashboard |
| 22.5 Visualizações | gráficos dos notebooks e do relatório; `saida/taxas_*.csv` |
| 22.6 Dashboard | painel interativo (link enviado à banca) |
| 22.7 Modelo analítico | `notebooks/03_modelagem_e_explicabilidade.ipynb` |
| 22.8 Avaliação | `saida/modelo_avaliacao_teste.csv`, relatório (seção 7) e aba "Modelo (avaliação)" |
| 22.9 Código documentado | `notebooks/01` a `04` |
| 22.10 Relatório final | `documentos/1 - Relatório final.pdf` |

## Notebooks

1. `01_tratamento_e_dicionario.ipynb`: une as bases e trata os dados. Também gera o dicionário de dados e os indicadores de registros válidos e descartados.
2. `02_analise_exploratoria.ipynb`: análise exploratória dos tipos de lesão, das causas, da idade, do local do corpo, dos sintomas e dos subtipos. A seção 8 calcula as taxas, as proporções e as comparações, incluindo a regra do ABCDE e a comparação com o INCA.
3. `03_modelagem_e_explicabilidade.ipynb`: modelagem e explicabilidade:
   - treina e compara regressão logística, árvore de decisão e random forest;
   - calcula as métricas;
   - mostra as matrizes de confusão;
   - faz a explicabilidade e a análise de erros por grupo.
4. `04_anexo_ia_do_app.ipynb` (anexo): avalia a IA do aplicativo DermaCheck.

Os notebooks já vêm com os resultados salvos, então dá para ler direto no GitHub.

## Documentos

| Arquivo | Para quê |
| --- | --- |
| `1 - Relatório final.pdf` | entrega 22.10, com as seções 5.1 a 5.3 de taxas, sinais de alerta e comparação com o Brasil |
| `2 - Slides da apresentação.pdf` | 8 slides para 5 minutos, mais 1 de apoio |
| `3 - Roteiro da apresentação (5 min, 1 pessoa).pdf` | a fala de cada slide |
| `4 - Folha de estudo para a apresentação.pdf` | números para saber de cor e respostas para as perguntas da banca |
| `5 - Storytelling dos dados.pdf` | o projeto contado em 6 atos, com os conceitos de análise de dados explicados |

## Como rodar

1. Coloque a pasta `02_dados` do pacote DermaCheck_FAP (fornecido pelo curso) dentro de `notebooks/`. Ela não está no repositório.
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
   No VS Code, também dá para rodar a primeira célula de cada notebook e reiniciar o kernel.
3. Rode na ordem 01 → 02 → 03. O 04 é anexo.

## Aviso

Este é um trabalho acadêmico. Os modelos não fazem diagnóstico e não substituem a avaliação de um dermatologista.
