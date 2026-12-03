# Contexto do projeto: Report RLM Acumulados

Arquivo para retomar o trabalho, por uma pessoa ou por um assistente de IA, sem precisar reconstruir a investigação. Para a explicação de negócio e das medidas, veja [Documentacao_Report_RLM_Acumulados.md](./Documentacao_Report_RLM_Acumulados.md).

Última atualização: **03/12/2026** (revisão; o `.pbip` continua no export de 16/11/2026).

---

## 1. Resumo do projeto

- **O quê:** report Power BI **RLM**, página **Acumulados**. Compara o CUM embarcado pela Eaton (Oracle CUM keys) com o CUM recebido informado pelo cliente (schedule EDI).
- **Fonte:** Oracle EBS (módulo Release Management – RLM), via **Dataflows** do Power BI (workspace `5f0e4cee-9281-4b9e-88fb-7af2b207ce9f`). Trânsito e DePara vêm de arquivos `.xlsx` no **SharePoint** (seção 9).
- **Formato:** Power BI Project (`.pbip`), modelo em TMDL.
- **Responsável:** Eduardo Apolinário.

## 2. Restrições de trabalho

- **Não há acesso a consultas SQL no Oracle.** A validação é feita só pelas **telas do Oracle** (CUM Workbench, Release Management Workbench) e pelo próprio Power BI.
- **Não alterar os arquivos do `.pbip` diretamente.** O combinado é mandar as instruções (DAX, M, passos) para o responsável aplicar e testar no Power BI Desktop.
- Comunicação em **português**.

## 3. Estado do repositório

| Pasta | Conteúdo |
|---|---|
| `powerbi/ATUAL/` | Projeto PBIP em uso (`RLM.pbip`, `RLM.Report/`, `RLM.SemanticModel/`). As três partes precisam ficar na mesma pasta |
| `powerbi/ANTIGO/` | Versão anterior às correções de 16/10/2026 (`RLM_OLD.*`), somente consulta |
| `dax/` | Versão **oficial** de cada medida alterada |
| `power-query/` | Código M das consultas alteradas ou criadas |
| `docs/` | Este contexto e a documentação funcional |
| `exports/` | CSVs exportados do report. **Ignorado pelo git** (dados de cliente) |

O `.pbip` em `powerbi/ATUAL/` está **sincronizado com o Power BI Service (export de 16/11/2026, seção 10)**. O estado abaixo é o das correções de 16/10/2026; Delta, Trânsito e controles estão nas seções 9 e 10:
1. `RLM_SCHEDULE_LINES_ALL` (Power Query): colunas `CUST_PO_NUMBER` e `SHIP_TO_ADDRESS_ID` incluídas.
2. Medidas `CUM Eaton`, `CUM Cliente` e `Exibir Linha` conforme `dax/`, com os nomes já trocados (seção 6).
3. Tabela nova `HZ_CUST_SITE_USES_ALL` + relacionamento 1:1 (filtro nos dois sentidos) com `HZ_CUST_ACCT_SITES_ALL[CUST_ACCT_SITE_ID]`.
4. `HZ_CUST_ACCT_SITES_ALL[ECE_TP_LOCATION_CODE]` renomeada para **`TP Location`**, usada no slicer e na tabela. O TP do header (`RLM_SCHEDULE_HEADERS_ALL`) foi renomeado para **`TP LocationOLD`** e não é usado no visual.
5. Filtro do visual: `Exibir Linha = 1`.
6. Tabela (16/10): Cliente, Ship To, CUM Cliente, PN Cliente, CUM Eaton, TP Location, PN Eaton, PURCHASE_ORDER_NUMBER, LAST_UPDATE_DATE. Em 16/11 a tabela passou a ter também Trânsito, Delta, Schedule Ref, Data CUM Eaton e Status Delta (sem `LAST_UPDATE_DATE`). Slicers em 16/11: Cliente, PN Cliente, TP Location, ACCOUNT_NUMBER (o slicer de Ship To saiu).
7. A página de teste "Página 1" foi removida.

