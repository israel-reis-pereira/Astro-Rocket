# Fluxo de E-mail — Cloudflare Email Routing + Gmail ("Enviar como")

**Domínio:** `israelreispereira.com.br`  
**Objetivo:** Receber e responder e-mails usando `contato@israelreispereira.com.br` sem expor o endereço pessoal ao público.

---

## Resumo do Fluxo (Duas Metades Independentes)

O fluxo funciona com **dois sistemas independentes em sequência**:

### 1. Entrada (Recebimento e Encaminhamento — 100% Cloudflare)
```
Visitante → contato@israelreispereira.com.br
     ↓  (MX = *.mx.cloudflare.net)
Cloudflare Email Routing recebe
     ↓  (regra de roteamento)
Encaminha para a caixa pessoal no Gmail
```
- O **Cloudflare Email Routing** atua exclusivamente na **entrada (inbound)**.
- Conforme a documentação oficial da Cloudflare, ele não fornece servidor SMTP de saída e não suporta enviar nem responder e-mails pelo domínio.

### 2. Saída (Resposta — 100% Google / Gmail)
```
Você clica em "Responder" no Gmail
     ↓
Gmail "Enviar como" contato@israelreispereira.com.br
     ↓  (servidores SMTP do Google: smtp.gmail.com)
Google envia a resposta ao destinatário
```
- O recurso **"Enviar como" (Send mail as)** no modo padrão *"Enviar pelo Gmail"* utiliza os servidores SMTP do Google (`smtp.gmail.com`), sem participação da Cloudflare.

---

## Detalhes Técnicos (SPF, DKIM e DMARC)

Quando o Gmail envia uma resposta como `contato@israelreispereira.com.br`:

| Item | Valor real | Domínio |
|---|---|---|
| `From` (cabeçalho visível) | `contato@israelreispereira.com.br` | `israelreispereira.com.br` |
| `Return-Path` (envelope) | Endereço da conta Gmail | `gmail.com` |
| Servidor de envio | `smtp.gmail.com` | Google |
| Assinatura DKIM | Chave do Google | `gmail.com` |

### Consequência para DNS e DMARC
- **SPF:** Passa (desde que o registro TXT inclua `include:_spf.google.com` junto de `include:_spf.mx.cloudflare.net`), mas o domínio validado no envelope é `gmail.com`.
- **DKIM:** Passa (assinado pelo Google), mas com domínio `gmail.com`.
- **DMARC:** Falha no alinhamento entre `From` (`israelreispereira.com.br`) e SPF/DKIM (`gmail.com`).
- **Decisão obrigatória:** Manter o DMARC em `p=none` enquanto utilizar esse fluxo pelo Gmail gratuito; não escalar para `quarantine` ou `reject`, pois isso bloquearia as respostas enviadas pelo Gmail.

---

## Histórico e Configurações Aplicadas na Cloudflare (Consolidado)

- **Causa raiz inicial resolvida:** registros MX antigos apontavam para hostnames com proxy laranja (Cloudflare não faz proxy de tráfego SMTP na porta 25), causando timeout no Gmail. Resolvido ao ativar o **Cloudflare Email Routing** (registros MX dedicados com DNS only).
- **Registro TXT SPF aplicado:**
  `v=spf1 include:_spf.mx.cloudflare.net include:_spf.google.com -all`
- **SSL/TLS e Segurança de Borda:** modo **Full (Strict)**, **Always Use HTTPS**, **HSTS** ativado com `Max Age` de 6 meses (`15552000` segundos), `includeSubDomains` ativado e `X-Content-Type-Options: nosniff`.
- **Redirecionamento `www` → raiz:** registro `CNAME` (`www` → `@` com proxy laranja) + regra em *Redirect Rules* (301 permanente preservando `${http.request.uri.path}`).
- **Próximos passos futuros na Cloudflare:** após ~2 meses de estabilidade, elevar o HSTS para 12 meses e ativar **DNSSEC** registrando a chave DS no registrador do domínio.

