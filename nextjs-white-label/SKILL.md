---
name: nextjs-white-label
description: Guia para integrar o SDK @lina-openx/web-lina-pay-sdk em páginas web de e-commerce com Next.js (última versão) e ShadCN-UI. Inclui getAutomaticPaymentRequest, TokenCredentials, getBankIdentifiers/getBankIdentifier e demais fluxos alinhados a web-lina-pay-sdk.
language: pt-BR
tags:
- lina-pay
- sdk
- nextjs
- shadcn-ui
- ecommerce
- pagamentos
---

## Objetivo

Esta Skill orienta a criação de páginas de e-commerce web com integração do SDK `@lina-openx/web-lina-pay-sdk`, seguindo boas práticas de arquitetura no Next.js e padrões de UI com ShadCN-UI.

## Stack Obrigatória

- Framework principal: **Next.js (última versão estável)** com App Router.
- UI: **ShadCN-UI** com Tailwind CSS.
- SDK de pagamento: **@lina-openx/web-lina-pay-sdk**.
- Linguagem recomendada: **TypeScript**.

## Quando Aplicar

Use esta Skill quando o usuário pedir:

- integração de checkout/pagamento no front-end com Lina Pay;
- **pagamento automático / recorrente** (namespace `automaticPayments.createAutomaticPaymentRequest`, consulta com **`automaticPayments.getAutomaticPaymentRequest`**, credenciais **`TokenCredentials`** quando o Bearer já existir);
- **contas de recebimento** do subtenant (`createReceivingAccount`, `listReceivingAccounts`, `getReceivingAccount`, `updateReceivingAccount`, `deleteReceivingAccount`);
- **identificadores bancários (ISPB)** para formulários (`getBankIdentifiers`, `getBankIdentifier`);
- criação de páginas de produto, carrinho e checkout em Next.js;
- padronização de componentes visuais com ShadCN-UI;
- arquitetura escalável para e-commerce web.

## Diretrizes Arquiteturais (Next.js)

1. Usar App Router (`app/`) com separação clara entre:
   - Server Components para dados e composição de página;
   - Client Components apenas para interações necessárias (SDK, estado de UI, formulários).
2. Criar uma camada de domínio para pagamento:
   - `src/features/checkout/` para casos de uso, tipos e integrações;
   - `src/lib/lina-pay/` para wrapper do SDK e helpers.
3. Evitar acoplamento direto do SDK em múltiplos componentes:
   - encapsular o SDK em serviço/facade;
   - expor API interna estável para o restante da aplicação.
4. Manter segredos no servidor:
   - nunca expor chaves sensíveis no client;
   - usar `process.env` e validação de variáveis.
5. Tratar estados de pagamento explicitamente:
   - `idle`, `loading`, `success`, `error`, `retry`.

## Estrutura Recomendada de Pastas

```txt
src/
  app/
    (store)/
      products/
      cart/
      checkout/
  components/
    ui/                  # shadcn-ui
    checkout/
  features/
    checkout/
      application/
      domain/
      infrastructure/
  lib/
    lina-pay/
      client.ts
      mapper.ts
      types.ts
      receiving-accounts.ts   # CRUD contas de recebimento (opcional)
      bank-identifiers.ts     # lista / detalhe ISPB (opcional)
```

## Boas Práticas de Integração do SDK

1. Instalar dependências:
   - `npm i @lina-openx/web-lina-pay-sdk`
2. Criar um adapter do SDK em `src/lib/lina-pay/client.ts`.
3. Inicializar o SDK apenas em ambiente client quando necessário.
4. Centralizar tratamento de erros do SDK e mapear para mensagens de UI.
5. Criar testes para fluxos críticos:
   - criação da intenção de pagamento;
   - `createAutomaticPaymentRequest` (payload válido `automatic` ou `sweeping`) e retorno `redirectUrl` / `paymentRequestId`;
   - callback com `getPaymentRequest` (SUCESSO quando `PAGO`, FALHA caso contrário);
   - CRUD de contas de recebimento (`list` / `create` / `get` / `update` / `delete`) com payloads válidos e `Invalid payload`;
   - **`getAutomaticPaymentRequest`** com `paymentRequestId` válido e retorno `AutomaticPaymentRequest`;
   - **`getBankIdentifiers`** / **`getBankIdentifier`** (query `search`/`limit` e rota por ISPB);
   - confirmação e retorno de erro;
   - retry e feedback visual.