Ao alterar o report no Desktop, salve como `.pbip` e copie `RLM.pbip`, `RLM.Report/` e `RLM.SemanticModel/` por cima de `powerbi/ATUAL/`.

## 4. Linha do tempo da investigação

| # | Sintoma relatado | Evidência | Causa | Correção |
|---|---|---|---|---|
| 1 | TP Location **78766** (John Deere Reman) não aparece no slicer, mas existe no Oracle | Leitura do `cache.abf`: 78766 **não existe** em `RLM_SCHEDULE_HEADERS_ALL.ECE_TP_LOCATION_CODE_EXT`, mas existe em `HZ_CUST_ACCT_SITES_ALL.ECE_TP_LOCATION_CODE` | O slicer usava o TP do **header** (envelope EDI). A John Deere envia todos os schedules com header `07076` | Slicer e tabela passaram a usar o TP do **site** (`HZ_CUST_ACCT_SITES_ALL[TP Location]`, que é a `ECE_TP_LOCATION_CODE` renomeada) |
| 2 | Usuário reporta "duplicado": PNs repetidos com um dos CUMs vazio (TP 03131) | Linhas repetidas por PN com `LAST_UPDATE_DATE` diferentes | CUM keys de **todos** os Ship Tos da conta agrupadas sob o TP do header | Resolvido pela correção 1 |
| 3 | CUM do schedule errado (R518328, TP 03131: **394.752** em vez de **47.136**) | Tabela de linhas CUMULATIVE: HEADER 7871224 (PO 5500123005) = 394.752; HEADER 7871223 (PO 5500123006) = 47.136. SHIP_TO 690157 → PO …005; SHIP_TO 1633000 → PO …006 | A medida pegava o schedule mais recente do **item**, de qualquer Ship To/PO | Medida do schedule filtra pelo **Ship To e PO da CUM key** |
| 4 | CUM das CUM keys sempre vazio no 78766 | Medida tinha `TREATAS(VALUES(RLM_SCHEDULE_HEADERS_ALL[TP Location]), HZ_CUST_ACCT_SITES_ALL[ECE_TP_LOCATION_CODE])` | Exigia que o TP do site aparecesse no header do EDI | Filtro removido (`dax/CUM Eaton.dax`) |
| 5 | Medida nova com fallback mostrava, no 78766, o CUM do schedule do 07076 | Valores idênticos aos do 07076 | Fallback para a regra antiga quando não há schedule do Ship To/PO | **Decisão:** sem fallback (fica em branco) + filtro `Exibir Linha = 1` |
| 6 | Nomes das medidas invertidos | Oracle Schedule Details: linha *Shipped/Received – Customer CUM – Cumulative* = acumulado do **cliente** | A medida do schedule se chamava "CUM Eaton" | Schedule = **CUM Cliente**; CUM keys = **CUM Eaton** |
| 7 | Ship To no BI diferente do Oracle (4444062 × ACCOUNT_NUMBER 010678766) | ACCOUNT_NUMBER é a conta; Ship To é o `LOCATION` do site use | Faltava a tabela de site uses | Incluída `HZ_CUST_SITE_USES_ALL` (coluna `Ship To`) |

### Análise de impacto da medida do schedule (CSV de 201 linhas, filtro "valor mudou")
- Nenhuma linha ficou vazia com a versão com fallback. Muitas mudaram para o valor do Ship To/PO correto.
- Foi combinado que **CUM Cliente ≠ CUM Eaton não é erro**. O critério de validação é "o valor vem do schedule do mesmo Ship To/PO", e não "bater com o outro CUM".

## 5. Dados de referência (para testes)

**John Deere Reman – Springfield** (ACCOUNT_NUMBER 010678766, CUM By Purchase Order, CUM Org Level Ship To/Ship From, Ship From Org SJC = 3383)

