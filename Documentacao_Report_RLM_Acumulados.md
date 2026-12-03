# Report RLM – Acumulados (CUM): documentação

Documento de referência do report **RLM** (página **Acumulados**): o que ele mostra, de onde vêm os dados, como cada medida funciona e como interpretar os resultados.

> **Nomenclatura usada neste documento (após a correção de nomes de 16/10/2026):**
> - **CUM Eaton** = acumulado **embarcado pela Eaton** (Oracle, CUM keys).
> - **CUM Cliente** = acumulado **recebido pelo cliente**, informado por ele no schedule EDI.

> **Estado documentado:** export do Power BI Service de **16/11/2026** (`powerbi/ATUAL`). Revisão da documentação: **03/12/2026**. Mudanças feitas no Service depois do export de 16/11 não estão refletidas aqui.

---

## 1. Objetivo do report

Comparar, por **cliente / Ship To / item / PO**, o acumulado que a **Eaton embarcou** com o acumulado que o **cliente diz ter recebido**.

As duas quantidades **não precisam ser iguais**. O report existe justamente para mostrar a diferença (discrepância de CUM), que precisa ser entendida e, se for o caso, tratada.

---

## 2. Conceitos de negócio

### 2.1 CUM (acumulado)
Quantidade **acumulada** de um item desde um ponto de início: uma data de corte, o início de um PO, o início do ano etc.
- **Lado Eaton:** soma de tudo o que foi **embarcado** (ship confirm) para aquele Ship To, item e PO.
- **Lado cliente:** soma de tudo o que o cliente **recebeu**, informada no schedule EDI.

### 2.2 Diferença entre CUM Eaton e CUM Cliente
| Situação | Causa mais comum |
|---|---|
| CUM Eaton **maior** que CUM Cliente | Material **em trânsito** (embarcado e ainda não recebido), recebimento ainda não lançado no cliente, schedule do cliente com data anterior ao último embarque |
| CUM Eaton **menor** que CUM Cliente | Embarque não registrado ou estornado na Eaton, ajuste manual de CUM, cliente contando recebimento de outro fornecedor, PO ou Ship To |
| Diferença grande e "antiga" | CUM reset de um dos lados (novo PO, virada de ano), CUM key antiga ou inativa, erro de cadastro |

### 2.3 CUM Key (Oracle)
Registro que guarda o acumulado da Eaton (`RLM_CUST_ITEM_CUM_KEYS_ALL`). Uma CUM key é identificada pela combinação definida nas **Processing Rules** do cliente:

| Configuração (CUM Workbench / Processing Rules) | O que define |
|---|---|
| **CUM Org Level** (ex.: *Ship To/Ship From*) | Qual nível de endereço separa os acumulados: Ship To, Bill To, Intermediate Ship To etc. |
| **CUM Type** (ex.: *CUM By Purchase Order*) | O que "zera" ou separa o acumulado: por PO, por data, por data e ano, até reset manual etc. |

Exemplo (John Deere): *CUM By Purchase Order* + *Ship To/Ship From*. Isso significa **uma CUM key por Ship From + Ship To + Item + PO**.

No Oracle: **CUM Workbench → Ship To → Item → CUM Key Details** (coluna *Active Qty* = `CUM_QTY`).

### 2.4 Schedule EDI (Release Management)
Arquivo que o cliente envia, por exemplo 830 (Planning) ou 862 (Shipping), com a demanda e as informações de recebimento. Nas **linhas** do schedule há:

| Detail Type | Sub Type | Qty Type | Significado |
|---|---|---|---|
| Firm Demand / Forecast | Day/Week… | Actual | Demanda (quanto e quando o cliente quer) |
| **Shipped/Received** | **Customer CUM** | **Cumulative** | **Acumulado recebido pelo cliente** → é o **CUM Cliente** |

No Oracle: **Release Management Workbench → Schedule → Lines → item → linha "Shipped/Received – Customer CUM"**.

### 2.5 Ship To × Account Number × TP Location
| Campo | O que é | Exemplo (John Deere Reman) |
|---|---|---|
| **ACCOUNT_NUMBER** | Número da **conta** do cliente | 010678766 |
| **Ship To** (Location) | **Local de entrega**, um site dentro da conta | `4444062` e `010678766` |
| **SHIP_TO_ADDRESS_ID** | ID interno do Ship To (`CUST_ACCT_SITE_ID`) | 1571961 (= 4444062) e 698838 (= 010678766) |
| **TP Location Code** | Código EDI do Ship To, cadastrado no site do cliente | 07076 (= 4444062) e 78766 (= 010678766) |

