# Radar Fluxen — especificação técnica (v1)

> Coloque este arquivo em `docs/radar/SPEC.md` no repositório da landing. Todos os prompts de bloco leem este arquivo. Quando uma decisão mudar, mude aqui primeiro.

## 1. O que é

Diagnóstico gratuito no site da Fluxen Labs. O visitante responde perguntas sobre a empresa e recebe na hora uma prévia das oportunidades de automação. Os leads com perfil (faixas A e B) podem agendar uma conversa de 60 min pelo Cal.com embutido na página, que cria o evento no Google Calendar do Marcelo.

- O nome público é **Radar Fluxen**. Não usar "Diagnóstico Fluxen" (é o produto pago).
- Em textos para o visitante, evitar "processo" como chamada; usar "automatizar", "reduzir custo", "tempo".
- Sem IA generativa na v1. A prévia sai de regras fixas e textos escritos à mão.

## 2. Stack e convenções

- Next.js (landing existente, hospedada na Vercel). Seguir o router, a estrutura de pastas, o gerenciador de pacotes e o estilo que o projeto já usa.
- TypeScript. Validação de entrada com `zod`.
- Testes unitários com o runner que o projeto já tiver; se não houver, `vitest`.
- Fuso: `America/Sao_Paulo` em todo cálculo de horário (sem horário de verão desde 2019).
- Segredos só em variáveis de ambiente (`.env.local` em dev, Vercel em produção). Nunca imprimir token, chave ou refresh token em log, console ou resposta de API.
- Código do Radar isolado em `lib/radar/` (lógica) e `app/radar/` ou equivalente (páginas), sem espalhar pela landing.

## 3. Jornada

1. **Etapa comum** (5 perguntas E1–E5). Calcula a faixa do lead.
2. **Escolha de caminho**
   - **A (principal):** 14 perguntas dos 3 pilares, depois contato + consentimento, depois página de resultado.
   - **B:** contato + consentimento, depois direto para a agenda.
3. **Agenda:** aparece só para as faixas A e B. Faixa C vê o link do WhatsApp `https://wa.me/5547991791018`.
4. Todo envio grava uma linha na planilha e manda alerta por e-mail ao Marcelo.

## 4. Perguntas

| ID | Bloco | Pergunta | Opções (valor interno) |
| --- | --- | --- | --- |
| E1 | Empresa | Qual o ramo da empresa? | lista de segmentos (definir) + `outro` |
| E2 | Empresa | O que mais gera receita hoje (seu carro-chefe)? | texto curto, máx. 120 caracteres |
| E3 | Empresa | Quantas pessoas trabalham na empresa? | `1-5`, `6-20`, `21-50`, `51-200`, `200+` |
| E4 | Empresa | Qual seu papel? | `socio`, `diretor`, `gestor`, `outro` |
| E5 | Empresa | Faturamento anual aproximado | `ate-360k`, `360k-4.8m`, `4.8m-10m`, `10m-30m`, `30m+`, `nao-informar` |
| F1 | Financeiro | Como vocês controlam contas a pagar e a receber? | `erp`(0), `planilha`(2), `contador`(2), `sem-controle`(3) |
| F2 | Financeiro | A conciliação bancária é feita como? | `automatica`(0), `manual-semanal`(3), `manual-mensal`(2), `nao-feita`(3) |
| F3 | Financeiro | Notas, boletos e cobranças são emitidos como? | `automatico`(0), `manual`(3), `misto`(2) |
| F4 | Financeiro | Você sabe a margem de cada produto ou serviço? | `sim`(0), `ideia`(1), `nao`(2) |
| O1 | Operação | Por onde chegam pedidos e demandas? | `sistema`(0), `email`(2), `whatsapp`(2), `misturado`(3) |
| O2 | Operação | A mesma informação é digitada em mais de um lugar? | `nunca`(0), `as-vezes`(2), `todo-dia`(3) |
| O3 | Operação | Se uma pessoa-chave sair de férias, a operação… | `normal`(0), `atrasa`(2), `para`(3) |
| O4 | Operação | Horas por semana da equipe em tarefas repetitivas | `<5`(0), `5-15`(1), `15-40`(2), `40+`(3) |
| O5 | Operação | Seus sistemas trocam dados entre si? | `sim`(0), `parte`(1), `exporta-importa`(3), `sem-sistema`(2) |
| V1 | Vendas | Onde ficam contatos e oportunidades de venda? | `crm`(0), `planilha`(2), `whatsapp-memoria`(3) |
| V2 | Vendas | Em quanto tempo um novo contato recebe resposta? | `minutos`(0), `horas`(1), `dia-seguinte`(3) |
| V3 | Vendas | O follow-up de propostas é feito como? | `automatico`(0), `lembrete`(1), `quando-lembra`(3) |
| V4 | Vendas | Orçamentos e propostas são montados como? | `sistema`(0), `modelo`(1), `do-zero`(3) |
| X1 | Fechamento | Se pudesse tirar uma tarefa da rotina amanhã, qual seria? | texto curto opcional, máx. 280 caracteres |