| Ship To (Oracle) | SHIP_TO_ADDRESS_ID | TP Location | Observação |
|---|---|---|---|
| 4444062 | 1571961 | 07076 | Ship To ativo; recebe os schedules |
| 010678766 | 698838 | 78766 | Sem schedule; CUM key parada desde 11/06/2026 |

| Item | Ship To | PO | CUM_QTY (CUM Eaton) | CUM do schedule (CUM Cliente) |
|---|---|---|---|---|
| R534237 | 4444062 / 07076 | 5500133533 | 18.200 (atualizada 15/10/2026 12:09) | 9.800 |
| R534237 | 4444062 / 07076 | 84000 | 12.600 | em branco (sem schedule com esse PO) |
| R534237 | 010678766 / 78766 | 5500133533 | 72.800 | em branco (sem schedule) |

**John Deere Engine Works** (ACCOUNT_NUMBER 021688858)

| Item | TP | SHIP_TO_ADDRESS_ID | PO | CUM Cliente esperado | CUM Eaton |
|---|---|---|---|---|---|
| R518328 | 03131 | 1633000 | 5500123006 | 47.136 | 48.864 |
| R518328 | 88858 | 690157 | 5500123005 | 394.752 | 394.752 |
| R520224 | 03131 | — | 5500126188 | 65.664 | 65.664 |

## 6. Estado final das medidas (tabela `HZ_CUST_ACCOUNTS`)

| Medida | Fonte | Arquivo |
|---|---|---|
| **CUM Eaton** | `RLM_CUST_ITEM_CUM_KEYS_ALL[CUM_QTY]` | [`dax/CUM Eaton.dax`](../dax/CUM%20Eaton.dax) |
| **CUM Cliente** | `RLM_SCHEDULE_LINES_ALL` (CUMULATIVE, mesmo Ship To/PO da CUM key, último schedule) | [`dax/CUM Cliente.dax`](../dax/CUM%20Cliente.dax) |
| **Exibir Linha** | Filtro do visual (= 1) | [`dax/Exibir Linha.dax`](../dax/Exibir%20Linha.dax) |

Medidas posteriores (Trânsito, Delta, Status Delta, Schedule Ref, Reference etc.) estão nas seções 9 e 10.

Medidas de teste que **ainda estão no modelo** e podem ser apagadas: `CUM Eaton OLD`, `CUM Cliente OLD`, `CUM Cliente Teste` e `Dif CUM Eaton`. Nenhum visual usa essas medidas.

## 7. Pendências e próximos passos

1. **Limpar o modelo:** apagar as medidas de teste (seção 6). Opcional: simplificar o passo duplo de renomeação em `HZ_CUST_ACCT_SITES_ALL` (`ECE_TP_LOCATION_CODE` → `"TP "` → `"TP Location"`) para um passo só.
2. **Filtrar o tipo de linha do schedule:** incluir `ITEM_DETAIL_TYPE` e `ITEM_DETAIL_SUBTYPE` no Power Query de `RLM_SCHEDULE_LINES_ALL`, verificar as combinações com `QTY_TYPE_CODE = CUMULATIVE` e, se houver mais de uma, filtrar só *Shipped/Received – Customer CUM* na medida `CUM Cliente`.
3. **`HEADER_ID` como texto:** converter para número inteiro em `RLM_SCHEDULE_LINES_ALL` e `RLM_SCHEDULE_HEADERS_ALL`. A ordenação "mais recente" quebra quando os IDs mudarem de quantidade de dígitos.
4. **Validação com o Oracle** por amostra (roteiro na seção 10 da documentação).
5. Avaliar clientes **CUM By Date** com várias CUM keys por Ship To/item (o `MAX` pode pegar uma CUM key antiga).
6. Opcional: desligar a linha de **Total** do visual (`MAX` sem significado).

## 8. Técnicas úteis (ver também a seção 9 abaixo)