Uma conta pode ter **vários Ship Tos**, e cada um tem seu TP Location e suas CUM keys.

> **Atenção:** o header do schedule também tem um "TP Location" (`ECE_TP_LOCATION_CODE_EXT`), mas esse é o código do **envelope EDI**, não necessariamente o do Ship To de cada linha. A John Deere, por exemplo, manda schedules com header `07076` mesmo tendo dois Ship Tos. Por isso o report **não usa** o TP do header. No modelo, essa coluna se chama `RLM_SCHEDULE_HEADERS_ALL[TP LocationOLD]`.

---

## 3. Fontes de dados (tabelas do modelo)

Quase todas as tabelas vêm de **Dataflows** do Power BI, que são cópias de tabelas do Oracle EBS. As exceções são `DePara` e `Transito`, lidas de arquivos `.xlsx` no **SharePoint** (seção 3.2).

| Tabela | Uso no report | Colunas principais |
|---|---|---|
| `RLM_SCHEDULE_LINES_ALL` | Linhas dos schedules EDI → **CUM Cliente** e PN Cliente | `CUSTOMER_ITEM_ID`, `CUSTOMER_ITEM_EXT` (PN Cliente), `SHIP_TO_ADDRESS_ID`, `CUST_PO_NUMBER`, `QTY_TYPE_CODE`, `PRIMARY_QUANTITY`, `HEADER_ID`, `START_DATE_TIME`, `LINE_ID` |
| `RLM_SCHEDULE_HEADERS_ALL` | Cabeçalho do schedule (cliente do schedule) | `HEADER_ID`, `CUSTOMER_ID`, `TP Location` (do envelope, **não usado no visual**) |
| `RLM_CUST_ITEM_CUM_KEYS_ALL` | CUM keys → **CUM Eaton** | `CUSTOMER_ITEM_ID`, `SHIP_TO_ADDRESS_ID`, `PURCHASE_ORDER_NUMBER`, `CUM_QTY`, `LAST_UPDATE_DATE`, `INACTIVE_FLAG`, `SHIP_FROM_ORG_ID` |
| `HZ_CUST_ACCT_SITES_ALL` | Sites (endereços) do cliente → **TP Location** | `CUST_ACCT_SITE_ID`, `TP Location` (= `ECE_TP_LOCATION_CODE` do Oracle, renomeada) |
| `HZ_CUST_SITE_USES_ALL` | Uso SHIP_TO do site → **Ship To** (nome igual ao do Oracle) | `CUST_ACCT_SITE_ID`, `Ship To` (`LOCATION`) |
| `HZ_CUST_ACCOUNTS` | Conta do cliente | `CUST_ACCOUNT_ID`, `ACCOUNT_NUMBER` |
| `HZ_PARTIES` | Nome do cliente | `PARTY_ID`, `Cliente` |
| `MTL_CUSTOMER_ITEM_XREFS` / `MTL_SYSTEM_ITEMS_B` | Relação PN Cliente → PN Eaton | `CUSTOMER_ITEM_ID`, `INVENTORY_ITEM_ID`, `PN Eaton` |

### 3.1 Tratamento da `HZ_CUST_SITE_USES_ALL` (Power Query)
- Mantém só `SITE_USE_CODE = "SHIP_TO"`.
- Fica **uma linha por site** (`CUST_ACCT_SITE_ID`). Se houver mais de uma, prioriza a ativa (`STATUS = A`).
- `LOCATION` é renomeada para **Ship To**.

### 3.2 Tabelas do SharePoint (`DePara` e `Transito`)

| Tabela | Fonte | Colunas |
|---|---|---|
| `DePara` | `Campos/Acumulado/DePara.xlsx`, aba `Sheet1` (manual) | `oracle` (Cliente no Oracle), `site` (planta no arquivo de trânsito), `TP Location` |
| `Transito` | `.xlsx` **mais recente** de `Campos/Acumulado/Base site/` (data = `ddmmaa` no nome; hora = sufixo `_HHmm`) | `Cliente`, `PN Cliente (Trânsito)`, `PO`, `Qtd Transito`, `Data Export`, `Data Planilha`, `Data Arquivo` |

