---
name: web-lina-pay-sdk
description: Documentação e integração do pacote npm @lina-openx/web-lina-pay-sdk (Lina OpenX / Open Finance). Use este skill quando o usuário pedir ajuda com o SDK, exemplos de chamadas aos controllers, payloads, tipos TypeScript, fluxos de consentimento/pagamento/enrollment, participantes, configuração de ambiente, tratamento de erros ou organização do repositório web-lina-pay-sdk. Inclua pagamento automático/recorrente, consentimento recorrente (configuração automática ou varredura/sweeping), createAutomaticPaymentRequest, CreateAutomaticPaymentRequest e AutomaticPaymentRequestCreated quando o assunto for recorrência Open Finance neste SDK. Use também quando mencionar LinaPay, embedded payment manager, IAM Lina, subtenant, createConsent, createPayment, createPaymentRequest, getPaymentRequest, createAutomaticPaymentRequest, PaymentRequestCreated, PaymentRequestData, enrollment ou FIDO no contexto deste projeto.
---

# Web Lina Pay SDK — skill de documentação

Skill para orientar assistentes e desenvolvedores com base na documentação oficial do SDK e nas tipagens de referência.

## Fonte da verdade (ordem de consulta)

1. **`README.md`** na raiz do repositório — descrição, instalação, métodos, exemplos, estrutura de pastas, execução local, erros e tipos principais.
2. **`reference.md`** (nesta pasta) — catálogo consolidado de tipagens alinhado ao README e ao que o pacote exporta em `src/types/index.ts` e `src/index.ts` (inclui **pagamento automático / recorrente** em § dedicado).
3. **Código em `src/`** — quando o README não cobrir um detalhe ou houver divergência; prefira citar arquivos concretos (`controllers/`, `services/`, `types/`).

## Mapa do README (seções → conteúdo)

| Seção README | O que cobre |
|--------------|-------------|
| Descrição | Escopo do SDK (consentimento, payment request, pagamento automático/recorrente, consulta de payment request, pagamento, enrollment, participantes, FIDO/WebAuthn). |
| Instalação | `npm` / `yarn` / `pnpm` para `@lina-openx/web-lina-pay-sdk`. |
| Como usar → Importação | Funções e `LinaPayError` exportados pelo pacote. |
| Configuração inicial | `configure({ iamBaseUrl, apiBaseUrl })` — HML vs produção. |
| Métodos 1–12 | API pública dos controllers (ver tabela abaixo). |
| Organização de pastas | `src/config`, `controllers`, `services`, `types`, `utils`, `index.ts`. |
| Como rodar localmente | Node 18+, scripts `dev`, `test`, `format`, `build`, `ci`, clone, pasta `example/`. |
| Tratamento de erros | `try/catch`, `instanceof LinaPayError`, `statusCode`. |
| Tipos principais | Credenciais, consentimento, `CreatePaymentRequestDTO`, `CreateAutomaticPaymentRequest` / `AutomaticPaymentRequestCreated`, `PaymentRequestCreated` (retorno de `createPaymentRequest`), `PaymentRequestData` + `PaymentRequestPaymentItem` (retorno de `getPaymentRequest`), demais tipos citados nos exemplos. |
| Licença / Suporte | MIT, contatos e issues GitLab. |

## Métodos públicos (ordem do README)

| # | Função | Resumo |
|---|--------|--------|
| 1 | `configure` | URLs base IAM e API (`LinaPayConfig`). |
| 2 | `createConsent` | Consentimento de pagamento (`CreateConsentRequest` → `CreateConsentResponse`). |
| 3 | `createPayment` | Pagamento pós-OAuth (`CreatePaymentRequest`: state, code, idToken, tenantId → `CreatePaymentResponse`). |
| 4 | `createPaymentRequest` | Solicitação de pagamento distinta de `createPayment` (`CreatePaymentRequestDTO` → `Promise<PaymentRequestCreated>`: `id`, `redirectUri`); validação Zod; erro `Invalid payload`. |
| 5 | `getPaymentRequest` | Consulta detalhes (`GET` …/requests/:id); `(credentials, id)` → `Promise<PaymentRequestData>`; o `id` costuma ser `PaymentRequestCreated.id`; SDK devolve só o `data` do envelope; datas ISO em **string** (não `Date` em runtime) — ver tabela de campos no README §5. |
| 6 | `createEnrollment` | Enrollment FIDO (`CreateEnrollmentRequest` → `CreateEnrollmentResponse`). |
| 7 | `registerDevice` | Callback pós-enrollment (`RegisterDeviceRequest` → tipo exportado como `Enrollment`). |
| 8 | `getEnrollmentList` | Lista por CPF (`EnrollmentList`). |
| 9 | `revokeEnrollment` | Revoga por ID (`RevokeEnrollmentResponse`). |
| 10 | `createPaymentWithEnrollment` | Pagamento com enrollment (`PaymentWithEnrollmentRequest` → `RetornoJsrPaymentDto`). |
| 11 | `getParticipants` | Participantes (`Participant[]`). |
| 12 | `createAutomaticPaymentRequest` | Solicitação de **pagamento automático / recorrente** (consentimento recorrente: ramo `automatic` ou `sweeping`). `CreateAutomaticPaymentRequest` → `Promise<AutomaticPaymentRequestCreated>` (`redirectUrl`, `paymentRequestId`); validação Zod em `automatic-payment.utils`; mesmo `POST` base que `createPaymentRequest` (`ENDPOINTS.PAYMENTS_REQUEST`); erro `Invalid payload` se validação falhar. Controller em `src/controllers/automatic-payments.controller.ts`. |