### Ler os dados do `cache.abf` sem abrir o Power BI
O `powerbi/ATUAL/RLM.SemanticModel/.pbi/cache.abf` (≈120 MB, ignorado pelo git) contém os dados importados. Para inspecionar valores distintos de uma coluna:

```bash
pip install pbixray
mkdir -p /tmp/pbx && cp powerbi/ATUAL/RLM.SemanticModel/.pbi/cache.abf /tmp/pbx/DataModel
cd /tmp/pbx && zip -q -0 m.pbix DataModel
```
```python
from pbixray import PBIXRay
from pbixray.utils import get_data_slice
m = PBIXRay('/tmp/pbx/m.pbix'); dm = m._data_model; dec = m._vertipaq_decoder
for x in dm.file_log:
    if x['FileName'].endswith('ECE TP LOCATION CODE EXT (23112).dictionary'):
        valores = dec._read_dictionary(get_data_slice(dm, x['FileName']), 0).values
```
`m.get_table(...)` falha neste arquivo (faltam os `.idfmeta`), mas os **dicionários** (valores distintos por coluna) podem ser lidos. Os nomes dos arquivos internos estão em `dm.file_log`.

### Testes no Power BI sem alterar a medida oficial
1. Criar a nova versão como medida separada (ex.: `X Teste`) e colocar ao lado da oficial.
2. Usar uma medida de diferença **só como filtro do visual**. Como coluna, um valor 0 trava o visual.
3. Não colocar colunas que "quebram" o contexto (`CUST_PO_NUMBER`, `SHIP_TO_ADDRESS_ID` das linhas), porque elas igualam o resultado das duas medidas.
4. Exportar o visual (⋯ → Exportar dados) para `exports/` e analisar o CSV.

## 9. Delta, Trânsito e DePara (SharePoint) — adicionado em 22/10/2026

O `.pbip` de `powerbi/ATUAL/` foi sincronizado com a versão de trabalho que inclui estas partes (sem `cache.abf` e sem `localSettings.json`).

| Item | O que é | Arquivo |
|---|---|---|
| Tabela `DePara` | `Campos/Acumulado/DePara.xlsx` (SharePoint): `oracle` (Cliente), `site` (planta no arquivo de trânsito), `TP Location`. Mantida manualmente | [`power-query/DePara.pq`](../power-query/DePara.pq) |
| Tabela `Transito` | `.xlsx` mais recente em `Campos/Acumulado/Base site/`. Data pelo nome do arquivo (ddmmaa). Mantém só `ASN Intransit Qty > 0`, converte `Unit Name` em Cliente pelo `DePara` e agrupa por Cliente + PN Cliente + PO | [`power-query/Transito.pq`](../power-query/Transito.pq) |
| Medida **Trânsito** | Soma `Transito[Qtd Transito]` para Cliente + PN Cliente + PO da linha. Só retorna valor se Cliente + TP Location existirem no `DePara` | [`dax/Trânsito.dax`](../dax/Tr%C3%A2nsito.dax) |
| Medida **Delta** | `CUM Cliente + Trânsito − CUM Eaton`. Em branco se algum dos dois CUMs estiver em branco ou se a linha não estiver no `DePara` | [`dax/Delta.dax`](../dax/Delta.dax) |

- `Delta` e `Trânsito` estão no visual da tabela (`9ec78ac454ff47bc234e`).
- `Transito[Data Export]` tem relacionamento com uma `LocalDateTable` (data automática).
- **Só Trânsito e DePara vêm do SharePoint.** `CUM Cliente` e `CUM Eaton` vêm do Oracle via Dataflows e só mudam quando o dataflow atualiza.