- `Transito` usa só linhas com `ASN Intransit Qty > 0`, converte `Unit Name` em Cliente pelo `DePara` e agrupa por Cliente + PN Cliente + PO.
- A coluna do PN se chama `PN Cliente (Trânsito)` para não ser confundida com `RLM_SCHEDULE_LINES_ALL[PN Cliente]`.
- Arquivos com nome fora do padrão `ddmmaa` (com sufixo opcional `_HHmm`) são ignorados. Entre arquivos do mesmo dia vence o maior nome (maior hora).
- Datas da tabela:
  - `Data Export`: data do nome do arquivo.
  - `Data Arquivo`: data + hora do nome (`ddMMyy_HHmm`, horário de Brasília do e-mail). Sem sufixo, a hora fica 00:00.
  - `Data Planilha`: maior `Record Timestamp` da planilha, **antes** de filtrar o trânsito, com ajuste de fuso de **+1h** (planilha em horário Central, Oracle em Eastern).
- **Como o arquivo chega:** um fluxo do Power Automate lê o e-mail de `noreply-jdsn@JohnDeere.com` (assunto `JDSN Fulfill Report Attached`), salva o anexo em `Base site` como `ddMMyy_HHmm.xlsx` e dispara a atualização do dataset. Arquivos dessa pasta não devem ser abertos e salvos manualmente, porque isso cria uma nova versão com outro conteúdo.
- Não há relacionamento entre `Transito`/`DePara` e o restante do modelo. As medidas **Trânsito** e **Delta** ligam as tabelas por `TREATAS` (seção 5.4).

### 3.3 Dataflows e frequência de atualização

| Dataflow | Atualização | Tabelas do modelo |
|---|---|---|
| **RLM_TXN** | 4h, 10h, 16h e 22h | `RLM_SCHEDULE_LINES_ALL`, `RLM_SCHEDULE_HEADERS_ALL` (**CUM Cliente**) |
| **RLM_MST** | 1x por dia, meia-noite | `RLM_CUST_ITEM_CUM_KEYS_ALL` (**CUM Eaton**), `RLM_CUST_SHIPTO_TERMS_ALL` |
| **AR_MST** | 1x por dia, meia-noite | `HZ_PARTIES`, `HZ_CUST_ACCOUNTS`, `HZ_CUST_ACCT_SITES_ALL`, `HZ_CUST_SITE_USES_ALL` |
| (dataflow de itens) | a confirmar | `MTL_SYSTEM_ITEMS_B`, `MTL_CUSTOMER_ITEM_XREFS` |

- O refresh do dataset **não** atualiza os dataflows: ele lê o que cada dataflow já tem. `Transito` e `DePara` são lidos direto do SharePoint a cada refresh do dataset.
- Consequência: **CUM Eaton** pode ter até 1 dia de atraso, e **CUM Cliente** até 6h.

---

## 4. Relacionamentos que importam

```
HZ_PARTIES ─< HZ_CUST_ACCOUNTS ─< RLM_SCHEDULE_HEADERS_ALL ─< RLM_SCHEDULE_LINES_ALL
                                                                   │  (CUSTOMER_ITEM_ID, muitos-para-muitos, filtro nos dois sentidos)
HZ_CUST_SITE_USES_ALL ─1:1─ HZ_CUST_ACCT_SITES_ALL ─< RLM_CUST_ITEM_CUM_KEYS_ALL ┘
                                                          │
                                       MTL_CUSTOMER_ITEM_XREFS ─> MTL_SYSTEM_ITEMS_B
```

O que isso significa na prática:
- **TP Location** e **Ship To** (vindos dos sites) filtram as **CUM keys** diretamente.
- As **linhas do schedule** e as **CUM keys** só se ligam pelo **item** (`CUSTOMER_ITEM_ID`). O relacionamento **não** liga Ship To nem PO. Por isso a medida **CUM Cliente** aplica esses filtros dentro do próprio DAX (seção 5.2).

---

## 5. Medidas

### 5.1 CUM Eaton (acumulado embarcado pela Eaton)

```DAX
CUM Eaton =
CALCULATE (
    MAX ( RLM_CUST_ITEM_CUM_KEYS_ALL[CUM_QTY] ),
    TREATAS ( VALUES ( RLM_SCHEDULE_LINES_ALL[CUSTOMER_ITEM_ID] ), RLM_CUST_ITEM_CUM_KEYS_ALL[CUSTOMER_ITEM_ID] )
)
```

