# Love City — Análise e arquitetura

## 1. Análise crítica da proposta

### O que está bem definido

- O escopo é interno e pequeno, com cinco usuários previstos.
- O produto tem três perguntas norteadoras: quanto vender, se o estoque é suficiente e o que repor.
- A previsão deve exibir confiança e sinalizar quando o histórico for insuficiente.
- A arquitetura proposta é um monólito modular.

### Lacunas e riscos a tratar

1. **Itens vendidos e insumos são entidades diferentes.** A venda registra um item do cardápio; o estoque controla insumos. A ficha técnica liga os dois.
2. **Reposição depende de prazo e ciclo de compra.** Lead time e frequência de compra precisam ser conhecidos para calcular ponto de reposição e quantidade sugerida.
3. **Unidades de compra e consumo precisam ser convertidas.** Um insumo deve ter unidade base e fator de conversão da embalagem comprada (por exemplo, caixa com 12 garrafas de 1 L, consumo em doses de 50 ml).
4. **Rupturas distorcem a demanda observada.** Uma venda zero em dia sem estoque não significa demanda zero; esses períodos precisam ser identificados e tratados.
5. **Dia fechado não equivale a dia sem venda.** Um calendário de funcionamento evita distorções nas médias.
6. **Perdas, validade e consumo interno importam.** Quebras, desperdício e cortesias devem poder ser registrados. A divergência entre saldo teórico e contagem física ajuda a identificar essas ocorrências.
7. **Nomes de venda variam nas planilhas.** Um cadastro de aliases deve ligar descrições distintas ao mesmo item do cardápio.
8. **Previsto versus realizado requer histórico de previsões.** Cada execução deve ser persistida desde o início, mesmo que a tela comparativa venha depois.
9. **O índice de saúde do estoque ainda não tem definição.** A hipótese inicial está na seção 5.
10. **Os perfis de acesso precisam ser confirmados.** Gestor e Operador são uma hipótese inicial.
11. **A precisão depende dos dados disponíveis.** Para itens esporádicos e pouco histórico, a previsão deve ser apresentada como faixa. Sazonalidade anual exige mais de um ano de dados.

## 2. Stack recomendada

| Camada | Escolha | Motivo |
|---|---|---|
| Backend e telas | Django em monólito | Autenticação, sessões, permissões, ORM, migrações e administração integrados; um único deploy. |
| Banco de dados | PostgreSQL | Dados relacionais e consultas analíticas, como agregações por dia da semana e janelas temporais. |
| Frontend | Templates Django + HTMX + TypeScript pontual | Evita uma SPA e uma API separada; TypeScript fica restrito a interações mais ricas, como gráficos e mapeamento de colunas. |
| Gráficos | Chart.js | Leve e suficiente para o dashboard previsto. |
| Planilhas | pandas, openpyxl e xlrd | Leitura de CSV, XLS e XLSX por uma interface comum. |
| Previsão | Python e pandas; statsmodels quando necessário | Estatística clássica no MVP, sem dependência de aprendizado de máquina. |
| Tarefas agendadas | Comando Django + cron da plataforma | Recalcula previsões e alertas diariamente sem introduzir Celery ou Redis. |
| Hospedagem | Um contêiner + PostgreSQL gerenciado | Arquitetura simples de operar. Render, Fly.io e Railway são opções a avaliar; a estimativa inicial é US$ 5–15/mês. |

### Respostas às alternativas avaliadas

- **Python é adequado?** Sim. O núcleo do produto envolve tratamento de dados e previsão, e uma evolução futura para ML pode permanecer na mesma base de código.
- **Rails agrega vantagem?** É igualmente capaz de funcionar como monólito, mas não oferece uma vantagem clara para este caso e desloca a evolução para análise de dados.
- **Backend independente ou Cloud Functions?** Não são necessários; o próprio monólito atende como backend.
- **Firestore é adequado?** Não é a melhor opção: consultas relacionais e agregações exigiriam código e pré-agregações adicionais.
- **Qual a alternativa mais simples?** Um processo, um banco relacional e um deploy. Firebase Auth e Hosting deixam de ser necessários.

## 3. Arquitetura

O sistema será um monólito modular, organizado em apps Django com responsabilidades claras:

| App | Responsabilidade |
|---|---|
| `accounts` | Usuários, perfis (Gestor/Operador) e login; sem cadastro público. |
| `catalog` | Categorias, itens do cardápio, fichas técnicas e aliases de nomes. |
| `inventory` | Insumos, movimentações, contagens e saldo. |
| `sales` | Upload, mapeamento de colunas, validação, prévia, deduplicação e vendas. |
| `forecasting` | Previsões, estoque de segurança, ponto de reposição e backtesting. |
| `alerts` | Geração e ciclo de vida dos alertas internos. |
| `dashboard` | Indicadores consolidados e índice de saúde. |