Contato: nome, empresa, WhatsApp (formato BR), e-mail, consentimento LGPD (checkbox não marcado, obrigatório).

Os pontos entre parênteses são o **potencial de automação** (0 a 3) e são o ponto de partida; o Marcelo ajusta no arquivo de configuração.

## 5. Pontuação e resultado

- **Barra por pilar (0–100):** soma dos pontos do pilar ÷ máximo possível do pilar × 100, arredondado.
- **Cartões de oportunidade:** cada resposta com 2 ou 3 pontos aciona um cartão (`titulo`, `texto` de até 2 linhas). Mostrar os 3 de maior pontuação; desempate pela ordem do questionário.
- **Aviso "organizar antes de automatizar":** aparece se `F1 = sem-controle` ou `F4 = nao`.
- **Horas por mês:** faixa de O4 × 4,3, exibida como "cerca de X a Y horas por mês, pelo que você informou". `<5` → "até 21 h"; `40+` → "mais de 172 h". Nunca exibir valores em reais.
- **Lead score (interno, nunca exibido):**
  - **A:** (E5 ∈ {`4.8m-10m`,`10m-30m`,`30m+`} **ou** E3 ∈ {`21-50`,`51-200`,`200+`}) **e** E4 ∈ {`socio`,`diretor`}
  - **C:** E5 = `ate-360k` **e** E3 = `1-5`
  - **B:** todo o resto (inclui `nao-informar`)
- No caminho B (sem pilares), não há barras nem cartões; só a faixa.
- O servidor sempre recalcula pontos e faixa; o valor vindo do navegador é ignorado.

## 6. Agenda (Cal.com)

Decidido em 13/10/2026: a agenda é o **Cal.com** (plano gratuito), embutido no site. A agenda nativa com a API do Google Calendar foi descartada (custo de 8 a 11 h a mais).

### Configuração no Cal.com (manual, Bloco 3)

- Google Calendar do Marcelo conectado ao Cal.com, com local **Google Meet**. O Cal.com cria o evento no calendário do Marcelo e manda o convite ao lead.
- Tipo de evento `conversa-radar`: 60 min, **dias e horários fixos** num horário de disponibilidade próprio (ex.: terça e quinta, 10h, 14h e 16h — AJUSTAR), aviso mínimo de 24 h, até 14 dias à frente, intervalo de 30 min entre eventos, limite de 2 por dia se o plano permitir.
- Evento **oculto** no perfil público, para ser agendado só pelo site.
- **Sem "requer confirmação"**: o lead sai com horário garantido, e a confirmação pelo WhatsApp é um lembrete do Marcelo, não uma aprovação.

### Embed no site

- Pacote oficial de embed do Cal.com para React (`@calcom/embed-react`), modo inline.
- Config do embed: `name`, `email` (pré-preenchidos do formulário) e `"metadata[radarId]": radarId`.
- Pela documentação do Cal.com, o valor de `metadata[radarId]` chega no webhook em `payload.metadata.radarId`.

### Webhook

- Rota `POST /api/radar/cal-webhook`, cadastrada no tipo de evento `conversa-radar` para `BOOKING_CREATED`, `BOOKING_RESCHEDULED` e `BOOKING_CANCELLED`.
- Verificação obrigatória: HMAC SHA-256 do corpo bruto com `CAL_WEBHOOK_SECRET`, comparado ao cabeçalho `x-cal-signature-256`. Assinatura inválida → 401, sem processar.
- `BOOKING_CREATED` → nova linha em `agendamentos` com `confirmacao = pendente`.
- `BOOKING_RESCHEDULED` → atualiza `inicio` e `fim` e volta `confirmacao` para `pendente`.
- `BOOKING_CANCELLED` → `confirmacao = cancelado`.
- Agendamento sem `radarId` (alguém usou o link direto) → grava com `radarId = sem-radar`.
- Processamento idempotente pelo `uid` do agendamento (o Cal.com pode reenviar).