**Como funciona**
1. Considera as CUM keys do **item** que está na linha do visual (`TREATAS` pelo `CUSTOMER_ITEM_ID`).
2. O **Ship To** é filtrado pelo TP Location / Ship To da linha do visual, através do relacionamento com os sites.
3. O **PO** é filtrado pela coluna `PURCHASE_ORDER_NUMBER` do visual.
4. Retorna o `CUM_QTY` da CUM key, que é o mesmo valor de *Active Qty* no CUM Key Details do Oracle.

**Regra de negócio:** é o acumulado **embarcado** pela Eaton, atualizado pelo Oracle a cada embarque ou ajuste de CUM.

**Por que não usa mais o TP do header:** a versão antiga filtrava os sites pelo TP do header do schedule. Ship Tos cujo TP nunca aparece no envelope EDI (ex.: 78766) ficavam **sempre em branco**.

---

### 5.2 CUM Cliente (acumulado recebido, informado pelo cliente)

```DAX
CUM Cliente =
VAR _ShipTos =
    FILTER ( VALUES ( RLM_CUST_ITEM_CUM_KEYS_ALL[SHIP_TO_ADDRESS_ID] ), RLM_CUST_ITEM_CUM_KEYS_ALL[SHIP_TO_ADDRESS_ID] <> "" )
VAR _POs =
    FILTER ( VALUES ( RLM_CUST_ITEM_CUM_KEYS_ALL[PURCHASE_ORDER_NUMBER] ), RLM_CUST_ITEM_CUM_KEYS_ALL[PURCHASE_ORDER_NUMBER] <> "" )
VAR _FiltraShipTo = NOT ISEMPTY ( _ShipTos )
VAR _FiltraPO     = NOT ISEMPTY ( _POs )
RETURN
    CALCULATE (
        MAX ( RLM_SCHEDULE_LINES_ALL[PRIMARY_QUANTITY] ),
        TOPN (
            1,
            FILTER (
                RLM_SCHEDULE_LINES_ALL,
                RLM_SCHEDULE_LINES_ALL[QTY_TYPE_CODE] = "CUMULATIVE"
                    && ( NOT _FiltraShipTo || RLM_SCHEDULE_LINES_ALL[SHIP_TO_ADDRESS_ID] IN _ShipTos )
                    && ( NOT _FiltraPO     || RLM_SCHEDULE_LINES_ALL[CUST_PO_NUMBER]     IN _POs )
            ),
            RLM_SCHEDULE_LINES_ALL[HEADER_ID], DESC,
            RLM_SCHEDULE_LINES_ALL[START_DATE_TIME], DESC,
            RLM_SCHEDULE_LINES_ALL[LINE_ID], DESC
        )
    )
```

**Como funciona, passo a passo**
1. **Descobre o Ship To e o PO da CUM key** que está na linha do visual (`_ShipTos` e `_POs`). Valores em branco são ignorados.
2. **Filtra as linhas de schedule** do item que:
   - são **cumulativas** (`QTY_TYPE_CODE = "CUMULATIVE"`), ou seja, a linha *Shipped/Received – Customer CUM*;
   - são do **mesmo Ship To** da CUM key, se a CUM key tiver Ship To;
   - são do **mesmo PO** da CUM key, se a CUM key tiver PO.
3. **Pega a linha mais recente**: maior `HEADER_ID` (schedule mais novo). Em caso de empate, a maior `START_DATE_TIME` e depois o maior `LINE_ID`.
4. Retorna a quantidade (`PRIMARY_QUANTITY`) dessa linha.

**Regras de negócio**

| Situação | Comportamento |
|---|---|
| CUM key com Ship To e PO (ex.: CUM By Purchase Order) | Usa o último schedule **daquele Ship To e daquele PO** |
| CUM key sem PO (ex.: CUM By Date) | Filtro de PO ignorado; usa o último schedule **daquele Ship To** |
| CUM key sem Ship To (ex.: CUM Org Level por Bill To) | Filtro de Ship To ignorado |
| **Não existe schedule** para aquele Ship To/PO | **Em branco** (de propósito; ver seção 7) |

**Por que filtra Ship To e PO:** a versão antiga pegava o schedule mais recente do item em **qualquer** Ship To ou PO da conta. Exemplo real: John Deere Engine Works, R518328, TP 03131, PO 5500123006. O report mostrava **394.752**, que é o CUM do PO 5500123005 do Ship To 88858. O correto é **47.136**.

---

### 5.3 Exibir Linha (medida auxiliar de filtro)

