# Love City — Gestão de Estoque e Previsão de Demanda

Sistema interno para apoiar o Love City nas decisões de vendas, estoque e reposição com dados, substituindo estimativas informais por previsões acompanhadas de confiança e limites claros.

## Planejamento

Esta primeira entrega documenta a análise e a arquitetura propostas, antes de qualquer código de aplicação:

- [Análise e arquitetura](docs/01-analise-e-arquitetura.md)
- [Modelo de dados e diagrama ER](docs/02-modelo-de-dados.md)
- [Perguntas em aberto](docs/03-perguntas-em-aberto.md)

## Premissas validadas

- A maioria dos itens do cardápio tem ficha técnica.
- Ainda não há uma planilha real de vendas disponível; o formato de importação é uma hipótese a validar.
- Stack proposta: monólito em Python com Django e PostgreSQL.
- O estoque será acompanhado por entradas e contagens manuais, além de baixas teóricas calculadas a partir das vendas importadas e das fichas técnicas.

## Próximas etapas

O MVP está dividido em seis entregas incrementais, descritas na análise: fundação, estoque, cardápio e fichas técnicas, importação de vendas, previsão e indicadores, alertas e dashboard. As perguntas em aberto devem ser respondidas à medida que cada etapa for detalhada.