**Dependências:** `forecasting` consulta `sales`, `catalog` e `inventory`, sem ser chamado por eles. `alerts` e `dashboard` consomem os resultados. O cálculo de previsão deve ficar em funções puras — uma série entra e uma previsão sai — para que possa ser validado sem acesso ao banco.

### Fluxo de importação de vendas

1. Upload e detecção do formato e das colunas.
2. Mapeamento das colunas para os campos do sistema; o mapeamento pode ser salvo e reutilizado.
3. Validação linha a linha.
4. Associação dos nomes da planilha aos itens do cardápio; nomes não reconhecidos ficam pendentes de associação.
5. Prévia com erros e possíveis duplicidades.
6. Confirmação e gravação das vendas em uma transação.
7. Baixa teórica dos insumos a partir das fichas técnicas.
8. Recálculo de previsões e alertas.

Cada importação é identificada por lote e deve poder ser desfeita.

### Fluxo de previsão

1. Montar uma série diária por item do cardápio, tratando dias fechados e períodos de ruptura.
2. Prever a demanda para os próximos N dias.
3. Converter a previsão em consumo de insumos pelas fichas técnicas.
4. Comparar o consumo projetado com o saldo disponível.
5. Calcular cobertura, ponto de reposição, quantidade recomendada e status.
6. Persistir a execução e gerar alertas.

### Segurança e operação

- Sessões Django sobre HTTPS e senhas armazenadas com o hash padrão do Django.
- Usuários criados pelo Gestor, com permissões por perfil.
- Proteção CSRF nativa e validação de tipo e tamanho dos arquivos enviados.
- Backup diário do banco e trilha de auditoria para alterações de estoque.

## 4. Modelo conceitual de dados

O detalhamento das entidades, campos e relacionamentos está em [Modelo de dados](02-modelo-de-dados.md).

## 5. Previsão de demanda — hipótese inicial

O método deve ser refinado na Etapa 4 do MVP.

- **Menos de 14 dias com venda:** sinalizar “histórico insuficiente”, sem apresentar número.
- **De 14 a 56 dias:** média móvel simples, com confiança baixa.
- **Oito semanas ou mais:** média ponderada por dia da semana, com fator de tendência.
- **Itens esporádicos:** usar taxa média sem presumir padrão semanal.

Manter separados três conceitos:

- **Previsão:** consumo esperado.
- **Estoque de segurança:** margem calculada a partir do erro histórico da previsão e do lead time.
- **Ponto de reposição:** consumo previsto durante o lead time mais o estoque de segurança.

A reposição recomendada será o consumo previsto até a próxima entrega, mais a segurança, menos o saldo atual, arredondado para múltiplos da embalagem de compra.

A confiança será derivada do tamanho do histórico e do erro medido em backtesting, incluindo WAPE e viés, e apresentada como alta, média ou baixa.

**Índice de saúde — hipótese:** cada insumo recebe um status conforme sua cobertura em dias frente ao lead time: ruptura iminente, atenção, saudável ou excesso. O índice geral, de 0 a 100, representa a proporção de insumos saudáveis, ponderada pela importância nas vendas. Os limiares e a ponderação devem ser validados.

As previsões serão atualizadas após importações confirmadas, movimentações relevantes e uma vez ao dia.

## 6. MVP proposto

| Etapa | Entrega |
|---|---|
| 1. Fundação | Projeto, login, perfis, deploy e backup. |
| 2. Estoque | Cadastro de insumos, movimentações, contagem e histórico. |
| 3. Cardápio e fichas técnicas | Cadastro e importação das fichas existentes. |
| 4. Importação de vendas | Upload, mapeamento, prévia, aliases, deduplicação e baixa teórica. |
| 5. Previsão e indicadores | Consumo médio, previsão, cobertura, reposição e confiança. |
| 6. Alertas e dashboard | Alertas internos e painel com índice de saúde. |

Cada etapa deve ser utilizável antes de iniciar a seguinte.

### Fora do MVP

Aprendizado de máquina, integração direta com o sistema de caixa, módulo de compras e fornecedores, notificações por e-mail ou WhatsApp, análise por horário e tela de previsto versus realizado. Os dados necessários à comparação serão registrados a partir da Etapa 5.

### Critérios de conclusão

- Um colaborador consegue importar uma planilha real sem ajuda.
- O saldo teórico fica dentro de uma tolerância acordada em relação à contagem física.
- Todo insumo com ficha técnica mostra cobertura e reposição recomendada, ou “histórico insuficiente”.
- Um teste retroativo com dados reais mostra alertas de ruptura antes da ruptura.
- O sistema está em produção para os cinco usuários previstos.

### Riscos principais

O formato e a qualidade da planilha do caixa ainda são desconhecidos e representam o maior risco. Também há risco de fichas técnicas desatualizadas, falta de disciplina para lançar entradas e contagens, histórico curto e expectativa de precisão acima do que os dados permitem.