```DAX
Exibir Linha =
IF ( NOT ISBLANK ( [CUM Eaton] ) || NOT ISBLANK ( [CUM Cliente] ), 1 )
```

- É usada **só como filtro do visual** (`Exibir Linha = 1`). Não deve ser colocada como coluna.
- Mostra a linha se **pelo menos um** dos CUMs existir. Assim aparecem também os Ship Tos/POs que têm CUM key, mas não têm schedule (ex.: 78766).
- Não retorna 0 de propósito. Se retornasse 0, o Power BI tentaria montar todas as combinações possíveis de cliente × PN × TP × PO e o visual travaria.

---

### 5.4 Trânsito e Delta

```DAX
Trânsito =
VAR _NoDePara = NOT ISEMPTY ( CALCULATETABLE ( DePara,
    TREATAS ( VALUES ( HZ_PARTIES[Cliente] ), DePara[oracle] ),
    TREATAS ( VALUES ( HZ_CUST_ACCT_SITES_ALL[TP Location] ), DePara[TP Location] ) ) )
RETURN
    IF ( _NoDePara,
        CALCULATE ( SUM ( Transito[Qtd Transito] ),
            TREATAS ( VALUES ( HZ_PARTIES[Cliente] ), Transito[Cliente] ),
            TREATAS ( VALUES ( RLM_SCHEDULE_LINES_ALL[PN Cliente] ), Transito[PN Cliente (Trânsito)] ),
            TREATAS ( VALUES ( RLM_CUST_ITEM_CUM_KEYS_ALL[PURCHASE_ORDER_NUMBER] ), Transito[PO] ) ) )

Delta = CUM Cliente + Trânsito − CUM Eaton   -- código completo em dax/Delta.dax
```

- **Trânsito** é o material embarcado pela Eaton e ainda não recebido (ASN em trânsito), informado pelo arquivo do SharePoint.
- **Delta** compara o acumulado do cliente, somado ao que está em trânsito, com o CUM Eaton. Perto de zero indica que a diferença é só trânsito.
- As duas medidas ficam **em branco** se Cliente + TP Location da linha não estiverem no `DePara`. O Delta também fica em branco se `CUM Cliente` ou `CUM Eaton` estiver em branco.
- Se não houver trânsito para a linha, o Delta usa 0.
- **Atualização:** Trânsito e Delta só refletem o arquivo novo após a atualização do dataset (agendada às 8h ou disparada pelo fluxo do Power Automate quando o e-mail é salvo em `Base site`). Ver `docs/CONTEXTO.md`, seções 9 e 10.
- **Risco de Delta falso:** `CUM Eaton` vem do RLM_MST (meia-noite) e o Trânsito pode ser atualizado durante o dia. Um embarque do dia já aparece no Trânsito e ainda não no CUM Eaton, o que gera diferença. O **Status Delta** (5.5) sinaliza esses casos.

---

### 5.5 Controle do Delta (datas e Status Delta)

| Medida | O que mostra |
|---|---|
| `Data CUM Eaton` | `MAX` de `RLM_CUST_ITEM_CUM_KEYS_ALL[LAST_CUM_QTY_UPDATE_DATE]`: última alteração da quantidade acumulada da CUM key (substitui `LAST_UPDATE_DATE` na tabela) |
| `Data Planilha Card` | Maior `Transito[Data Planilha]`, ignorando filtros (`ALL ( Transito )`) |
| `Data Arquivo Card` | Maior `Transito[Data Arquivo]`, ignorando filtros. Usada no cartão da página, para mostrar qual arquivo está carregado |
| `Status Delta` | **Atenção** se `Data CUM Eaton` > `Data Planilha Card`; **OK** caso contrário. Só calcula se o Delta e as duas datas existirem |

- **Atenção:** o CUM Eaton mudou depois da planilha de trânsito, então o Delta pode estar errado.
- **OK:** o CUM Eaton não mudou depois da planilha. Só vale até a última atualização do RLM_MST (meia-noite).
- O ajuste de +1h no fuso (seção 3.2) foi definido pelo responsável **sem teste com embarque real**. Se o Status Delta parecer inconsistente no mesmo dia, revisar esse ajuste.

### 5.6 Schedule Ref e Reference

