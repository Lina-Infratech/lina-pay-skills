# Referência de tipagens — @lina-openx/web-lina-pay-sdk

Documento de apoio ao **README.md** e ao skill `web-lina-pay-sdk`. Consolida tipos citados na documentação do SDK e os **exportados publicamente** via `src/types/index.ts` e `src/index.ts`. Fluxos **§4 `createPaymentRequest` / §5 `getPaymentRequest` / §12.1–§12.2 pagamento automático (`createAutomaticPaymentRequest`, `getAutomaticPaymentRequest`, `TokenCredentials`) / §13 contas de recebimento e §13.6–§13.7 identificadores bancários (`getBankIdentifiers`, `getBankIdentifier`, tipos `BankIdentifier`, `GetBankIdentifiersRequest`, `GetBankIdentifierRequest`) / §14 jornada otimizada / Linked Journey (`linkedJourney.createOptimizedBinding`, `.getConsentById`, `.getAccountsByUserId`)** e a seção **Tipos principais** do README devem bater com este arquivo; ajustes finos podem existir no código-fonte (`src/types/*.ts`).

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
12. [Jornada otimizada / Linked Journey (`linked-journey`)](#jornada-otimizada--linked-journey-linked-journey)
13. [Aliases de export do pacote](#aliases-de-export-do-pacote)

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

Parâmetro `credentials` da **maioria** dos métodos do SDK (consentimento, pagamentos “clássicos”, enrollment, participantes, etc.). Em **contas de recebimento** e **identificadores bancários**, o controller aceita **`LinaPayCredentials | TokenCredentials`** (ver `receiving-accounts.controller.ts`).

### `TokenCredentials` (exportado — uso em **pagamento automático**)

Bearer fornecido pelo integrador; **não** inclui `subtenantId` / `subtenantSecret`. Usado como primeiro argumento de **`createAutomaticPaymentRequest`** e **`getAutomaticPaymentRequest`** quando o access token já foi obtido fora do fluxo IAM deste SDK. O mesmo padrão **`{ access_token }`** é aceite em **`createReceivingAccount`**, **`listReceivingAccounts`**, **`getReceivingAccount`**, **`updateReceivingAccount`**, **`deleteReceivingAccount`**, **`getBankIdentifiers`** e **`getBankIdentifier`** (union no primeiro parâmetro).

```typescript
interface TokenCredentials {
  access_token: string
}
```

Tipagem mutuamente exclusiva com `LinaPayCredentials` em `src/types/auth.types.ts` (`subtenantId?` / `subtenantSecret?` como `never` em `TokenCredentials` e o inverso em `LinaPayCredentials`).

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

### Autenticação nos métodos públicos (`credentials`)

Ambos **`createAutomaticPaymentRequest`** e **`getAutomaticPaymentRequest`** aceitam:

```typescript
type AutomaticPaymentsAuth = LinaPayCredentials | TokenCredentials
```

- Com **`LinaPayCredentials`**: o controller chama **`getAccessToken`** (IAM `client_credentials`, cache interno em `auth.service.ts`).
- Com **`TokenCredentials`**: usa **`access_token`** diretamente como Bearer (sem pedido ao IAM neste passo).

Implementação: **`resolveAutomaticPaymentsAccessToken`** em `automatic-payments.controller.ts`.

### Visão geral do fluxo público

- **`createAutomaticPaymentRequest(credentials, payload)`** — resolve o Bearer (IAM ou token direto), valida o payload com Zod, `POST` em `${apiBaseUrl}${ENDPOINTS.PAYMENTS_REQUEST}` com corpo JSON do consentimento recorrente, devolve **`apiResponse.data`** como **`AutomaticPaymentRequestCreated`**.
- **`getAutomaticPaymentRequest(credentials, payload)`** — resolve o Bearer da mesma forma; valida **`GetAutomaticPaymentRequest`** (`paymentRequestId` não vazio); `GET` em `${apiBaseUrl}${ENDPOINTS.PAYMENTS_REQUEST}/request/${paymentRequestId}`; devolve **`apiResponse.data`** como **`AutomaticPaymentRequest`**.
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

### `GetAutomaticPaymentRequest` (parâmetro de consulta)

```typescript
type GetAutomaticPaymentRequest = {
  paymentRequestId: string
}
```

Validado por **`getAutomaticPaymentRequestSchema`** / **`validateGetAutomaticPaymentRequestPayload`** antes do `GET`.

### `AutomaticPaymentRequest` (retorno de `getAutomaticPaymentRequest`)

Objeto **`data`** desempacotado; estrutura grande (status, consentimento, credores, `recurringConfigurationAutomatic` | `Sweeping` | `Vrp`, `automaticPayments[]`, `subTenant`, etc.). Definição completa em **`automatic-payment.types.ts`** (`export type AutomaticPaymentRequest`).

### `GetAutomaticPaymentRequestApiResponse` (envelope bruto da API — não exportado pelo `index` do pacote)

```typescript
interface GetAutomaticPaymentRequestApiResponse {
  data: AutomaticPaymentRequest
  message: string
  type: 'success' | 'error'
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

### Constantes e schemas exportados (`automatic-payment.utils.ts`)

- **`createAutomaticPaymentRequestSchema`** — usado para `z.infer` → `CreateAutomaticPaymentRequest` em `automatic-payment.types.ts`.
- **`getAutomaticPaymentRequestSchema`** — `{ paymentRequestId: string.min(1) }`.

### Funções utilitárias (não reexportadas em `src/index.ts` do pacote)

- **`validateAutomaticPaymentRequestPayload`** — antes do `POST`.
- **`validateGetAutomaticPaymentRequestPayload`** — antes do `GET`.

Ambas lançam **`LinaPayError('Invalid payload')`** se o parse Zod falhar.

---

## Contas de recebimento (`receiving-accounts`)

Tipos em `src/types/receiving-accounts.types.ts`, validação Zod em `src/utils/receiving-accounts.utils.ts`, HTTP em `src/services/receiving-accounts.service.ts`, API pública em `src/controllers/receiving-accounts.controller.ts`. Base de URL: **`apiBaseUrl` + `ENDPOINTS.RECEIVING_ACCOUNTS`** (`/api/v1/sub-tenants-accounts`). O SDK devolve **`data`** desempacotado da resposta JSON (`ReceivingAccount`, `ReceivingAccount[]`, **`BankIdentifier`** ou **`BankIdentifier[]`**, conforme o método).

**Credenciais:** todos os métodos públicos desta área usam **`credentials: LinaPayCredentials | TokenCredentials`** (token IAM ou Bearer direto), com a mesma resolução de Bearer que nos outros controllers (`access_token` presente vs `getAccessToken`).

### Visão geral dos métodos públicos

| Método | HTTP | Validação (Zod) | Retorno |
|--------|------|-----------------|---------|
| `createReceivingAccount` | `POST …/:subTenantId/receiving-accounts` (corpo = só `account`) | `createReceivingAccountSchema` | `ReceivingAccount` |
| `listReceivingAccounts` | `GET …/:subTenantId/receiving-accounts` | `listReceivingAccountsRequestSchema` (`subTenantId` apenas) | `ReceivingAccount[]` |
| `getReceivingAccount` | `GET …/:subTenantId/:accountId` | `receivingAccountByIdRequestSchema` | `ReceivingAccount` |
| `updateReceivingAccount` | `PATCH …/:subTenantId/:accountId` (corpo = payload completo) | `updateReceivingAccountSchema` | `ReceivingAccount` |
| `deleteReceivingAccount` | `DELETE …/:subTenantId/:accountId` | `receivingAccountByIdRequestSchema` | `ReceivingAccount` |
| `getBankIdentifiers` | `GET …/bank-identifiers` + query opcional `search`, `limit` | `getBankIdentifiersRequestSchema` | `BankIdentifier[]` |
| `getBankIdentifier` | `GET …/bank-identifiers/:bankIspb` (sem corpo) | `getBankIdentifierRequestSchema` (`bankIspb` string não vazia) | `BankIdentifier` |

Falha de validação → **`LinaPayError('Invalid payload')`**.

### Identificadores bancários (ISPB / nome)

Endpoints **sem** `:subTenantId` no path (globais sob `RECEIVING_ACCOUNTS`):

- **`getBankIdentifiers(credentials, payload)`** — lista bancos; `payload` pode ser `{}` ou incluir **`search`** e **`limit`** (strings opcionais). Apenas valores não vazios são acrescentados à query string.
- **`getBankIdentifier(credentials, payload)`** — um banco pelo **`bankIspb`** na URL (`encodeURIComponent` no serviço).

### `GetBankIdentifiersRequest`

```typescript
type GetBankIdentifiersRequest = {
  search?: string
  limit?: string
}
```

### `GetBankIdentifierRequest`

```typescript
type GetBankIdentifierRequest = {
  bankIspb: string
}
```

### `BankIdentifier`

Objeto em `data` para os dois métodos acima (alinhado a `receiving-accounts.types.ts`).

```typescript
type BankIdentifier = {
  name: string
  ispb: string
}
```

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

- **`createReceivingAccountSchema`**, **`listReceivingAccountsRequestSchema`**, **`receivingAccountByIdRequestSchema`**, **`updateReceivingAccountSchema`**, **`getBankIdentifiersRequestSchema`**, **`getBankIdentifierRequestSchema`**
- **`validateCreateReceivingAccountRequestPayload`**, **`validateListReceivingAccountsRequestPayload`**, **`validateReceivingAccountByIdRequestPayload`**, **`validateUpdateReceivingAccountRequestPayload`**, **`validateGetBankIdentifiersRequestPayload`**, **`validateGetBankIdentifierRequestPayload`**

*(As funções de validação não são reexportadas em `src/index.ts` do SDK — uso interno dos serviços.)*

---

## Jornada otimizada / Linked Journey (`linked-journey`)

Tipos em `src/types/linked-journey.types.ts`, validação Zod em `src/utils/linked-journey.utils.ts`, HTTP em `src/services/linked-journey.service.ts`, API pública em `src/controllers/linked-journey.controller.ts`. Base de URL: **`apiBaseUrl` + `ENDPOINTS.LINKED_JOURNEY`** (`/api/v1/linked-journey`). O SDK devolve **`data`** desempacotado do envelope `LinkedJourneyApiEnvelope<T>` (`{ data, message, type }`).

**Credenciais:** as três funções públicas usam **`credentials: LinaPayCredentials | TokenCredentials`**, com a mesma resolução de Bearer dos demais controllers (`access_token` presente vs `getAccessToken`).

**Export:** diferente de `enrollment.*` (que tem export individual **e** namespace), as funções de Linked Journey **só** existem como propriedades do objeto **`linkedJourney`** exportado em `src/index.ts` — não há `export { createOptimizedBinding, getConsentById, getAccountsByUserId }` solto.

```typescript
export const linkedJourney = {
  createOptimizedBinding,
  getConsentById,
  getAccountsByUserId,
}
```

### Visão geral dos métodos públicos

| Método | HTTP | Validação (Zod) | Retorno |
|--------|------|-----------------|---------|
| `linkedJourney.createOptimizedBinding` | `POST …/jsr` | `createLinkedJourneySchema` (mesmo formato de `CreateEnrollmentRequest`, sem `riskSignals`) | `CreateLinkedJourneyResponse` |
| `linkedJourney.getConsentById` | `GET …/consents/:consentId` (URL-encoded) | `consentIdSchema` (`z.string()`) | `DataLinkConsentData` |
| `linkedJourney.getAccountsByUserId` | `GET …/accounts/:userId` (URL-encoded) | `userIdSchema` (`z.string()`) | `DataLinkAccountItem[]` |

Falha de validação → **`LinaPayError('Invalid payload')`** (via `validateCreateLinkedJourneyPayload` / `validateConsentIdPayload` / `validateUserIdPayload`).

### `createOptimizedBinding` — coleta automática de IP e risk signals

Igual aos métodos de `enrollment.service.ts`, `createOptimizedBinding` chama **`getClientIp()`** (`src/utils/ip.utils.ts`, `GET https://checkip.amazonaws.com/`, resultado cacheado em memória no módulo) e **`getRiskSignals()`** em paralelo (`Promise.all`), enviando o IP no header **`X-Client-IP`** e os risk signals dentro do corpo (`{ ...payload, riskSignals }`).

```typescript
function createOptimizedBinding(
  accessToken: string,
  payload: Omit<CreateEnrollmentRequest, 'riskSignals'>,
): Promise<CreateLinkedJourneyResponse>
```

### `CreateLinkedJourneyResponse` (retorno de `createOptimizedBinding`)

```typescript
interface CreateLinkedJourneyResponse {
  id: string
  consentId?: string | null
  redirectUrl?: string
}
```

### `DataLinkConsentData` (retorno de `getConsentById`)

```typescript
interface DataLinkConsentData {
  consentId: string
  status: string
  statusUpdateDateTime: string
  permissions: string[]
  creationDateTime: string
  expirationDateTime: string
  userId?: string
}
```

### `DataLinkAccountItem` (elementos do array retornado por `getAccountsByUserId`)

```typescript
interface DataLinkAccountItem {
  accountId: string
  brandName: string
  brandCnpj?: string
  companyCnpj: string
  type: string
  compeCode: string
  branchCode: string
  number: string
  checkDigit: string
  status: string
  balance?: DataLinkAccountBalance
  details?: DataLinkAccountDetails
}
```

### `DataLinkAccountBalance` / `DataLinkAccountDetails` / `DataLinkMoneyAmount`

Subestruturas opcionais de `DataLinkAccountItem`.

```typescript
interface DataLinkMoneyAmount {
  amount: string
  currency: string
}

interface DataLinkAccountBalance {
  availableAmount: DataLinkMoneyAmount
  blockedAmount?: DataLinkMoneyAmount
  automaticallyInvestedAmount?: DataLinkMoneyAmount
  date: string
}

interface DataLinkAccountDetails {
  type: string
  subtype: string
  currency: string
  brandName: string
  companyCnpj: string
  compeCode: string
  branchCode: string
  number: string
  checkDigit: string
}
```

### `LinkedJourneyApiEnvelope<T>` (interno ao serviço — não exportado pelo `types/index` do pacote)

```typescript
interface LinkedJourneyApiEnvelope<T> {
  data: T
  message: string
  type: 'success' | 'error'
}
```

### Schemas e funções em `linked-journey.utils.ts` (não reexportadas em `src/index.ts` do pacote)

- **`validateCreateLinkedJourneyPayload`** — antes do `POST …/jsr`; valida o mesmo shape de `CreateEnrollmentRequest.enrollment` (incl. `debtor.accountType: 'CACC' | 'SVGS' | 'TRAN'`, observe que **não** inclui `SLRY` como em outros enums de `accountType`).
- **`validateConsentIdPayload`** — `consentId` como `z.string()` antes do `GET …/consents/:consentId`.
- **`validateUserIdPayload`** — `userId` como `z.string()` antes do `GET …/accounts/:userId`.

Todas lançam **`LinaPayError('Invalid payload')`** se o parse Zod falhar.

---

## Aliases de export do pacote

Conforme `src/types/index.ts` (auth, payment request, pagamento automático e contas de recebimento):

| Nome exportado | Origem |
|----------------|--------|
| `LinaPayCredentials` | `auth.types` |
| `TokenCredentials` | `auth.types` (Bearer direto; **automatic-payments** e **receiving-accounts** / identificadores bancários no SDK atual) |
| `PaymentRequestCreated` | `payment.types` (retorno de `createPaymentRequest`) |
| `PaymentRequestData` | `payment.types` (retorno de `getPaymentRequest`) |
| `PaymentRequestPaymentItem` | `payment.types` (itens de `PaymentRequestData.payments`) |
| `CreateAutomaticPaymentRequest` | `automatic-payment.types` (inferido do Zod; payload de `createAutomaticPaymentRequest`) |
| `AutomaticPaymentRequestCreated` | `automatic-payment.types` (retorno de `createAutomaticPaymentRequest`) |
| `GetAutomaticPaymentRequest` | `automatic-payment.types` (argumento de `getAutomaticPaymentRequest`) |
| `AutomaticPaymentRequest` | `automatic-payment.types` (retorno de `getAutomaticPaymentRequest`) |
| `BaseReceivingAccountDTO` | `receiving-accounts.types` |
| `CreateReceivingAccountRequest` | `receiving-accounts.types` |
| `UpdateReceivingAccountRequest` | `receiving-accounts.types` |
| `BaseReceivingAccountRequest` | `receiving-accounts.types` |
| `ReceivingAccount` | `receiving-accounts.types` |
| `BankIdentifier` | `receiving-accounts.types` |
| `GetBankIdentifiersRequest` | `receiving-accounts.types` |
| `GetBankIdentifierRequest` | `receiving-accounts.types` |
| `CreatePaymentWithEnrollmentResponse` | `CreateConsentResponse` (enrollment.types) |
| `Enrollment` | `EnrollmentUserResponseDto` |
| `CreateLinkedJourneyResponse` | `linked-journey.types` (retorno de `linkedJourney.createOptimizedBinding`) |
| `DataLinkConsentData` | `linked-journey.types` (retorno de `linkedJourney.getConsentById`) |
| `DataLinkAccountItem` | `linked-journey.types` (elementos do array de `linkedJourney.getAccountsByUserId`) |
| `DataLinkAccountBalance` | `linked-journey.types` |
| `DataLinkAccountDetails` | `linked-journey.types` |
| `DataLinkMoneyAmount` | `linked-journey.types` |

As funções **`getBankIdentifiers`** e **`getBankIdentifier`** são exportadas em **`src/index.ts`** (junto com as demais da API pública do pacote). Já **`createOptimizedBinding`**, **`getConsentById`** e **`getAccountsByUserId`** **não** têm export individual — só existem como propriedades do objeto **`linkedJourney`** (mesmo padrão de `automaticPayments` e `receivingAccounts`).

---

## Manutenção

Ao atualizar o **README.md** (em especial §4 `createPaymentRequest`, §5 `getPaymentRequest`, §12.1–§12.2 pagamento automático incl. `TokenCredentials`, §13 contas de recebimento, **§13.6–§13.7 identificadores bancários**, **§14 jornada otimizada (`linkedJourney`)** e **Tipos principais**), revise este arquivo e o **SKILL.md** para manter parâmetros, retornos, tabelas e nomes de tipos alinhados.
