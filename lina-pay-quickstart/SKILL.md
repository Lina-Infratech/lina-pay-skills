---
name: lina-pay-quickstart
description: >-
  Primeira integração com o Lina Pay (Pix pelo Open Finance) chamando a API REST direto, em qualquer
  linguagem (Node, Java, Python, PHP, Go, C#…). Use quando o usuário pedir para integrar o Lina Pay,
  fazer o primeiro Pix, seguir o Quickstart, o "Kit 1 · Your first Pix through the API" ou o
  "Kit 2 · White label in a few minutes", criar consentimento, criar pagamento no portal white label,
  buscar conta pela chave Pix, tratar o redirectUri / paymentLinkId ou confirmar o status
  (CONSUMIDO / PAGO). Cobre token client_credentials, hosts de sandbox e produção, ordem das chamadas,
  regras de segurança e os erros mais comuns. Para código com o SDK @lina-openx/web-lina-pay-sdk,
  combine com as skills web-lina-pay-sdk, nextjs-consent ou nextjs-white-label.
language: pt-BR
tags:
- lina-pay
- quickstart
- open-finance
- pix
- api
---

# Lina Pay — Quickstart

Skill para levar um projeto do zero ao primeiro Pix pelo Lina Pay, chamando a API REST na ordem
certa. Vale para qualquer linguagem. Os passos seguem os kits do Quickstart da documentação.

## Fonte da verdade

Consulte nesta ordem e não invente endpoints, campos, hosts nem status que não estejam nelas:

1. **Os kits do Quickstart:**
   - [Start here](https://docs.linaopenx.com.br/docs/quickstart/overview): o que ter em mãos e qual caminho seguir.
   - [Kit 1 · Your first Pix through the API](https://docs.linaopenx.com.br/docs/quickstart/first-pix): jornada própria pela API.
   - [Kit 2 · White label in a few minutes](https://docs.linaopenx.com.br/docs/quickstart/white-label): portal white label.
2. **[llms.txt](https://docs.linaopenx.com.br/llms.txt):** índice da documentação com as regras que mais travam uma integração.
3. **[Especificação OpenAPI](https://docs.linaopenx.com.br/openapi/lina-pay-api.yaml):** contrato de cada endpoint da jornada pela API. O portal white label ainda não está nela: use as páginas de [Criar pagamento](https://docs.linaopenx.com.br/docs/initiation-portal-payments/create-payment) e [Consultar pedido](https://docs.linaopenx.com.br/docs/initiation-portal-payments/get-payment-request).

Se algo não estiver nessas fontes, pergunte ao usuário.

## Regras

- **Backend sempre.** Toda chamada à Lina roda no servidor. Nunca exponha `clientSecret` nem o token de acesso no navegador ou no app.
- **Credenciais em variáveis de ambiente:** `LINA_CLIENT_ID`, `LINA_CLIENT_SECRET`, `LINA_SUBTENANT_ID`, `LINA_BASE_URL`, `LINA_TOKEN_URL` e `LINA_REDIRECT_URI`. Adicione as variáveis ao arquivo de exemplo de env com valores vazios. Nunca escreva valores no código nem em commits.
- **`redirectUri` em domínio cadastrado.** O `LINA_REDIRECT_URI` precisa ser HTTPS, em um domínio cadastrado na Lina para o sub-tenant ([Adicionar um domínio](https://docs.linaopenx.com.br/docs/subtenants/add-domain)). Por isso o retorno não chega a um projeto que só roda em `localhost`: nesse caso, use um domínio já cadastrado e confirme o pagamento consultando o status pelo `id`.
- **Sandbox por padrão.** Pergunte antes de rodar qualquer coisa em produção: lá, um pagamento aprovado move dinheiro de verdade.
- **Plano antes do código.** Analise o projeto (linguagem, framework, onde fica o backend) e mostre o plano antes de escrever.

## Ambientes

| Ambiente | `LINA_TOKEN_URL` | `LINA_BASE_URL` |
| --- | --- | --- |
| Sandbox | `https://iam.hml.linaob.com.br/realms/ob-epp/protocol/openid-connect/token` | `https://embedded-payment-manager.hml.linaob.com.br` |
| Produção | `https://iam.linaob.com.br/realms/ob-epp/protocol/openid-connect/token` | `https://embedded-payment-manager.linaob.com.br` |

Produção usa os mesmos hosts sem o `.hml`. **Não existe** `*.prod.linaob.com.br`.

As credenciais são diferentes por ambiente. Por padrão, o cliente recebe só a de produção; a de sandbox precisa ser pedida à Lina.

## Qual caminho seguir

| | Portal white label (Kit 2) | Jornada própria pela API (Kit 1) |
| --- | --- | --- |
| Chamadas para um Pix | Criar o pagamento e consultar o status | Token, participantes, chave Pix, consentimento e status |
| Telas de banco e consentimento | Hospedadas pela Lina | O integrador constrói |
| JSR (Pix com biometria) | A Lina ativa no sub-tenant, sem mudar o código | Exige certificado, cadastro no diretório do Open Finance e passkey |

Recomende o **portal white label** quando o usuário não tiver um motivo claro para controlar cada tela.

## Token (passo 1 dos dois kits)

`POST {LINA_TOKEN_URL}` com `Content-Type: application/x-www-form-urlencoded` e
`grant_type=client_credentials`, `client_id`, `client_secret`. Use o `access_token` como
`Authorization: Bearer`. O token expira em poucos minutos (`expires_in`): guarde em cache e renove antes de
expirar ou ao receber `401`.

A numeração abaixo é a mesma das páginas dos kits.

## Kit 1 — jornada própria pela API

1. **Token:** veja acima.
2. **Participantes:** `GET /api/v1/open-integration/participants/registered` com o header `subTenantId`.
   O pagador escolhe o banco; guarde `OrganisationId` e o `AuthorisationServerId` do servidor de
   autorização escolhido. Um banco pode ter mais de um servidor (pessoa física e jurídica, por exemplo).
3. **Conta do recebedor:** `POST /api/v1/pix/details` com `{ "pixKey": "..." }`. O `data.account` traz
   nome, documento, ISPB, agência, conta e tipo de conta do recebedor.
4. **Consentimento:** `POST /api/v1/open-integration/consents` com `organisationId`,
   `authorisationServerId` e `payment` (`details`, `externalId`, `redirectUri`, `cpfCnpj` do pagador,
   `value` e `creditor`). O `creditor` usa os dados do passo 3 (`name`, `personType`, `cpfCnpj`,
   `accountNumber`, `accountIssuer`, `accountIspb`, `accountType`) **e precisa do `accountPixKey`**.
   A resposta traz `data.id` (o pedido de pagamento) e `data.redirectUrl` (o link do banco).
5. **Aprovação:** envie o pagador ao `redirectUrl`. O banco devolve para o `redirectUri` com
   `?paymentLinkId=<id>`, o mesmo `id` do passo 4.
6. **Status:** `GET /api/v1/payments/requests/{id}`. Veja a tabela de status abaixo.

## Kit 2 — portal white label

1. **Token:** veja acima.
2. **Pagamento:** `POST /api/v1/payments` com `redirectUri`, `value`, `details`, `externalId`, `cpfCnpj`
   de quem autoriza e `creditor` (`name`, `personType`, `cpfCnpj`, `accountNumber`, `accountIssuer`,
   `accountIspb`, `accountType`). Em pagamento de empresa, envie o CPF do representante em `cpfCnpj` e o
   CNPJ em `businessCnpj`. A resposta (`201`) traz `data.id` e `data.redirectUrl` do portal.
   Aqui o `accountPixKey` é **opcional**, ao contrário do consentimento do Kit 1. Se os dados do
   `creditor` vieram de uma busca pela chave Pix, pode enviar a mesma chave em `accountPixKey`.
3. **Portal:** redirecione o navegador do pagador para o `redirectUrl`. Escolha do banco, consentimento e
   JSR ficam com a Lina: não construa essas telas.
4. **Retorno:** o portal devolve para o `redirectUri` com `?paymentLinkId=<id>`, o mesmo `id` do passo 2.
   Trate parâmetro ausente, retorno duplicado e pagador que fecha a aba.
5. **Status:** `GET /api/v1/payments/requests/{id}`.

Se o usuário só tiver a chave Pix do recebedor, use o passo 3 do Kit 1 (`POST /api/v1/pix/details`) para
obter os dados da conta.

## Status do pedido

| Momento | Pedido (`data.status`) | Pagamento (`data.payments[].status`) |
| --- | --- | --- |
| Antes da aprovação | `REDIRECIONADO` | `PENDENTE` |
| Depois da aprovação | `CONSUMIDO` | `PAGO` |

Se o pagamento ainda estiver `PENDENTE` logo após a aprovação, espere alguns segundos e consulte de novo.
Para não depender de consulta, configure [webhooks](https://docs.linaopenx.com.br/docs/lina-pay/webhooks).

## Erros mais comuns

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| `unauthorized_client` no token | `clientSecret` do outro ambiente | Usar a credencial do ambiente certo |
| `401` nas chamadas | Token expirado | Pedir outro token |
| Consentimento recusado por causa do recebedor | Falta `accountPixKey` no `creditor` | Incluir a chave Pix usada na busca |
| Chave de telefone não encontrada | Falta o código do país | Usar `+55` + DDD + número |
| Recusa por causa do `redirectUri` | Domínio não cadastrado | [Cadastrar o domínio](https://docs.linaopenx.com.br/docs/subtenants/add-domain) do sub-tenant |
| `201` em vez de `200` | Normal nos `POST` | Tratar `201` como sucesso |
| Link do banco quebrado | `&` virou `&amp;` ao copiar do terminal | Trocar `&amp;` por `&` |
| Erro de DNS só em produção | Host com `.prod` | Usar os hosts sem `.hml` |

O link de autorização do banco expira rápido: o pagador deve abrir assim que for gerado.

## Quando usar as outras skills

- **`web-lina-pay-sdk`:** o projeto usa (ou pode usar) o pacote `@lina-openx/web-lina-pay-sdk` em JavaScript/TypeScript.
- **`nextjs-consent`:** checkout em Next.js na jornada de consentimento (Kit 1 com o SDK).
- **`nextjs-white-label`:** checkout em Next.js no portal white label (Kit 2 com o SDK).
- **`react-native-lina-pay-sdk`:** app React Native com o SDK nativo.

Esta skill continua valendo junto com elas: as regras, os ambientes, os status e os erros comuns são os mesmos.

## Ao terminar

Liste para o usuário os arquivos alterados, as variáveis de ambiente que ele precisa configurar e como
fazer um pagamento de teste no sandbox. Para testar sem código, aponte para a
[collection do Postman](https://docs.linaopenx.com.br/docs/lina-pay/openapi-and-postman) e a pasta
"Primeiro Pix".