- **Schedule Ref:** `SCHEDULE_REFERENCE_NUM` do schedule usado pelo `CUM Cliente` na linha (mesma regra: Ship To e PO da CUM key, maior `HEADER_ID`). É medida, e não coluna, porque uma coluna no visual abriria uma linha por schedule.
- **Reference:** texto pedido pelo usuário no formato `CUM EDI x, CUM Oracle y, Transit z, Ajust w` (Ajust = Delta). Só retorna valor onde `Exibir Linha = 1`; um texto constante faria o visual montar todas as combinações e travar. Está no modelo, mas **não está em nenhum visual** do export de 16/11.

### 5.7 Página "Trânsito sem Acumulado"

Lista os pedidos em trânsito da planilha que **não têm CUM key no Oracle** para o mesmo PN e PO (o Delta dessas linhas não existe na página Acumulados). A ligação com o Oracle é feita nas medidas, por PN Cliente e PO, ignorando os filtros da página (`REMOVEFILTERS`). Só os segmentadores **Cliente**, **PN Cliente (Trânsito)** e **PO** são respeitados.

| Medida | Função |
|---|---|
| `Trânsito sem CUM Key` | Filtro do visual (= 1): trânsito existe e não há CUM key com o mesmo PN Cliente e PO |
| `PN Eaton (Trânsito)` | PN Eaton correspondente ao PN Cliente do trânsito |
| `CUM Cliente (Trânsito)` | Último schedule CUMULATIVE (maior `HEADER_ID`) do mesmo PN e PO |
| `Schedule Ref (Trânsito)` | `SCHEDULE_REFERENCE_NUM` desse schedule |
| `TP Location (Trânsito)` | TPs do `DePara` para o cliente; mais de um aparece como `88858 / 03131` |
| `Reference (Trânsito)` | Texto `CUM EDI x, CUM Oracle -, Transit z, Ajust -` |

---

## 6. O visual (página Acumulados)

| Elemento | Campo |
|---|---|
| Slicer Cliente | `HZ_PARTIES[Cliente]` |
| Slicer PN Cliente | `RLM_SCHEDULE_LINES_ALL[PN Cliente]` |
| Slicer TP Location | `HZ_CUST_ACCT_SITES_ALL[TP Location]` (TP do **Ship To**) |
| Slicer ACCOUNT_NUMBER | `HZ_CUST_ACCOUNTS[ACCOUNT_NUMBER]` |
| Cartão | `Data Arquivo Card` (data e hora do arquivo de trânsito carregado) |
| Tabela | Cliente, Ship To, PN Cliente, CUM Cliente, PN Eaton, CUM Eaton, TP Location, PO (`PURCHASE_ORDER_NUMBER`), Trânsito, Delta, Schedule Ref, Data CUM Eaton, Status Delta |
| Filtro do visual | **Exibir Linha = 1** |

- **Uma linha = um Ship To + item + PO** (uma CUM key).
- **PURCHASE_ORDER_NUMBER deve ficar no visual.** Sem ele, itens com mais de um PO no mesmo Ship To ficam misturados.
- **Data CUM Eaton** = última alteração da quantidade da CUM key no Oracle (`LAST_CUM_QTY_UPDATE_DATE`).
- O slicer de Ship To e a coluna `LAST_UPDATE_DATE` não estão mais na página (export de 16/11). O campo `Ship To` continua na tabela.
- **Linha de Total:** mostra o `MAX` geral e **não tem significado de negócio**. Pode ser desligada.
- **Segunda página:** *Trânsito sem Acumulado* (seção 5.7).

---

## 7. Como interpretar

| O que aparece | Significado |
|---|---|
| CUM Cliente ≈ CUM Eaton | Situação normal. Pequena diferença geralmente é trânsito |
| CUM Eaton > CUM Cliente | Provável material em trânsito ou recebimento não lançado no cliente |
| CUM Eaton < CUM Cliente | Verificar embarques, estornos ou ajustes de CUM na Eaton |
| **CUM Cliente em branco** | **Não há schedule** (linha Customer CUM) para aquele Ship To/PO nos dados do BI. Exemplos: Ship To desativado (78766), PO que o cliente não usa mais (84000), schedule sem linha cumulativa, schedule antigo fora do histórico do Dataflow |
| CUM Cliente = 0 | O cliente mandou o acumulado zerado no último schedule daquele Ship To/PO (reset, Ship To novo ou inativo) |
| Valores diferentes do Oracle | Verificar a hora do **último refresh do Dataflow** (seção 3.3). Se a CUM key ou o schedule mudou depois, a diferença é esperada |
| Delta ≠ 0 | Se o **Status Delta** for *Atenção*, o CUM Eaton mudou depois da planilha de trânsito (embarque do dia). Se for *OK*, investigar: recebimento não lançado, PO diferente ou trânsito de outro Ship To |
| Delta e Trânsito em branco | Cliente + TP Location não estão no `DePara`, ou falta CUM Cliente ou CUM Eaton |