### Configuração Inicial do SDK

Antes de usar o SDK, você pode configurar as URLs base para diferentes ambientes (homologação ou produção):

```typescript
import { configure } from "@lina-openx/web-lina-pay-sdk";

// Configurar para produção
configure({
  iamBaseUrl: "https://iam.linaob.com.br",
  apiBaseUrl: "https://embedded-payment-manager.linaob.com.br",
});

// Configurar para homologação (padrão)
configure({
  iamBaseUrl: "https://iam.linaob.com.br",
  apiBaseUrl: "https://embedded-payment-manager.linaob.com.br",
});
```

## Métodos do SDK para integração no momento do redirecionamento após selecionar o meio de pagamento e o produto

### 1. `configure(config: Partial<LinaPayConfig>)`

Configura as URLs base do SDK para diferentes ambientes.

**Parâmetros:**

- `config`: Objeto parcial com as configurações:
  - `iamBaseUrl` (string, opcional): URL base do serviço de IAM
  - `apiBaseUrl` (string, opcional): URL base da API de pagamentos

**Exemplo:**

```typescript
configure({
  iamBaseUrl: "https://iam.prod.linaob.com.br",
  apiBaseUrl: "https://embedded-payment-manager.prod.linaob.com.br",
});
```

---

### 2. `createPaymentRequest(credentials, payload)`

Cria uma solicitação de pagamento e redireciona para o portal de inicialização do pagamento.

**Parâmetros:**

- `credentials`: Objeto com credenciais do subtenant:
  - `subtenantId` (string): ID do subtenant
  - `subtenantSecret` (string): Secret do subtenant
- `payload`: Objeto `CreatePaymentRequest` com:
  - `details` (string): Detalhes do pagamento
  - `txId` (string): ID da transação (opcional)
  - `redirectUri` (string): URI de redirecionamento
  - `cpfCnpj` (string): CPF ou CNPJ do cliente
  - `value` (number): Valor do pagamento
  - `creditor` (objeto): Detalhes do crédito
    - `personType` (string): Tipo de pessoa ('PESSOA_JURIDICA' | 'PESSOA_NATURAL')
    - `cpfCnpj` (string): CPF ou CNPJ do cliente
    - `name` (string): Nome do cliente
    - `accountNumber` (string): Número da conta
    - `accountIssuer` (string): Emissor da conta
    - `accountIspb` (string): ISPB da conta
    - `accountType` (string): Tipo de conta ('CACC' | 'SVGS')

**Retorna:** `Promise<PaymentRequestCreated>` com `id` e `redirectUri` (usar `id` em `getPaymentRequest`; redirecionar o browser para `redirectUri`)

**Exemplo:**

```typescript
const consent = await createPaymentRequest(
  {
    subtenantId: 'seu-subtenant-id',
    subtenantSecret: 'seu-subtenant-secret'
  },
  {
    "details": "Detalhes do pagamento",
    "redirectUri": "https://redirect-demo-opal.vercel.app",
    "cpfCnpj": "08116143018",
    "value": 0.01,
    "creditor": {
      "personType": "PESSOA_JURIDICA",
      "cpfCnpj": "50685362006773",
      "name": "Ralph Bragg",
      "accountNumber": "11188222",
      "accountIssuer": "0001",
      "accountIspb": "99999004",
      "accountType": "SVGS",
    }
  }
)
```
- Usar o retorno `redirectUri` (campo retornado pelo SDK em `PaymentRequestCreated`) para redirecionar o usuário para o portal de inicialização do pagamento.

**Validação Zod no SDK:** o payload de **`createPaymentRequest`** exige a chave **`schedule`** presente no objeto enviado; quando não houver agendamento explícito, envie **`schedule: {}`** (objeto vazio), conforme `web-lina-pay-sdk` / `reference.md` (§ *CreatePaymentRequestDTO*).

---

### 3. Fluxo de callback — `getPaymentRequest(credentials, id)`

Após o usuário concluir (ou sair) do fluxo no portal Lina, a aplicação white-label recebe o retorno na URL configurada em `redirectUri` do `createPaymentRequest`. Nessa rota, use **`getPaymentRequest`** do `@lina-openx/web-lina-pay-sdk` para obter o estado atual da solicitação e montar a tela de resultado.