## Distinções importantes (evitar confusão)

- **`createPayment`** vs **`createPaymentRequest`**: o primeiro finaliza fluxo com tokens OAuth; o segundo envia dados do pagamento (valor, credor, redirect, schedule etc.) e retorna **`PaymentRequestCreated`** (`id`, `redirectUri`).
- **`createPaymentRequest`** vs **`getPaymentRequest`**: o primeiro cria a solicitação (`POST`) e retorna **`PaymentRequestCreated`** (`id`, `redirectUri`); o segundo consulta (`GET`) e retorna **`PaymentRequestData`** (objeto completo tipado no README e em `reference.md`).
- **`createPaymentRequest`** vs **`createAutomaticPaymentRequest`**: ambos usam `POST` no mesmo path base de pagamentos (`PAYMENTS_REQUEST`), mas o **payload** é diferente — DTO de solicitação simples (`redirectUri`, `value`, `creditor`, `schedule`…) vs **consentimento recorrente** (`redirectUrl`, `details`, `recurringConsent` com `automatic` ou `sweeping`). Retornos distintos: `PaymentRequestCreated` (`id`) vs **`AutomaticPaymentRequestCreated`** (`paymentRequestId`, `redirectUrl`). Ver README §12 e `reference.md` § pagamento automático.
- **`CreatePaymentRequest`** (OAuth) vs **`CreatePaymentRequestDTO`** (solicitação de pagamento): nomes parecidos, payloads completamente diferentes — ver `reference.md`.
- Credenciais: sempre `LinaPayCredentials` (`subtenantId`, `subtenantSecret`); o SDK obtém o access token internamente.

## Como responder perguntas sobre o SDK

- Preferir exemplos em TypeScript alinhados ao README (nomes de campos e enums: `PESSOA_NATURAL`, `CACC`, dias da semana em português com `_FEIRA`, etc.).
- Mencionar `configure` quando o ambiente não for o padrão.
- Para payloads de **`createPaymentRequest`**, lembrar que a validação runtime exige `schedule` presente (pode ser `{}`) conforme documentação do README.
- Para **`createAutomaticPaymentRequest`**, o payload é inferido do schema Zod (`CreateAutomaticPaymentRequest`): `recurringConfiguration` deve ter **apenas um** ramo (`automatic` **ou** `sweeping`); dentro de `sweeping.periodicLimits`, **apenas um** de `day` | `week` | `month` | `year`. Campos monetários/configuração vêm em grande parte como **string** (ex.: `amount`, `totalAllowedAmount`). Detalhe completo em **`reference.md`**.
- Para **`getPaymentRequest`**, usar `created.id` após `createPaymentRequest` (padrão do README §5); implementação em `src/controllers/payment.controller.ts` / `getPaymentRequestService` em `src/services/payment.service.ts`.
- Tipos exportados: **`PaymentRequestCreated`** (create), **`PaymentRequestData`** e **`PaymentRequestPaymentItem`** (get), **`CreateAutomaticPaymentRequest`** / **`AutomaticPaymentRequestCreated`** (pagamento automático) — ver README “Tipos principais” e `reference.md`.
- Erros: descrever `LinaPayError` e uso de `statusCode` quando aplicável.

## Progressive disclosure

- Para **assinaturas completas, unions e interfaces aninhadas**, abrir **`reference.md`** nesta pasta em vez de duplicar tudo no corpo deste skill (inclui § **Pagamento automático / recorrente** com `CreateAutomaticPaymentRequest` e ramos `automatic` / `sweeping`).
- Para **comportamento HTTP ou endpoints**, seguir `src/config/environment.ts` (`ENDPOINTS`) e serviços em `src/services/` (`automatic-payments.service.ts` usa hoje `PAYMENTS_REQUEST` como `payment.service` para o POST).

## Idioma

- Responder em **português** quando o usuário do projeto utilizar português (alinhado ao README e ao repositório).