---

## 8. Perguntas frequentes

**Por que o TP 78766 (John Deere Reman) aparece com CUM Cliente em branco?**
O Ship To 010678766 (TP 78766) tem CUM keys, mas não recebe schedules: a John Deere manda tudo para o Ship To 4444062 (TP 07076). A CUM key do 78766 está parada desde 11/06/2026, e o mesmo PO hoje está no 07076.

**Por que o ACCOUNT_NUMBER é igual para Ship Tos diferentes?**
ACCOUNT_NUMBER é a **conta**. Uma conta tem vários Ship Tos. Na John Deere Reman, um dos Ship Tos tem o **nome igual** ao número da conta (010678766), o que costuma confundir.

**Por que o mesmo PN aparece em mais de uma linha?**
Porque tem mais de uma CUM key: Ship Tos diferentes e/ou POs diferentes. Exemplo: R534237 no TP 07076 com os POs 5500133533 e 84000.

**O CUM Eaton tem que ser igual ao CUM Cliente?**
Não. São visões diferentes (embarcado × recebido). O report serve para mostrar e acompanhar a diferença.

**Por que no começo o 78766 não aparecia no filtro de TP Location?**
O slicer usava o TP do **header** do schedule (envelope EDI), que nunca vem com 78766. Hoje ele usa o TP do **Ship To** (cadastro do site).

**Por que antes havia linhas duplicadas com CUM vazio?**
As CUM keys de **todos** os Ship Tos da conta apareciam embaixo do TP do header, porque o vínculo com o schedule era só pelo item. Isso foi resolvido ao usar o TP do Ship To.

---

## 9. Histórico de correções (16/10/2026)

| # | Problema | Causa | Correção |
|---|---|---|---|
| 1 | TP 78766 não aparecia no slicer | Slicer usava o TP do header do schedule (envelope EDI) | TP Location passou a vir de `HZ_CUST_ACCT_SITES_ALL[TP Location]` (= `ECE_TP_LOCATION_CODE`) |
| 2 | PNs duplicados com CUM vazio | CUM keys de outros Ship Tos agrupadas no TP do header | Mesma correção do item 1 |
| 3 | CUM do schedule vinha de outro PO/Ship To (ex.: 394.752 em vez de 47.136) | Medida pegava o schedule mais recente do item, sem olhar Ship To/PO | Medida do schedule filtra pelo Ship To e PO da CUM key |
| 4 | CUM das CUM keys sempre vazio no 78766 | Medida exigia que o TP do Ship To aparecesse no header | Removido o filtro pelo TP do header |
| 5 | Linhas sem schedule sumiam ou mostravam valor de outro Ship To | Filtro "CUM … não está em branco" e fallback | Fallback removido; filtro trocado por **Exibir Linha = 1** |
| 6 | Nomes das medidas invertidos | A medida do schedule se chamava "CUM Eaton" | Renomeadas: schedule = **CUM Cliente**, CUM keys = **CUM Eaton** |
| 7 | Ship To não aparecia igual ao Oracle | Faltava a tabela de uso do site | Incluída `HZ_CUST_SITE_USES_ALL` (coluna Ship To) |

### Evolução posterior (22/10 a 16/11/2026)

| Data | Mudança |
|---|---|
| 22/10 | Tabelas `DePara` e `Transito` (SharePoint) e medidas `Trânsito` e `Delta` |
| 27/10 | Datas de controle (`Data CUM Eaton`, `Data Planilha`) e `Status Delta`; fuso +1h |
| 16/11 | Fluxo e-mail → SharePoint → atualização; `Data Arquivo` (hora no nome do arquivo); `PN Cliente` do trânsito renomeado; `Schedule Ref`, `Reference` e a página *Trânsito sem Acumulado*; export do Service como versão de trabalho |

### Ocorrências registradas

