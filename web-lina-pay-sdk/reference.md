# Referência de tipagens — @lina-openx/web-lina-pay-sdk

Documento de apoio ao **README.md** e ao skill `web-lina-pay-sdk`. Consolida tipos citados na documentação do SDK e os **exportados publicamente** via `src/types/index.ts` e `src/index.ts`. Fluxos **§4 `createPaymentRequest` / §5 `getPaymentRequest` / §12 `createAutomaticPaymentRequest` / §13 contas de recebimento** e a seção **Tipos principais** do README devem bater com este arquivo; ajustes finos podem existir no código-fonte (`src/types/*.ts`).

## Índice

1. [Configuração](#configuração)
2. [Autenticação e credenciais](#autenticação-e-credenciais)
3. [Erros](#erros)
4. [Consentimento (`consent.types`)](#consentimento-consenttypes)
5. [Pagamento — OAuth e resposta (`payment.types`)](#pagamento--oauth-e-resposta-paymenttypes)
6. [Consulta de solicitação (`getPaymentRequest`)](#consulta-de-solicitação-getpaymentrequest)
7. [Solicitação de pagamento — DTO (`CreatePaymentRequestDTO`)](#solicitação-de-pagamento--dto-createpaymentrequestdto)
8. [Participantes (`participants.types`)](#participantes-participantstypes)
9. [Enrollment (`enrollment.types`)](#enrollment-enrollmenttypes)
10. [Pagamento automático / recorrente (`automatic-payment`)](#pagamento-automático--recorrente-automatic-payment)
11. [Contas de recebimento (`receiving-accounts`)](#contas-de-recebimento-receiving-accounts)
12. [Aliases de export do pacote](#aliases-de-export-do-pacote)

---

## Configuração

### `LinaPayConfig`

```typescript
interface LinaPayConfig {
  iamBaseUrl: string
  apiBaseUrl: string
}
```

Usado por `configure(config: Partial<LinaPayConfig>)`.

---

## Autenticação e credenciais

### `LinaPayCredentials`

```typescript
interface LinaPayCredentials {
  subtenantId: string
  subtenantSecret: string
}
```

Parâmetro `credentials` da maioria dos métodos do SDK.

### Tipos internos (não exportados pelo `index` do pacote, úteis em diagnóstico)

```typescript
interface TokenResponse {
  access_token: string
  token_type: string
  expires_in: number
}

interface CachedToken {
  accessToken: string
  expiresAt: number
}
```

---

## Erros

### `LinaPayError` (exportado em `src/index.ts`)

```typescript
class LinaPayError extends Error {
  constructor(
    message: string,
    public statusCode?: number,
    public originalError?: unknown,
  )
  name: 'LinaPayError'
}
```

---

## Consentimento (`consent.types`)

### Tipos literais

```typescript
type PersonType = 'PESSOA_NATURAL' | 'PESSOA_JURIDICA'
type AccountType = 'CACC' | 'SLRY' | 'SVGS' | 'TRAN'
type DayOfWeek =
  | 'SEGUNDA_FEIRA'
  | 'TERCA_FEIRA'
  | 'QUARTA_FEIRA'
  | 'QUINTA_FEIRA'
  | 'SEXTA_FEIRA'
  | 'SABADO'
  | 'DOMINGO'
type Platform = 'APP' | 'WEB'
```

### `Creditor`

```typescript
interface Creditor {
  name: string
  personType: PersonType
  cpfCnpj: string
  accountNumber: string
  accountIssuer: string
  accountPixKey: string
  accountIspb: string
  accountType: AccountType
}
```

### `Debitor`

```typescript
interface Debitor {
  accountNumber?: string
  accountIssuer?: string
  accountIspb?: string
  accountType?: AccountType
}
```

### Agendas

```typescript
interface SingleSchedule {
  date: string // YYYY-MM-DD
}

interface DailySchedule {
  startDate: string
  quantity: number
}

interface WeeklySchedule {
  dayOfWeek: DayOfWeek
  startDate: string
  quantity: number
}

interface MonthlySchedule {
  dayOfMonth: number // 1–31
  startDate: string
  quantity: number
}

interface CustomSchedule {
  dates: string[]
  additionalInformation?: string
}

interface Schedule {
  single?: SingleSchedule
  daily?: DailySchedule
  weekly?: WeeklySchedule
  monthly?: MonthlySchedule
  custom?: CustomSchedule
}
```

### `Payment` (dentro do consentimento)

```typescript
interface Payment {
  details?: string
  externalId?: string
  redirectUri: string
  cpfCnpj?: string
  value: number
  creditor: Creditor
  debitor?: Debitor
  originalRecurringPaymentId?: string
  schedule?: Schedule
  txId?: string | string[]
}
```

### `CreateConsentRequest` / `CreateConsentResponse`

```typescript
interface CreateConsentRequest {
  organisationId: string
  authorisationServerId: string
  payment: Payment
  redirectUri?: string
  platform?: Platform
}

interface CreateConsentResponse {
  consentId: string
  redirectUrl: string
  id: string
}
```

---

## Pagamento — OAuth e resposta (`payment.types`)

### `CreatePayment` / `CreatePaymentRequest`

No código, a interface OAuth chama-se `CreatePayment`. O pacote exporta o alias:

```typescript
type CreatePaymentRequest = CreatePayment

interface CreatePayment {
  state: string
  code: string
  idToken: string
  tenantId: string
}
```

Payload do método **`createPayment`**.

### Tipos de domínio de pagamento

```typescript
type PaymentType = 'NOW' | 'SINGLE' | 'DAILY' | 'WEEKLY' | 'MONTHLY' | 'CUSTOM'

type PaymentStatus =
  | 'PENDENTE'
  | 'EM_PROCESSAMENTO'
  | 'CONSUMIDO'
  | 'EXPIRADO'
  | 'CANCELADO'
  | 'ERRO_NA_DETENTORA'
  | 'ERRO'

type PaymentItemStatus =
  | 'PENDENTE'
  | 'REJEITADO'
  | 'EM_PROCESSAMENTO'
  | 'PAGO'
  | 'EXPIRADO'
  | 'CANCELADO'
  | 'ERRO_NA_DETENTORA'
  | 'ERRO'
  | 'PROGRAMADO'
  | 'AGUARDANDO_VALOR'
  | 'PRONTO_PARA_ENVIO'
```

### `PaymentItem`, `PaymentCreditor`, `PaymentDebitor`

```typescript
interface PaymentItem {
  endToEndId: string
  id: string
  dueDate: string
  externalComment?: string
  txId: string | null
  status: PaymentItemStatus
  externalPaymentId: string
}

interface PaymentCreditor {
  name: string
  personType: 'PESSOA_NATURAL' | 'PESSOA_JURIDICA'
  cpfCnpj: string
  accountIspb: string
  accountIssuer: string
  accountNumber: string
  accountPixKey: string | null
  accountType: 'CACC' | 'SLRY' | 'SVGS' | 'TRAN'
}

interface PaymentDebitor {
  accountIspb: string
  accountIssuer: string
  accountNumber: string
  accountType: 'CACC' | 'SLRY' | 'SVGS' | 'TRAN'
}
```

### `CreatePaymentResponse`

Retorno de **`createPayment`** (dados após unwrap da API):

```typescript
interface CreatePaymentResponse {
  id: string
  type: PaymentType
  createDateTime: string
  externalId?: string
  externalComment?: string
  lastChangedDateTime: string
  status: PaymentStatus
  tenantId: string
  cpfCnpj: string
  redirectUri: string
  value: string
  consentId: string
  creditor: PaymentCreditor
  debitor?: PaymentDebitor
  payments: PaymentItem[]
}
```

### `PaymentRequestCreated`

Retorno de **`createPaymentRequest`** (resposta mínima do `POST` de solicitação). Exportado pelo pacote. Documentado no README §4 como `Promise<PaymentRequestCreated>` com `id` (usar em **`getPaymentRequest`**) e `redirectUri`.

```typescript
interface PaymentRequestCreated {
  id: string
  redirectUri: string
}
```

Assinatura de **`createPaymentRequest`**:

```typescript
function createPaymentRequest(
  credentials: LinaPayCredentials,
  payload: CreatePaymentRequestDTO,
): Promise<PaymentRequestCreated>
```

---

## Consulta de solicitação (`getPaymentRequest`)

Método público exportado em `src/index.ts`, implementado em `src/controllers/payment.controller.ts`. O serviço `getPaymentRequestService` em `src/services/payment.service.ts` executa `GET` em `{apiBaseUrl}{ENDPOINTS.PAYMENTS_REQUEST}/requests/{id}` com `Authorization: Bearer`.

### Assinatura

```typescript
function getPaymentRequest(
  credentials: LinaPayCredentials,
  id: string,
): Promise<PaymentRequestData>
```

- **`credentials`**: `LinaPayCredentials` (mesmo padrão dos demais métodos).
- **`id`**: identificador da solicitação — em geral o `id` retornado por **`createPaymentRequest`** (`PaymentRequestCreated.id`).

### Retorno — tabela de campos (espelha README §5)

O SDK devolve apenas o objeto `data` da API (sem envelope `message` / `type`):

| Campo | Tipo | Descrição |
|--------|------|-----------|
| `id` | `string` | Identificador da solicitação |
| `createDateTime` | `string` | ISO 8601 |
| `lastChangedDateTime` | `string` | ISO 8601 |
| `externalComment` | `string \| null` | |
| `externalId` | `string \| null` | |
| `cpfCnpj` | `string \| null` | |
| `redirectUri` | `string` | |
| `tenantId` | `string` | |
| `consentId` | `string \| null` | |
| `value` | `number` | |
| `status` | `string` | |
| `creditor` | objeto | `name`, `personType`, `cpfCnpj`, contas, `accountPixKey`, etc. |
| `debitor` | objeto | `accountNumber`, `accountIssuer`, `accountIspb`, `accountType` |
| `type` | `string \| null` | |
| `payments` | `PaymentRequestPaymentItem[]` | Itens/parcelas (`id`, `dueDate`, `status`, `txId`, etc.) |
| `requestExpiresAt` | `string \| null` | Opcional |
| `businessCnpj` | `string \| null` | Opcional |

**Nota (README §5):** em runtime as datas vêm como **string** (JSON da API), não como `Date`.

### Exemplo encadeado (README §5)

```typescript
import {
  createPaymentRequest,
  getPaymentRequest,
  type PaymentRequestData,
} from '@lina-openx/web-lina-pay-sdk'

const created = await createPaymentRequest(credentials, payload)
const details: PaymentRequestData = await getPaymentRequest(credentials, created.id)
```

### `PaymentRequestPaymentItem`

Elementos do array `payments` em **`PaymentRequestData`**. Exportado pelo pacote.

```typescript
interface PaymentRequestPaymentItem {
  id: string
  endToEndId?: string | null
  dueDate: string
  externalComment: string | null
  txId: string | null
  externalPaymentId: string | null
  status: string
  rejectionReason: string | null
  rejectionReasonDetail: string | null
}
```

### `PaymentRequestData`

Retorno de **`getPaymentRequest`** (corpo `data` após unwrap do envelope da API). Datas em **string ISO 8601**, como no JSON. Exportado pelo pacote.

```typescript
interface PaymentRequestData {
  id: string
  createDateTime: string
  lastChangedDateTime: string
  externalComment: string | null
  externalId: string | null
  cpfCnpj: string | null
  redirectUri: string
  tenantId: string
  consentId: string | null
  value: number
  status: string
  creditor: {
    name: string
    personType: string
    cpfCnpj: string
    accountNumber: string
    accountIssuer: string
    accountPixKey: string | null
    accountIspb: string
    accountType: string
  }
  debitor: {
    accountNumber: string
    accountIssuer: string
    accountIspb: string
    accountType: string
  }
  type: string | null
  payments: PaymentRequestPaymentItem[]
  requestExpiresAt?: string | null
  businessCnpj?: string | null
}
```

### Tipos internos (não reexportados em `src/types/index.ts`)

Envelope bruto da API para o `GET` (o SDK devolve apenas `data`):

```typescript
interface GetPaymentRequestResponse {
  data: PaymentRequestData
  message: string
  type: 'success' | 'error'
}
```

---

## Solicitação de pagamento — DTO (`CreatePaymentRequestDTO`)

Payload do método **`createPaymentRequest`** (README §4: parâmetros `credentials` + `CreatePaymentRequestDTO`). O README descreve validação Zod em `src/utils/payment.utils.ts` (incluindo necessidade de chave `schedule`, podendo ser `{}`).

```typescript
interface CreatePaymentRequestDTO {
  details: string
  txId?: string | string[]
  externalId?: string
  redirectUri: string
  cpfCnpj: string
  value: number
  creditor: Creditor
  schedule?: {
    daily?: { startDate: string; quantity: string }
    monthly?: { startDate: string; quantity: string; dayOfMonth: string }
    weekly?: { startDate: string; quantity: string; dayOfWeek: string }
    single?: { date: string }
    custom?: { dates: string[]; additionalInformation: string }
  }
}
```

**Nota:** na validação Zod, `quantity` / `dayOfMonth` em schedules são tratados como **número**; a interface TypeScript acima pode divergir — em caso de dúvida, seguir o schema em `payment.utils.ts`.

---

## Participantes (`participants.types`)

### `Participant` (formato retornado pelo SDK)

```typescript
interface Participant {
  organisationId: string
  organisationName: string
  legalEntityName: string
  registrationNumber: string
  authorisationServerId: string
  customerFriendlyName: string
  customerFriendlyLogoUri: string
}
```

Tipos brutos da API (`ParticipantFull`, `AuthorisationServer`, etc.) existem no mesmo arquivo e **não** são reexportados pelo `src/types/index.ts`.

---

## Enrollment (`enrollment.types`)

### `PlatformEnrollment`

```typescript
type PlatformEnrollment =
  | 'ANDROID'
  | 'IOS'
  | 'WEB'
  | 'BROWSER'
  | 'CROSS_PLATFORM'
```

### `PaymentDebitorDto`

```typescript
interface PaymentDebitorDto {
  accountNumber: string
  accountIssuer: string
  accountIspb: string
  accountType: AccountType // de consent.types
}
```

### `EnrollmentDto`

```typescript
interface EnrollmentDto {
  externalId?: string
  document?: string
  deviceName?: string
  debtor?: PaymentDebitorDto
}
```

### `RiskSignalsDto` e `ScreenDimensionDto`

```typescript
interface ScreenDimensionDto {
  width: number
  height: number
}

interface RiskSignalsDto {
  deviceId: string
  deviceName?: string
  osVersion?: string
  userTimeZoneOffset: string
  language: string
  screenDimensions?: ScreenDimensionDto
  accountTenure: string
  elapsedTimeSinceBoot?: number | null
  screenBrightness?: number | null
  isRootedDevice?: boolean | null
}
```

### `CreateEnrollmentRequest`

```typescript
interface CreateEnrollmentRequest {
  paymentId?: string
  organisationId: string
  authorisationServerId: string
  enrollment: EnrollmentDto
  riskSignals?: RiskSignalsDto
  redirectUri: string
}
```

### `CreateEnrollmentResponse`

```typescript
interface CreateEnrollmentResponse {
  consentId?: string | null
  id: string
  redirectUrl?: string
}
```

### `RegisterDeviceRequest`

```typescript
interface RegisterDeviceRequest {
  state: string
  code: string
  idToken: string
  tenantId: string
  platform: PlatformEnrollment
  rp?: string
}
```

### `EnrollmentList` / item da lista

```typescript
interface EnrollmentList {
  id: string
  username: string
  subTenant: string
  enrollments: EnrollmentUserResponseDto[]
}

interface EnrollmentUserResponseDto {
  externalId: string
  createDateTime: Date
  lastChangedDateTime: Date
  organisationId: string
  authorisationServerId: string
  enrollmentId: string
  status: string
  document: string
  debtor: PaymentDebitorDto
}
```

O pacote exporta `EnrollmentUserResponseDto` com o nome **`Enrollment`**:

```typescript
type Enrollment = EnrollmentUserResponseDto
```

### `RevokeEnrollmentResponse`

```typescript
interface RevokeEnrollmentResponse {
  data: string
  message: string
  type: 'success' | 'error'
  statusCode: number
}
```

### `PaymentWithEnrollmentRequest`

Campos principais exportados (há tipos internos `PaymentDto`, agendadores e FIDO no mesmo arquivo fonte):

```typescript
interface PaymentWithEnrollmentRequest {
  fidoSignOptions: {
    rp?: string
    platform: 'ANDROID' | 'BROWSER' | 'CROSS_PLATFORM' | 'IOS'
  }
  enrollmentId: string
  organisationId: string
  authorisationServerId: string
  paymentId?: string
  payment?: {
    details: string
    externalId?: string
    redirectUri: string
    cpfCnpj: string
    value: number
    creditor: {
      name: string
      personType: PersonType
      cpfCnpj: string
      accountNumber: string
      accountIssuer: string
      accountPixKey: string | null
      accountIspb: string
      accountType: AccountType
    }
    debitor?: PaymentDebitorDto | null
    originalRecurringPaymentId?: string
    schedule?: {
      single?: { date: string } | null
      daily?: { startDate: string; quantity: number } | null
      weekly?: { dayOfWeek: DayWeekType; startDate: string; quantity: number } | null
      monthly?: { dayOfMonth: number; startDate: string; quantity: number } | null
      custom?: { dates: string[]; additionalInformation: string } | null
    } | null
    txId?: string[]
  }
}
```

`DayWeekType` é um `enum` espelhando os valores `SEGUNDA_FEIRA` … `DOMINGO`.

### `RetornoJsrPaymentDto`

Retorno típico de **`createPaymentWithEnrollment`** (estrutura pública relevante):

```typescript
interface RetornoJsrPaymentDto {
  consentId: string
  id: string
  fidoSignOptions: {
    data: {
      challenge: string
      timeout: number
      rpId: string
      allowCredentials?: { id: string; type: 'public-key' }[]
      userVerification?: 'required' | 'preferred' | 'discouraged'
      extensions?: { additionalProp1: Record<string, unknown> }
    }
    links: { self: string; next: string; last: string }
    meta: { totalRecords: number; totalPages: number }
    passKeyId?: string
    transports?: string[]
  }
}
```

### Alias `CreatePaymentWithEnrollmentResponse`

```typescript
type CreatePaymentWithEnrollmentResponse = CreateConsentResponse
```

(`CreateConsentResponse` neste arquivo de enrollment é o wrapper de API para o fluxo JSR; ver `enrollment.types.ts`.)

---

## Pagamento automático / recorrente (`automatic-payment`)

Tipos e validação alinhados a `src/types/automatic-payment.types.ts`, `src/utils/automatic-payment.utils.ts` (Zod), `src/services/automatic-payments.service.ts` e `src/controllers/automatic-payments.controller.ts`. O tipo de entrada **`CreateAutomaticPaymentRequest`** é `z.infer<typeof createAutomaticPaymentRequestSchema>`.

### Visão geral do fluxo público

- **`createAutomaticPaymentRequest(credentials, payload)`** — obtém token (subtenant), valida o payload, `POST` em `${apiBaseUrl}${ENDPOINTS.PAYMENTS_REQUEST}` (mesmo path base que `createPaymentRequest`), devolve **`apiResponse.data`** como **`AutomaticPaymentRequestCreated`**.
- Falha de validação Zod → `LinaPayError` com mensagem **`Invalid payload`**.

### `CreateAutomaticPaymentRequest` (estrutura lógica inferida do schema)

Campos de topo:

```typescript
interface CreateAutomaticPaymentRequest {
  redirectUrl: string
  details: string
  recurringConsent: RecurringConsentAutomaticPayment
  canBeAutomaticallyRevoked?: boolean
}
```

### `RecurringConsentAutomaticPayment`

```typescript
interface RecurringConsentAutomaticPayment {
  loggedUser: {
    document: {
      rel: 'CPF' | 'CNPJ'
      identification: string
    }
  }
  creditors: Array<{
    name: string
    personType: 'PESSOA_NATURAL' | 'PESSOA_JURIDICA'
    cpfCnpj: string
  }>
  additionalInformation?: string
  debtorAccount?: {
    ispb: string
    issuer: string
    number: string
    accountType: 'CACC' | 'SLRY' | 'SVGS' | 'TRAN'
  }
  recurringConfiguration:
    | { automatic: AutomaticConfiguration }
    | { sweeping: SweepingConfiguration }
}
```

### `AutomaticConfiguration` (ramo `recurringConfiguration.automatic`)

```typescript
interface AutomaticConfiguration {
  contractId: string
  interval: 'SEMANAL' | 'MENSAL' | 'ANUAL' | 'SEMESTRAL'
  referenceStartDate: string
  contractDebtor: {
    name: string
    document: {
      identification: string
      rel: 'CPF' | 'CNPJ'
    }
  }
  firstPayment?: {
    type: 'PIX'
    date: string
    currency: 'BRL'
    amount: string
    remittanceInformation: string
    creditorAccount: {
      ispb: string
      issuer: string
      number: string
      accountType: 'CACC' | 'SLRY' | 'SVGS' | 'TRAN'
    }
  }
  paymentConfig?: {
    amount: string
    remittanceInformation: string
    creditorAccount: {
      ispb: string
      issuer: string
      number: string
      accountType: 'CACC' | 'SLRY' | 'SVGS' | 'TRAN'
    }
  }
  fixedAmount?: string
  minimumVariableAmount?: string
  maximumVariableAmount?: string
  isRetryAccepted?: boolean
}
```

### `SweepingConfiguration` (ramo `recurringConfiguration.sweeping`)

`periodicLimits` é uma **union** — exatamente **um** entre `day`, `week`, `month` ou `year`:

```typescript
type PeriodicLimitsSweeping =
  | {
      day: { quantityLimit: number; transactionLimit: string }
    }
  | {
      week: { quantityLimit: number; transactionLimit: string }
    }
  | {
      month: { quantityLimit: number; transactionLimit: string }
    }
  | {
      year: { quantityLimit: number; transactionLimit: string }
    }

interface SweepingConfiguration {
  totalAllowedAmount: string
  transactionLimit: string
  periodicLimits: PeriodicLimitsSweeping
  startDateTime: string
}
```

### `AutomaticPaymentRequestCreated` (retorno público do SDK)

```typescript
interface AutomaticPaymentRequestCreated {
  redirectUrl: string
  paymentRequestId: string
}
```

### `CreateAutomaticPaymentRequestApiResponse` (envelope bruto da API — não exportado pelo `index` do pacote)

Útil para depuração e alinhamento com `automatic-payments.service.ts`:

```typescript
interface CreateAutomaticPaymentRequestApiResponse {
  data: AutomaticPaymentRequestCreated
  message: string
  type: 'success' | 'error'
}
```

### Constante exportada para tipos / testes

- **`createAutomaticPaymentRequestSchema`** — export em `automatic-payment.utils.ts`; usado para `z.infer` em `automatic-payment.types.ts`.

### Função utilitária (não exportada pelo `src/index.ts` do pacote)

- **`validateAutomaticPaymentRequestPayload(payload)`** — valida antes do `fetch`; lança `LinaPayError('Invalid payload')` se o parse Zod falhar.

---

## Contas de recebimento (`receiving-accounts`)

Tipos em `src/types/receiving-accounts.types.ts`, validação Zod em `src/utils/receiving-accounts.utils.ts`, HTTP em `src/services/receiving-accounts.service.ts`, API pública em `src/controllers/receiving-accounts.controller.ts`. Base de URL: **`apiBaseUrl` + `ENDPOINTS.RECEIVING_ACCOUNTS`** (`/api/v1/sub-tenants-accounts`). O SDK devolve **`data`** desempacotado da resposta JSON (`ReceivingAccount` ou `ReceivingAccount[]` na listagem).

### Visão geral dos métodos públicos

| Método | HTTP | Validação (Zod) | Retorno |
|--------|------|-----------------|---------|
| `createReceivingAccount` | `POST …/:subTenantId/receiving-accounts` (corpo = só `account`) | `createReceivingAccountSchema` | `ReceivingAccount` |
| `listReceivingAccounts` | `GET …/:subTenantId/receiving-accounts` | `listReceivingAccountsRequestSchema` (`subTenantId` apenas) | `ReceivingAccount[]` |
| `getReceivingAccount` | `GET …/:subTenantId/:accountId` | `receivingAccountByIdRequestSchema` | `ReceivingAccount` |
| `updateReceivingAccount` | `PATCH …/:subTenantId/:accountId` (corpo = payload completo) | `updateReceivingAccountSchema` | `ReceivingAccount` |
| `deleteReceivingAccount` | `DELETE …/:subTenantId/:accountId` | `receivingAccountByIdRequestSchema` | `ReceivingAccount` |

Falha de validação → **`LinaPayError('Invalid payload')`**.

### `BaseReceivingAccountDTO`

Campos da conta no corpo de criação; na criação, `accountType` é validado como enum **`CACC` | `SLRY` | `SVGS` | `TRAN`**.

```typescript
type BaseReceivingAccountDTO = {
  bankIspb: string
  agency: string
  accountNumber: string
  accountType: string
  holderName: string
  holderDocument: string
}
```

### `CreateReceivingAccountRequest`

```typescript
type CreateReceivingAccountRequest = {
  subTenantId: string
  account: BaseReceivingAccountDTO
}
```

### `UpdateReceivingAccountRequest`

```typescript
type UpdateReceivingAccountRequest = {
  subTenantId: string
  accountId: string
  account: Partial<BaseReceivingAccountDTO>
}
```

### `BaseReceivingAccountRequest`

Usado em **`listReceivingAccounts`** (apenas `subTenantId`) e em **`getReceivingAccount`** / **`deleteReceivingAccount`** (`subTenantId` + **`accountId`** obrigatório na validação por id).

```typescript
type BaseReceivingAccountRequest = {
  subTenantId: string
  accountId?: string
}
```

### `ReceivingAccount`

Objeto típico retornado após unwrap de `data` (create, get, update, delete).

```typescript
type ReceivingAccount = {
  id: string
  bankIspb: string
  agency: string
  accountNumber: string
  accountType: string
  holderName: string
  holderDocument: string
  createdAt: string
  updatedAt: string
}
```

### `ReceivingAccountApiEnvelope<T>` (interno ao serviço)

Não exportado pelo `types/index` do pacote; usado para tipar a resposta HTTP antes do unwrap:

```typescript
type ReceivingAccountApiEnvelope<T> = {
  data: T
  message: string
  type: string
}
```

### Schemas e funções em `receiving-accounts.utils.ts` (exports do módulo)

- **`createReceivingAccountSchema`**, **`listReceivingAccountsRequestSchema`**, **`receivingAccountByIdRequestSchema`**, **`updateReceivingAccountSchema`**
- **`validateCreateReceivingAccountRequestPayload`**, **`validateListReceivingAccountsRequestPayload`**, **`validateReceivingAccountByIdRequestPayload`**, **`validateUpdateReceivingAccountRequestPayload`**

*(As funções de validação não são reexportadas em `src/index.ts` do SDK — uso interno dos serviços.)*

---

## Aliases de export do pacote

Conforme `src/types/index.ts` (payment request, pagamento automático e contas de recebimento):

| Nome exportado | Origem |
|----------------|--------|
| `PaymentRequestCreated` | `payment.types` (retorno de `createPaymentRequest`) |
| `PaymentRequestData` | `payment.types` (retorno de `getPaymentRequest`) |
| `PaymentRequestPaymentItem` | `payment.types` (itens de `PaymentRequestData.payments`) |
| `CreateAutomaticPaymentRequest` | `automatic-payment.types` (inferido do Zod; payload de `createAutomaticPaymentRequest`) |
| `AutomaticPaymentRequestCreated` | `automatic-payment.types` (retorno de `createAutomaticPaymentRequest`) |
| `BaseReceivingAccountDTO` | `receiving-accounts.types` |
| `CreateReceivingAccountRequest` | `receiving-accounts.types` |
| `UpdateReceivingAccountRequest` | `receiving-accounts.types` |
| `BaseReceivingAccountRequest` | `receiving-accounts.types` |
| `ReceivingAccount` | `receiving-accounts.types` |
| `CreatePaymentWithEnrollmentResponse` | `CreateConsentResponse` (enrollment.types) |
| `Enrollment` | `EnrollmentUserResponseDto` |

---

## Manutenção

Ao atualizar o **README.md** (em especial §4 `createPaymentRequest`, §5 `getPaymentRequest`, §12 `createAutomaticPaymentRequest`, §13 contas de recebimento e **Tipos principais**), revise este arquivo e o **SKILL.md** para manter parâmetros, retornos, tabelas e nomes de tipos alinhados.