### Pendente de confirmação no Bloco 3

A página de preços do Cal.com não deixa claro se embed e webhooks estão no plano gratuito. O Bloco 3 começa testando os dois. Se não estiverem, o plano B é abrir o link do Cal.com em nova aba com `name`, `email` e `metadata` na URL e registrar o agendamento à mão.

## 7. Armazenamento (Google Sheets)

Planilha `Radar Fluxen` (ID em `RADAR_SHEET_ID`), acessada por uma **conta de serviço** do Google Cloud com permissão de editor só nessa planilha. Duas abas:

**`envios`** — uma linha por envio
`radarId | criadoEm | caminho | faixa | nome | empresa | email | whatsapp | E1 | E2 | E3 | E4 | E5 | F1 | F2 | F3 | F4 | O1 | O2 | O3 | O4 | O5 | V1 | V2 | V3 | V4 | X1 | pFinanceiro | pOperacao | pVendas | utm_source | utm_medium | utm_campaign | utm_content | gclid | fbclid | fbp | fbc | consentimentoEm`

**`agendamentos`** — uma linha por agendamento
`calUid | radarId | criadoEm | atualizadoEm | inicio | fim | nome | email | empresa | faixa | meetLink | confirmacao`

`empresa` e `faixa` vêm da linha de `envios` com o mesmo `radarId`. A coluna `confirmacao` nasce `pendente`; o Marcelo muda para `confirmado` à mão depois de falar com o lead pelo WhatsApp.

## 8. Segurança e abuso

- Cloudflare Turnstile no envio do formulário, validado no servidor.
- Campo honeypot oculto; preenchido → descartar em silêncio.
- Limite simples por IP no `POST /api/radar/submit` (ex.: 5 por hora).
- O embed do Cal.com só é renderizado para as faixas A e B. O link direto do Cal.com continua acessível a quem o tiver; esses casos aparecem como `sem-radar`.
- Webhook do Cal.com sempre com assinatura verificada.
- Link do resultado com token HMAC (`/radar/resultado/{radarId}?t=...`), para não ser enumerável.

## 9. Variáveis de ambiente

| Nome | Uso |
| --- | --- |
| `GOOGLE_SA_KEY_B64` | chave JSON da conta de serviço, em base64 |
| `RADAR_SHEET_ID` | planilha |
| `RADAR_SIGNING_SECRET` | HMAC do link do resultado |
| `NEXT_PUBLIC_CAL_LINK` | ex.: `usuario/conversa-radar` |
| `CAL_WEBHOOK_SECRET` | verificação do webhook |
| `RESEND_API_KEY` | e-mails |
| `RADAR_ALERT_EMAIL` | destino dos alertas |
| `RADAR_FROM_EMAIL` | remetente verificado no Resend |
| `TURNSTILE_SECRET_KEY` | validação no servidor |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | widget no navegador |
| `NEXT_PUBLIC_META_PIXEL_ID`, `META_CAPI_TOKEN`, `NEXT_PUBLIC_GA_ID` | tracking (bloco 7) |

## 10. Blocos

| Bloco | Entrega | Horas |
| --- | --- | --- |
| 0 | Conta de serviço Google + planilha + segredos | 1–2 |
| 1 | Configuração das perguntas + motor de pontuação + testes | 4–6 |
| 2 | Cliente do Google Sheets + smoke test | 2–3 |
| 3 | Cal.com configurado + webhook | 2–3 |
| 4 | API de envio, planilha, e-mails, anti-abuso | 3–5 |
| 5 | Formulário em etapas | 6–8 |
| 6 | Página de resultado + embed do Cal.com | 3–5 |
| 7 | Tracking + LGPD | 2–3 |
| 8 | Teste com 3 a 5 pessoas reais (sem prompt) | 2–3 |

Total: 25–38 h. Um bloco só começa depois que o anterior passou no seu critério.