### Atualização do Trânsito durante o dia
- O dataset atualiza às 8h. Quando o arquivo é salvo depois disso, Trânsito e Delta só mudam no dia seguinte.
- **Solução (em uso desde 16/11, seção 10):** fluxo do Power Automate que salva o e-mail em `Campos/Acumulado/Base site/` e dispara *Atualizar um conjunto de dados* (Power BI). Alternativa avaliada: botão (visual Power Automate) chamando o mesmo fluxo.
- **Limites:** a ação atualiza o dataset inteiro (não só `Transito`). Em Pro são 8 atualizações por dia, somando agendadas e por API (Premium/PPU/Fabric: 48). Atualizar só uma tabela exige a Enhanced Refresh API (Premium/PPU/Fabric).
- Se o dataflow do Oracle não tiver atualizado, a atualização do dataset não traz CUMs novos.
- Se o arquivo do dia ainda não existe, o modelo usa o mais recente disponível. Considerar um cartão com `Transito[Data Export]` para mostrar a data carregada.
- `SharePoint.Files(Site)` lista o site inteiro a cada atualização. Se ficar lento, apontar direto para a pasta.

### Dataflows e frequência de atualização
| Dataflow | ID | Atualização | Tabelas do modelo |
|---|---|---|---|
| **RLM_TXN** | `2b1ed9ee-fcdf-4bc5-aac7-e931b35b994b` | 4h, 10h, 16h e 22h | `RLM_SCHEDULE_LINES_ALL`, `RLM_SCHEDULE_HEADERS_ALL` (**CUM Cliente**) |
| **RLM_MST** | `e07c3370-2419-4234-9c49-6a74e3d1e850` | 1x por dia, meia-noite | `RLM_CUST_ITEM_CUM_KEYS_ALL` (**CUM Eaton**), `RLM_CUST_SHIPTO_TERMS_ALL` |
| **AR_MST** | `8592e41f-8d88-4721-8374-660ec5f9776f` (a confirmar) | 1x por dia, meia-noite | `HZ_PARTIES`, `HZ_CUST_ACCOUNTS`, `HZ_CUST_ACCT_SITES_ALL`, `HZ_CUST_SITE_USES_ALL` |
| (a confirmar) | `265ceb0f-23c3-4cda-8e48-3c9aafd1e04c` | — | `MTL_SYSTEM_ITEMS_B`, `MTL_CUSTOMER_ITEM_XREFS` |

- O refresh do dataset **não** atualiza os dataflows. Ele só lê o que cada dataflow já tem.
- **Risco de Delta falso:** `CUM_QTY` (CUM Eaton) muda a cada embarque, mas está no **RLM_MST** (meia-noite). Com o Trânsito atualizado durante o dia, o `Delta = CUM Cliente + Trânsito − CUM Eaton` mistura um Trânsito novo com um CUM Eaton de até 1 dia atrás. Um embarque do dia já aparece no Trânsito e ainda não no CUM Eaton, o que gera diferença falsa.
- **Correção proposta:** mover a entidade `RLM_CUST_ITEM_CUM_KEYS_ALL` para o **RLM_TXN** (ou outro dataflow atualizado a cada 6h) e trocar o `dataflowId` e a `entity` na consulta no Power Query. Pendente de decisão e de teste.
- Enquanto isso não for feito, o Delta do dia é indicativo.

### Datas de controle do Delta (27/10/2026)
- **Data CUM Eaton** (`LAST_CUM_QTY_UPDATE_DATE`, Oracle) × **Data Planilha** (maior `Record Timestamp` da planilha de trânsito). Medidas `Data CUM Eaton`, `Data Planilha Card` e `Status Delta` aplicadas no `.pbip` (export de 16/11/2026).
- Regra: CUM Eaton mais recente que a planilha = **Atenção** (Delta pode estar errado). Mais antigo = **OK**, válido só até a última atualização do RLM_MST (meia-noite).
- **Fuso:** o Oracle grava em Eastern e a planilha vem em horário Central (rótulo "CST"). `AjusteFuso` em `Transito.pq` fixado em **+1h** por decisão do responsável, sem teste com embarque real. Se o `Status Delta` parecer inconsistente no mesmo dia, revisar esse ajuste.

## 10. Estado em 16/11/2026 (export do Service)