**Função (conforme skill `web-lina-pay-sdk`):**

- Assinatura: `(credentials: LinaPayCredentials, id: string) => Promise<PaymentRequestData>`
- `id`: o mesmo identificador retornado por `createPaymentRequest` (persistir na sessão ou receber por query string no retorno, conforme contrato do redirect do produto).
- O SDK chama `GET …/requests/:id`, obtém o token internamente e devolve `PaymentRequestData`. Na consulta, a API costuma preencher mais campos do que na criação (`status`, `value`, `creditor`, `debitor`, `payments`, datas, etc.) — ver distinção **`createPaymentRequest` vs `getPaymentRequest`** em `web-lina-pay-sdk/SKILL.md` e tipos em `web-lina-pay-sdk/reference.md`.

**Regra de interface (obrigatória nesta skill):**

- Exibir **SUCESSO** quando o status do pagamento for **`PAGO`** (tipo `PaymentItemStatus` nos itens de `payments`).
- Exibir **FALHA** quando o status for **qualquer valor diferente de `PAGO`** (incluindo pendências, erros, expirado, ou ausência de itens/`payments` vazio até haver conclusão com `PAGO`).

**Onde checar `PAGO`:** nos itens retornados em `payments` (cada item tem `status`). Exemplo de critério para uma solicitação com um ou mais itens:

```typescript
import { getPaymentRequest } from "@lina-openx/web-lina-pay-sdk";

/** Resposta do GET costuma incluir `payments` com `status` por item — ver `reference.md` do skill web-lina-pay-sdk */
type EnrichedPaymentRequest = {
  payments?: Array<{ status: string }>;
};

function isPaidSuccess(data: EnrichedPaymentRequest): boolean {
  const items = data.payments ?? [];
  return items.some((p) => p.status === "PAGO");
}
```

**Arquitetura no Next.js:**

- Chamar `getPaymentRequest` **no servidor** (Server Component, Route Handler ou Server Action) com `subtenantId` / `subtenantSecret` vindos de `process.env`, para não expor credenciais no client.
- A página de callback pode ser Client Component que consome `GET /api/payment-requests/[id]` (handler interno que chama o SDK), ou um Server Component assíncrono que chama o SDK diretamente e repassa apenas dados necessários para componentes de UI (ShadCN: `Alert`, `Card`, tipografia de sucesso/erro).
- Tratar `LinaPayError` (`try/catch`, `instanceof LinaPayError`, `statusCode`) e mapear para mensagem amigável na variante **FALHA**.
- Apresentar em tela os dados úteis do retorno (valor, identificadores, status exibido para suporte), sem vazar segredos.

**Exemplo mínimo (Route Handler + decisão SUCESSO/FALHA):**

```typescript
// app/api/payment-requests/[id]/route.ts
import { getPaymentRequest, LinaPayError } from "@lina-openx/web-lina-pay-sdk";
import { NextResponse } from "next/server";

export async function GET(
  _request: Request,
  context: { params: Promise<{ id: string }> }
) {
  const { id } = await context.params;
  if (!id) {
    return NextResponse.json({ error: "missing id" }, { status: 400 });
  }
  try {
    const data = await getPaymentRequest(
      {
        subtenantId: process.env.LINA_SUBTENANT_ID!,
        subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
      },
      id
    );
    const items = "payments" in data && Array.isArray((data as { payments?: unknown }).payments)
      ? (data as { payments: Array<{ status: string }> }).payments
      : [];
    const outcome = items.some((p) => p.status === "PAGO") ? "SUCESSO" : "FALHA";
    return NextResponse.json({ outcome, data });
  } catch (e) {
    if (e instanceof LinaPayError) {
      return NextResponse.json(
        { outcome: "FALHA", statusCode: e.statusCode, message: e.message },
        { status: e.statusCode ?? 500 }
      );
    }
    throw e;
  }
}
```

A página de retorno consome esse JSON (ou equivalente via Server Component) e renderiza UI distinta para `outcome === "SUCESSO"` vs `outcome === "FALHA"`, exibindo os campos de `data` relevantes para o usuário.

---

### 4. Pagamento automático / recorrente — `automaticPayments.createAutomaticPaymentRequest(credentials, payload)`