- **CUM Cliente 10× maior (22/10 a ~03/11):** a linha CUMULATIVE dos schedules da John Deere (TPs 07076, 03131 e 88858) chegou multiplicada por 10, por falha no MAP do EDI (`ETN_AUTO_BRA_SJC_JDA_BR_001_09_IB`) após a *Mobility migration*. Corrigido na origem; o report não foi alterado.
- **Engine Works ausente no Trânsito (16/11):** o arquivo `161126_0645.xlsx` ganhou uma nova versão com dados diferentes depois de ser salvo. O modelo ficou com a versão anterior até a atualização seguinte.
- **CUM Cliente vazio no TP 78766:** mantida a decisão de 16/10 (cada Ship To tem seu acumulado). Pendente confirmar com o usuário se ele quer o último schedule recebido pelo próprio Ship To, mesmo antigo.

---

## 10. Roteiro de validação com o Oracle

| Coluna do BI | Onde conferir no Oracle |
|---|---|
| CUM Eaton | **CUM Workbench** → Customer + Ship To → item → **CUM Key Details** → *Active Qty* do mesmo *Cust Purchase Order* |
| CUM Cliente | **Release Management Workbench** → schedule mais recente do Ship To → Lines → item → linha *Shipped/Received – Customer CUM* → *Qty* |
| TP Location / Ship To | CUM Workbench → *Ship To Locations* |
| PURCHASE_ORDER_NUMBER | CUM Key Details → *Cust Purchase Order* |

Antes de comparar, confira a hora do **último refresh do Dataflow**. Mudanças no Oracle depois desse horário ainda não estão no BI.

Sugestão de amostra: vários Ship Tos na mesma conta (John Deere), vários POs no mesmo item (R534237), um caso com CUM Cliente em branco, um cliente sem PO na CUM key (Cummins/GM) e 1 ou 2 PNs de outros clientes (CAT, Lear, Ford).

---

## 11. Limitações e pontos de atenção

1. **Linhas cumulativas que não são "Customer CUM":** a medida CUM Cliente filtra só `QTY_TYPE_CODE = "CUMULATIVE"`. Se algum cliente mandar outras linhas cumulativas (ex.: autorizações FAB/RAW), elas podem ser escolhidas. A melhoria pendente é filtrar também por `ITEM_DETAIL_TYPE` / `ITEM_DETAIL_SUBTYPE` (Shipped/Received – Customer CUM).
2. **Tipos de schedule:** se o cliente envia Planning (830) e Shipping (862) com Customer CUM, vale o **mais recente** (maior `HEADER_ID`).
3. **`HEADER_ID` é texto:** a ordenação "mais recente" funciona enquanto todos os IDs tiverem o mesmo número de dígitos. Recomendação: converter `HEADER_ID` para número inteiro nas tabelas de linhas e de headers.
4. **Histórico do Dataflow:** o BI pode não ter os schedules mais antigos. CUM Cliente em branco pode ser "sem schedule recente".
5. **Várias CUM keys para o mesmo Ship To/item/PO** (ex.: CUM By Date com várias datas de início, ou mais de uma Ship From Org): a CUM Eaton usa o `MAX`, ou seja, o **maior** valor, que pode não ser o da CUM key vigente. Nesses clientes, inclua `CUM_START_DATE` / `SHIP_FROM_ORG_ID` no visual ou ajuste a medida.
6. **CUM keys inativas:** a medida não filtra `INACTIVE_FLAG`. Hoje não foram encontradas inativas nos casos testados.
7. **Atualização:** o BI reflete o último refresh do Dataflow, não o Oracle em tempo real.
8. **CUM Eaton atrasado em relação ao Trânsito:** `RLM_CUST_ITEM_CUM_KEYS_ALL` está no RLM_MST (meia-noite). A correção proposta é mover a entidade para o RLM_TXN (ou outro dataflow de 6h), trocando `dataflowId` e `entity` na consulta. Pendente de decisão e teste. Enquanto isso, o Delta do dia é indicativo e o Status Delta aponta os casos de risco.
9. **Atualização do dataset inteiro:** o gatilho do Power Automate atualiza todo o dataset, não só `Transito`. Em Pro são 8 atualizações por dia (agendadas + API); em Premium/PPU/Fabric, 48.
10. **Arquivo do dia inexistente:** se o arquivo do dia não chegou, o modelo usa o mais recente disponível. Conferir o cartão `Data Arquivo Card`.
11. **Fuso:** o ajuste de +1h entre a planilha (Central) e o Oracle (Eastern) não foi validado com embarque real.
12. **Medidas de teste no modelo:** `CUM Eaton OLD`, `CUM Cliente OLD`, `CUM Cliente Teste` e `Dif CUM Eaton` ainda existem e não são usadas em visual.