O `.pbip` de `powerbi/ATUAL/` foi exportado do **Power BI Service** em 16/11/2026, e o Service passou a ser a versão de trabalho. Antes de editar o `.pbip` local, exportar de novo do Service para não sobrescrever mudanças feitas lá.

**Fluxo do Power Automate (e-mail → SharePoint → atualização)**
- Gatilho: e-mail de `noreply-jdsn@JohnDeere.com` com assunto `JDSN Fulfill Report Attached` na caixa do Emerson (conexão dele).
- Salva o anexo `.xlsx` em `Base site` como `ddMMyy_HHmm.xlsx` (hora do e-mail, horário de Brasília) e dispara a atualização do modelo.
- A consulta `Transito` lê a data dos 6 primeiros caracteres do nome e a hora do sufixo `_HHmm` (coluna `Data Arquivo`). Entre arquivos do mesmo dia, vence o maior nome.

**Medidas e colunas novas**
| Item | O que faz | Arquivo |
|---|---|---|
| `Transito[Data Arquivo]` | Data e hora do arquivo em uso (nome `ddMMyy_HHmm`) | [`power-query/Transito.pq`](../power-query/Transito.pq) |
| `Transito[PN Cliente (Trânsito)]` | Renomeada de `PN Cliente` para não confundir com a coluna das linhas de schedule | idem |
| `Data Arquivo Card`, `Data Planilha Card` | Datas para cartões; ignoram o filtro de cliente | `dax/Data Arquivo Card.dax`, `dax/Data Planilha Card.dax` |
| `Schedule Ref` | `SCHEDULE_REFERENCE_NUM` do schedule usado pelo `CUM Cliente` (medida, não coluna, para não abrir uma linha por schedule) | `dax/Schedule Ref.dax` |
| `Reference` | Texto pedido pelo usuário: `CUM EDI x, CUM Oracle y, Transit z, Ajust w` (Ajust = Delta) | `dax/Reference.dax` |
| Página **Trânsito sem Acumulado** | Pedidos em trânsito da planilha sem CUM key no Oracle para o mesmo PN e PO (ex.: PO 5501719652, R520223) | `dax/Transito sem CUM Key.dax` |

As medidas `Data Planilha` e `Data Arquivo Trânsito` saíram do modelo; os arquivos em `dax/` ficaram só como histórico.

**Ocorrências registradas**
- **CUM Cliente 10× maior (22/10 a ~03/11):** linha `CUMULATIVE` dos schedules dos TPs 07076, 03131 e 88858 da John Deere chegou multiplicada por 10. Causa: MAP do EDI (`ETN_AUTO_BRA_SJC_JDA_BR_001_09_IB`, IBM Sterling) não migrado corretamente na *Mobility migration*. Corrigido na origem; o report não foi alterado.
- **Engine Works ausente no Trânsito (16/11):** o arquivo `161126_0645.xlsx` recebeu nova versão às 08:34 (versão 3.0, conta do responsável) com dados diferentes. O modelo estava com a versão anterior até a atualização seguinte. Arquivos de `Base site` não devem ser abertos/salvos diretamente.
- **CUM Cliente vazio no Ship To 010678766 (TP 78766):** CUM keys antigas desse Ship To; a John Deere envia os schedules da REMAN só para o 4444062 (TP 07076). Cada Ship To tem seu próprio acumulado, então não se usa o schedule de outro Ship To (decisão de 16/10 mantida).
  - Em 16/11 o usuário pediu para preencher com "o último schedule dele". Pendente: confirmar se ele quer o último schedule recebido **pelo próprio Ship To** (mesmo antigo) e se esse schedule existe nos dados do dataflow.

**Pendências**
- Confirmar com o usuário a troca de PO 5500126181 → 5501719652 (R520223, Engine Works) e a necessidade de CUM key no Oracle.
- Avaliar a inativação das CUM keys do Ship To 010678766 (TP 78766).