Funcionalidade do módulo **`automatic-payments`** do SDK (`automatic-payments.controller.ts`, `automatic-payments.service.ts`, tipos e Zod em `automatic-payment.types` / `automatic-payment.utils`). Alinhamento detalhado: **`web-lina-pay-sdk/SKILL.md`** (método #12) e **`web-lina-pay-sdk/reference.md`** (§ *Pagamento automático / recorrente*).

**⚠️ Import obrigatório via namespace:** `createAutomaticPaymentRequest` e `getAutomaticPaymentRequest` **não têm export individual** no pacote publicado — só existem como `automaticPayments.createAutomaticPaymentRequest(...)` e `automaticPayments.getAutomaticPaymentRequest(...)` (`import { automaticPayments } from "@lina-openx/web-lina-pay-sdk"`). Importar essas duas funções diretamente **não compila** (`TS2724`), mesmo que o README do SDK sugira o contrário — ver `web-lina-pay-sdk/SKILL.md` § *Distinções importantes*.

**O que faz**

- Cria solicitação de **consentimento recorrente** (configuração **`automatic`** ou **`sweeping`** / varredura).
- `POST` no mesmo path base que `createPaymentRequest` (`ENDPOINTS.PAYMENTS_REQUEST`); o **corpo** é o DTO de pagamento automático, não o de pagamento avulso.
- Retorno público: **`AutomaticPaymentRequestCreated`** — `paymentRequestId`, `redirectUrl` (redirecionar o usuário para autorização no portal).
- Validação Zod no SDK: payload inválido → `LinaPayError` com mensagem **`Invalid payload`**.

**Regras de payload (resumo)**

- `recurringConfiguration`: **exatamente um** ramo — `{ automatic: … }` **ou** `{ sweeping: … }`, nunca os dois.
- Em **`sweeping`**, `periodicLimits`: **exatamente um** entre `day`, `week`, `month` ou `year` (cada um com `quantityLimit` e `transactionLimit` em **string** onde aplicável).
- Vários valores monetários e limites vêm como **`string`** (ex.: `amount`, `totalAllowedAmount`, `transactionLimit`) — não misturar com `number` sem checar o schema exportado `createAutomaticPaymentRequestSchema` no pacote.

**Após o redirect**

- Guardar `paymentRequestId` (sessão ou estado) e, na rota de callback white-label, reutilizar **`getPaymentRequest(credentials, paymentRequestId)`** e a mesma regra de UI **SUCESSO** / **FALHA** com base em `payments[].status === "PAGO"` (como no passo 3).

**Exemplo — ramo `automatic` (PIX recorrente simplificado)**

Chamada no **servidor** (Server Action ou Route Handler), com credenciais em `process.env`:

```typescript
import { automaticPayments } from "@lina-openx/web-lina-pay-sdk";

const credentials = {
  subtenantId: process.env.LINA_SUBTENANT_ID!,
  subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
};

const created = await automaticPayments.createAutomaticPaymentRequest(credentials, {
  redirectUrl: "https://sua-loja.example/checkout/automatic/retorno",
  details: "Assinatura mensal — plano básico",
  canBeAutomaticallyRevoked: true,
  recurringConsent: {
    loggedUser: {
      document: { rel: "CPF", identification: "12345678909" },
    },
    creditors: [
      {
        name: "Comércio Exemplo LTDA",
        personType: "PESSOA_JURIDICA",
        cpfCnpj: "50685362000159",
      },
    ],
    debtorAccount: {
      ispb: "99999004",
      issuer: "0001",
      number: "12345678",
      accountType: "CACC",
    },
    recurringConfiguration: {
      automatic: {
        contractId: "CTR-ASSIN-2026-001",
        interval: "MENSAL",
        referenceStartDate: "2026-05-01",
        contractDebtor: {
          name: "Maria Souza",
          document: { identification: "12345678909", rel: "CPF" },
        },
        firstPayment: {
          type: "PIX",
          date: "2026-05-01",
          currency: "BRL",
          amount: "49.90",
          remittanceInformation: "Primeira mensalidade",
          creditorAccount: {
            ispb: "99999004",
            issuer: "0001",
            number: "11188222",
            accountType: "SVGS",
          },
        },
        paymentConfig: {
          amount: "49.90",
          remittanceInformation: "Mensalidade recorrente",
          creditorAccount: {
            ispb: "99999004",
            issuer: "0001",
            number: "11188222",
            accountType: "SVGS",
          },
        },
      },
    },
  },
});

// Redirecionar o browser para created.redirectUrl
// Persistir created.paymentRequestId para o callback + getPaymentRequest
```

**Exemplo — ramo `sweeping` (limites periódicos mensais)**

```typescript
import { automaticPayments } from "@lina-openx/web-lina-pay-sdk";

const created = await automaticPayments.createAutomaticPaymentRequest(
  {
    subtenantId: process.env.LINA_SUBTENANT_ID!,
    subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
  },
  {
    redirectUrl: "https://sua-loja.example/checkout/sweeping/retorno",
    details: "Varredura de saldo com teto mensal",
    recurringConsent: {
      loggedUser: {
        document: { rel: "CPF", identification: "12345678909" },
      },
      creditors: [
        {
          name: "Recebedor SA",
          personType: "PESSOA_JURIDICA",
          cpfCnpj: "50685362000159",
        },
      ],
      recurringConfiguration: {
        sweeping: {
          totalAllowedAmount: "5000.00",
          transactionLimit: "500.00",
          periodicLimits: {
            month: {
              quantityLimit: 12,
              transactionLimit: "500.00",
            },
          },
          startDateTime: "2026-05-01T08:00:00.000Z",
        },
      },
    },
  }
);
```

**Organização no Next.js (white-label)**

- Rotas dedicadas, por exemplo `app/(store)/checkout/automatic/page.tsx` (formulário + disparo via Server Action) e `app/(store)/checkout/automatic/retorno/page.tsx` (callback + `getPaymentRequest`).
- Feature slice `src/features/checkout/automatic/` ou `src/lib/lina-pay/automatic-payment.mapper.ts` para montar o `CreateAutomaticPaymentRequest` a partir do domínio da loja, mantendo o componente de UI só com dados já validados.
- UI ShadCN: explicar ao usuário recorrência vs pagamento único (`Alert`, `Checkbox` para aceite, resumo do contrato e limites em `Card`).

---

### 5. Contas de recebimento (`receiving-accounts`)

API do SDK para **CRUD de contas bancárias de recebimento** do subtenant, documentada em **`web-lina-pay-sdk/SKILL.md`** (métodos §13.1–§13.5) e **`web-lina-pay-sdk/reference.md`** (§ *Contas de recebimento*).

**Implementação no pacote:** `receiving-accounts.controller.ts`, `receiving-accounts.service.ts`, tipos `receiving-accounts.types.ts`, Zod em `receiving-accounts.utils.ts`.

**HTTP**

- Base: `configure({ apiBaseUrl })` + **`ENDPOINTS.RECEIVING_ACCOUNTS`** → path `/api/v1/sub-tenants-accounts`.
- O SDK desempacota o campo **`data`** da resposta (`ReceivingAccount` ou `ReceivingAccount[]`).
- Validação Zod falhou → `LinaPayError` com **`Invalid payload`**.

**Credenciais vs `subTenantId` no payload**

- Todas as chamadas usam **`LinaPayCredentials`** (`subtenantId`, `subtenantSecret`) como **primeiro argumento** — o SDK obtém o Bearer no IAM.
- O **`subTenantId` dentro do payload** é o segmento de URL `:subTenantId` da API de contas; pode coincidir com `credentials.subtenantId` ou não, conforme o modelo da integração (ver distinção no skill `web-lina-pay-sdk`).

| Função | Resumo |
|--------|--------|
| `createReceivingAccount(credentials, payload)` | `POST …/:subTenantId/receiving-accounts` — corpo HTTP só **`account`**. `CreateReceivingAccountRequest` → `ReceivingAccount`. |
| `listReceivingAccounts(credentials, payload)` | `GET …/:subTenantId/receiving-accounts`. Payload `{ subTenantId }` → `ReceivingAccount[]`. |
| `getReceivingAccount(credentials, payload)` | `GET …/:subTenantId/:accountId`. Obrigatório **`accountId`**. → `ReceivingAccount`. |
| `updateReceivingAccount(credentials, payload)` | `PATCH …/:subTenantId/:accountId` — corpo = **payload completo** `UpdateReceivingAccountRequest` (`subTenantId`, `accountId`, `account` parcial). → `ReceivingAccount`. |
| `deleteReceivingAccount(credentials, payload)` | `DELETE …/:subTenantId/:accountId`. Obrigatório **`accountId`**. → `ReceivingAccount`. |

**Campos de `account` (`BaseReceivingAccountDTO`)**

- `bankIspb`, `agency`, `accountNumber`, `accountType` (`CACC` \| `SLRY` \| `SVGS` \| `TRAN`), `holderName`, `holderDocument`.

**White-label / Next.js**

- Expor apenas via **Route Handlers** ou **Server Actions** (credenciais e operações sensíveis no servidor).
- Área administrativa: `app/(admin)/settings/receiving-accounts/` com tabela ShadCN (`DataTable`), formulário `Form` + `Dialog` para criar/editar, `AlertDialog` para excluir.
- Revalidar cache (`revalidatePath` / `revalidateTag`) após mutações.

**Exemplo — listar e criar**

```typescript
import {
  configure,
  listReceivingAccounts,
  createReceivingAccount,
} from "@lina-openx/web-lina-pay-sdk";

configure({
  apiBaseUrl: process.env.LINA_API_BASE_URL!,
  iamBaseUrl: process.env.LINA_IAM_BASE_URL!,
});

const credentials = {
  subtenantId: process.env.LINA_SUBTENANT_ID!,
  subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
};

/** `:subTenantId` na URL da API; em muitos projetos coincide com `credentials.subtenantId` */
const subTenantId = process.env.LINA_SUBTENANT_ID!;

const accounts = await listReceivingAccounts(credentials, { subTenantId });

const created = await createReceivingAccount(credentials, {
  subTenantId,
  account: {
    bankIspb: "99999004",
    agency: "0001",
    accountNumber: "12345678",
    accountType: "CACC",
    holderName: "Loja White Label LTDA",
    holderDocument: "50685362000159",
  },
});
// created.id — usar em get/update/delete
```

**Exemplo — obter, atualizar e remover**

```typescript
import {
  getReceivingAccount,
  updateReceivingAccount,
  deleteReceivingAccount,
} from "@lina-openx/web-lina-pay-sdk";

const accountId = "uuid-da-conta";

const one = await getReceivingAccount(credentials, {
  subTenantId,
  accountId,
});

const updated = await updateReceivingAccount(credentials, {
  subTenantId,
  accountId,
  account: { holderName: "Loja White Label LTDA — Filial SP" },
});

const removed = await deleteReceivingAccount(credentials, {
  subTenantId,
  accountId,
});
```

---

### 6. Consulta de pagamento automático — `automaticPayments.getAutomaticPaymentRequest(credentials, payload)`

Funcionalidade **§12.2** do skill **`web-lina-pay-sdk`**: consulta o estado detalhado de uma solicitação de consentimento recorrente já criada com `createAutomaticPaymentRequest`, sem substituir o fluxo de callback com **`getPaymentRequest`** quando a UI white-label continuar usando a regra **SUCESSO** / **FALHA** por `payments[].status === "PAGO"`.

**O que faz**

- `GET` em `{apiBaseUrl}{ENDPOINTS.PAYMENTS_REQUEST}/request/:paymentRequestId` com Bearer (IAM ou token direto — ver secção 7).
- Payload validado: **`GetAutomaticPaymentRequest`** — `{ paymentRequestId: string }` (não vazio).
- Retorno público: **`AutomaticPaymentRequest`** (objeto extenso: status, consentimento, `recurringConfigurationAutomatic` / varredura, `automaticPayments[]`, etc.) — tipagem completa em **`web-lina-pay-sdk/reference.md`** (§ *Pagamento automático*) e `automatic-payment.types.ts` no pacote.
- Validação falhou → `LinaPayError` com **`Invalid payload`**.

**Quando usar no Next.js**

- Painel admin ou área logada que precise exibir **detalhe técnico** do consentimento recorrente (não só “pago ou não”).
- Jobs ou Server Actions que sincronizam estado após o redirect, complementando `getPaymentRequest` se o produto expuser ambos os contratos.

**Exemplo — Route Handler**

```typescript
// app/api/automatic-payment-requests/[paymentRequestId]/route.ts
import {
  automaticPayments,
  LinaPayError,
} from "@lina-openx/web-lina-pay-sdk";
import { NextResponse } from "next/server";

export async function GET(
  _request: Request,
  context: { params: Promise<{ paymentRequestId: string }> }
) {
  const { paymentRequestId } = await context.params;
  if (!paymentRequestId) {
    return NextResponse.json({ error: "missing paymentRequestId" }, { status: 400 });
  }
  try {
    const data = await automaticPayments.getAutomaticPaymentRequest(
      {
        subtenantId: process.env.LINA_SUBTENANT_ID!,
        subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
      },
      { paymentRequestId }
    );
    return NextResponse.json({ data });
  } catch (e) {
    if (e instanceof LinaPayError) {
      return NextResponse.json(
        { message: e.message, statusCode: e.statusCode },
        { status: e.statusCode ?? 500 }
      );
    }
    throw e;
  }
}
```

---

### 7. `TokenCredentials` — Bearer já obtido (sem IAM neste passo)

O SDK exporta **`TokenCredentials`**: `{ access_token: string }`. Nos métodos que aceitam **`LinaPayCredentials | TokenCredentials`** como primeiro argumento, o integrador pode passar um **access token** já válido; o SDK **não** chama o IAM nesse passo (`resolveAutomaticPaymentsAccessToken` / padrão equivalente em contas).

**Escopo no pacote (conforme `web-lina-pay-sdk`)**

- **`automaticPayments.createAutomaticPaymentRequest`** e **`automaticPayments.getAutomaticPaymentRequest`** (sem export individual — só via namespace)
- **`createReceivingAccount`**, **`listReceivingAccounts`**, **`getReceivingAccount`**, **`updateReceivingAccount`**, **`deleteReceivingAccount`**
- **`getBankIdentifiers`** e **`getBankIdentifier`**

**Exemplo — Server Action com token da sessão BFF**

```typescript
"use server";

import {
  automaticPayments,
  type TokenCredentials,
} from "@lina-openx/web-lina-pay-sdk";

export async function fetchAutomaticConsentDetail(
  accessToken: string,
  paymentRequestId: string
) {
  const credentials: TokenCredentials = { access_token: accessToken };
  return automaticPayments.getAutomaticPaymentRequest(credentials, { paymentRequestId });
}
```

**White-label:** obter o Bearer apenas no **servidor** (troca `client_credentials` no seu backend, cookie httpOnly, ou vault); **nunca** enviar `access_token` de terceiros para o browser em texto claro sem modelo de segurança aprovado.

---

### 8. Identificadores bancários (ISPB) — `getBankIdentifiers` / `getBankIdentifier`

Documentado em **`web-lina-pay-sdk/SKILL.md`** (métodos §13.6–§13.7) e **`reference.md`** (§ *Contas de recebimento* — identificadores). Endpoints **globais** sob a base `RECEIVING_ACCOUNTS` (`/api/v1/sub-tenants-accounts/.../bank-identifiers`), **sem** `:subTenantId` no path.

| Função | Resumo |
|--------|--------|
| `getBankIdentifiers(credentials, payload?)` | `GET …/bank-identifiers` com query opcional **`search`**, **`limit`** (strings; só entram na query se não vazias). → `BankIdentifier[]` (`{ name, ispb }`). |
| `getBankIdentifier(credentials, payload)` | `GET …/bank-identifiers/:bankIspb` (ISPB na rota, URL-encoded no serviço). → `BankIdentifier`. |

**Credenciais:** **`LinaPayCredentials | TokenCredentials`** (igual às contas de recebimento).

**Exemplo — API interna para combobox “Banco” (ShadCN `Command` + busca)**

```typescript
// app/api/bank-identifiers/route.ts
import { getBankIdentifiers, LinaPayError } from "@lina-openx/web-lina-pay-sdk";
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const search = searchParams.get("search") ?? undefined;
  const limit = searchParams.get("limit") ?? undefined;

  try {
    const list = await getBankIdentifiers(
      {
        subtenantId: process.env.LINA_SUBTENANT_ID!,
        subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
      },
      { ...(search ? { search } : {}), ...(limit ? { limit } : {}) }
    );
    return NextResponse.json({ banks: list });
  } catch (e) {
    if (e instanceof LinaPayError) {
      return NextResponse.json(
        { message: e.message },
        { status: e.statusCode ?? 500 }
      );
    }
    throw e;
  }
}
```

**Exemplo — validar ISPB ao blur do campo “Banco”**

```typescript
import { getBankIdentifier } from "@lina-openx/web-lina-pay-sdk";

const credentials = {
  subtenantId: process.env.LINA_SUBTENANT_ID!,
  subtenantSecret: process.env.LINA_SUBTENANT_SECRET!,
};

const bank = await getBankIdentifier(credentials, { bankIspb: "99999004" });
// bank.name, bank.ispb — exibir nome amigável ao lado do campo agency/account
```

**UI:** usar os resultados em `Popover` + `Command` (ShadCN) ou `Combobox` para preencher `bankIspb` em `createReceivingAccount` / `updateReceivingAccount` sem hardcode de lista de bancos no front.

## Boas Práticas de UI/UX (ShadCN-UI)

- Usar componentes acessíveis (`Button`, `Input`, `Form`, `Dialog`, `Alert`).
- Garantir feedback visual de carregamento no checkout (skeleton/spinner).
- Exibir erros de pagamento de forma clara e acionável.
- Preservar consistência visual com tokens e tema centralizado.
- Evitar bloqueio da jornada: sempre oferecer opção de tentar novamente.

## Segurança e Confiabilidade

- Validar payloads com schema (ex.: Zod) antes de enviar ao SDK.
- Sanitizar e validar entradas de usuário.
- Implementar logs de erro sem expor dados sensíveis.
- Preferir idempotência em chamadas de backend relacionadas ao pagamento.

## Performance

- Minimizar bundle de checkout com importação sob demanda.
- Evitar renderização desnecessária de componentes client.
- Usar cache e revalidação no lado servidor para dados de catálogo.

## Prompt Base para Uso da Skill

Quando esta Skill for acionada, seguir este fluxo:

1. Confirmar requisitos do checkout (campos, meios de pagamento, regras).
2. Propor arquitetura em Next.js App Router com separação server/client.
3. Implementar integração via adapter do `@lina-openx/web-lina-pay-sdk`.
4. Construir interface com ShadCN-UI.
5. Garantir tratamento de estado, erro, loading e sucesso.
6. Implementar rota de callback com `getPaymentRequest`, regra SUCESSO/`PAGO` vs FALHA e UI ShadCN-UI.
7. Quando houver recorrência: `automaticPayments.createAutomaticPaymentRequest` (ramo `automatic` ou `sweeping`; import via namespace `automaticPayments`, sem export individual), callback com `paymentRequestId` + `getPaymentRequest`, textos legais e limites claros na UI; painéis que precisem do objeto completo: `automaticPayments.getAutomaticPaymentRequest` (servidor) e, se aplicável, `TokenCredentials`.
8. Quando houver cadastro de recebimento: CRUD com `createReceivingAccount` / `listReceivingAccounts` / `getReceivingAccount` / `updateReceivingAccount` / `deleteReceivingAccount` no servidor, UI admin com ShadCN e distinção `subTenantId` (URL) vs credenciais IAM; autocomplete de banco com `getBankIdentifiers` / `getBankIdentifier`.
9. Garantir `createPaymentRequest` com `schedule` presente (`{}` se não houver agendamento), alinhado ao Zod do SDK.
10. Sugerir testes e checklist de validação final.

## Referência

- Documentação do pacote:
  [https://www.npmjs.com/package/@lina-openx/web-lina-pay-sdk](https://www.npmjs.com/package/@lina-openx/web-lina-pay-sdk)
- Recomendação de skill:
  [https://github.com/Lina-Infratech/lina-pay-skills/blob/main/web-lina-pay-sdk/SKILL.md](https://github.com/Lina-Infratech/lina-pay-skills/blob/main/web-lina-pay-sdk/SKILL.md)
- Tipagem e unions completas de pagamento automático: `web-lina-pay-sdk/reference.md` (§ *Pagamento automático / recorrente*), incluindo **`automaticPayments.getAutomaticPaymentRequest`** e **`TokenCredentials`**. Ver também `web-lina-pay-sdk/SKILL.md` § *Distinções importantes* sobre o import obrigatório via namespace `automaticPayments`.
- Contas de recebimento e identificadores bancários (DTOs, `BankIdentifier`, schemas): `web-lina-pay-sdk/reference.md` (§ *Contas de recebimento*).
