# Love City — Modelo de dados

## Entidades

| Entidade | Campos principais | Observações |
|---|---|---|
| `User` | nome, e-mail, perfil, ativo | Perfis iniciais propostos: Gestor e Operador. |
| `Category` | nome, tipo (cardápio/insumo) | Categoriza itens vendidos e insumos. |
| `MenuItem` | nome, categoria, código externo, preço, ativo | Item vendido ao cliente. |
| `StockItem` | nome, categoria, unidade base, saldo atual, estoque mínimo, estoque ideal, custo unitário, lead time em dias, embalagem de compra, atualizado em | Insumo controlado no estoque. O saldo atual é um cache calculado a partir das movimentações, nunca editado diretamente. |
| `RecipeComponent` | item do cardápio, insumo, quantidade por unidade vendida, fator de perda | Compõe a ficha técnica e converte vendas em consumo teórico. |
| `ProductAlias` | nome bruto da planilha, item do cardápio | Resolve variações de nomenclatura do sistema de caixa. |
| `ImportMapping` | nome do modelo, mapa coluna → campo | Permite reutilizar o mapeamento de uma planilha. |
| `SalesImport` | arquivo, hash, usuário, status, período coberto, contagem de linhas e erros | Lote rastreável e reversível. |
| `Sale` | lote, item do cardápio, data, hora opcional, quantidade, preço unitário, total, hash da linha | Venda importada. |
| `StockMovement` | insumo, tipo (entrada, baixa por venda, contagem, perda, ajuste), quantidade, saldo resultante, motivo, usuário, data, lote de origem | Registro imutável de entradas e variações do saldo. |
| `ForecastRun` | data da execução, método, parâmetros | Identifica uma rodada de previsão. |
| `ForecastDaily` | execução, insumo ou item, data-alvo, previsto, faixa inferior/superior, confiança | Persiste cada valor previsto para comparação posterior. O alvo — item vendido ou insumo — deve ser explícito no modelo físico. |
| `Alert` | insumo, tipo, severidade, mensagem, recomendação, status, criado em, resolvido em | Ciclo de vida dos alertas de estoque. |
| `BusinessDay` | data, aberto/fechado, evento atípico opcional | Diferencia dias fechados de dias abertos sem vendas e registra eventos especiais. |

## Relacionamentos

- `MenuItem` N—N `StockItem` por meio de `RecipeComponent`.
- `SalesImport` 1—N `Sale`.
- `StockItem` 1—N `StockMovement`, `ForecastDaily` e `Alert`.
- `ForecastRun` 1—N `ForecastDaily`.
- `MenuItem` 1—N `ProductAlias`.
- `Category` 1—N `MenuItem` ou `StockItem`, conforme o tipo.
- `User` 1—N `SalesImport` e `StockMovement` como autor das operações.

## Diagrama ER

```mermaid
erDiagram
    USER ||--o{ SALES_IMPORT : cria
    USER ||--o{ STOCK_MOVEMENT : registra
    CATEGORY ||--o{ MENU_ITEM : classifica
    CATEGORY ||--o{ STOCK_ITEM : classifica
    MENU_ITEM ||--o{ RECIPE_COMPONENT : possui
    STOCK_ITEM ||--o{ RECIPE_COMPONENT : compoe
    MENU_ITEM ||--o{ PRODUCT_ALIAS : reconhecido_por
    SALES_IMPORT ||--o{ SALE : contem
    MENU_ITEM ||--o{ SALE : vendido
    STOCK_ITEM ||--o{ STOCK_MOVEMENT : movimentado
    FORECAST_RUN ||--o{ FORECAST_DAILY : gera
    STOCK_ITEM ||--o{ ALERT : monitorado
    STOCK_ITEM ||--o{ FORECAST_DAILY : previsto
    BUSINESS_DAY ||--o{ SALE : registra

    USER {
        int id PK
        string name
        string email
        string role
        boolean active
    }
    CATEGORY {
        int id PK
        string name
        string kind
    }
    MENU_ITEM {
        int id PK
        int category_id FK
        string name
        string external_code
        decimal price
        boolean active
    }
    STOCK_ITEM {
        int id PK
        int category_id FK
        string name
        string base_unit
        decimal current_balance
        decimal minimum_stock
        decimal ideal_stock
        decimal unit_cost
        int lead_time_days
        string purchase_package
    }
    RECIPE_COMPONENT {
        int id PK
        int menu_item_id FK
        int stock_item_id FK
        decimal quantity
        decimal loss_factor
    }
    PRODUCT_ALIAS {
        int id PK
        int menu_item_id FK
        string raw_name
    }
    SALES_IMPORT {
        int id PK
        int user_id FK
        string file_hash
        string status
        date period_start
        date period_end
    }
    SALE {
        int id PK
        int sales_import_id FK
        int menu_item_id FK
        date business_date
        time sale_time
        decimal quantity
        decimal unit_price
        decimal total
        string row_hash
    }
    STOCK_MOVEMENT {
        int id PK
        int stock_item_id FK
        int user_id FK
        string movement_type
        decimal quantity
        decimal resulting_balance
        string reason
        datetime created_at
    }
    FORECAST_RUN {
        int id PK
        datetime executed_at
        string method
        string parameters
    }
    FORECAST_DAILY {
        int id PK
        int forecast_run_id FK
        int stock_item_id FK
        date target_date
        decimal forecast
        decimal lower_bound
        decimal upper_bound
        string confidence
    }
    ALERT {
        int id PK
        int stock_item_id FK
        string kind
        string severity
        string status
        datetime created_at
        datetime resolved_at
    }
    BUSINESS_DAY {
        int id PK
        date business_date
        boolean is_open
        string unusual_event
    }
```

> O diagrama representa o recorte de previsão de estoque. A entidade `ForecastDaily` foi descrita conceitualmente para item vendido ou insumo; no modelo físico, use um alvo explícito para evitar referências ambíguas. O relacionamento com `BusinessDay` pode ser implementado por data, sem exigir uma chave estrangeira por venda.

## Regras de integridade e índices

- O saldo do insumo é a soma das movimentações. `current_balance` pode ser mantido como cache, mas nunca editado diretamente.
- Uma contagem física gera uma movimentação de ajuste pela diferença e preserva o histórico.
- A venda deve ser única pelo hash da linha; um arquivo repetido deve ser bloqueado pelo hash do lote.
- Um produto de revenda (por exemplo, lata ou garrafa) pode ter uma ficha técnica com um único insumo e quantidade 1 na unidade de controle apropriada.
- Índices propostos: `Sale(data, item)`, `StockMovement(insumo, data)` e `ForecastDaily(data-alvo, insumo)`.
- Quantidades, unidades e embalagens devem ser normalizadas para a unidade base do insumo antes de atualizar o saldo.
