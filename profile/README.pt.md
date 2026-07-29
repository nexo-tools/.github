[English](README.md) · [Español](README.es.md) · **Português**

<div align="center">

<img src="https://raw.githubusercontent.com/nexo-tools/.github/main/profile/nexo.svg" width="72" alt="Nexo">

# Nexo

**Uma família de ferramentas web pequenas, open source e self-hostable que compartilham uma identidade, uma conta opcional e um mesmo padrão de engenharia.**

Cada ferramenta funciona de forma independente — o ecossistema é opt-in.

[nexotools.alvarocdev.com](https://nexotools.alvarocdev.com) · feito por [alvarocdev.com](https://alvarocdev.com)

</div>

---

## As ferramentas

| Ferramenta | O que é | No ar | Repo |
| --- | --- | --- | --- |
| **Nexo Tools** | O hub — descubra as ferramentas e gerencie-as a partir de uma conta | [nexotools.alvarocdev.com](https://nexotools.alvarocdev.com) | [nexo-tools](https://github.com/nexo-tools/nexo-tools) |
| **Nexo ID** | Uma conta para todas — provedor OAuth 2.0 / OIDC (PKCE, id_token, JWKS) | [nexoid.alvarocdev.com](https://nexoid.alvarocdev.com) | [nexo-id](https://github.com/nexo-tools/nexo-id) |
| **Nexo Links** | Link-in-bio que você mesmo hospeda (alternativa ao Linktree), analytics sem cookies | [nexolinks.alvarocdev.com](https://nexolinks.alvarocdev.com) | [nexo-links](https://github.com/nexo-tools/nexo-links) |
| **Nexo Agenda** | Agendamentos para negócios de serviços (alternativa a AgendaPro / Fresha) | [nexoagenda.alvarocdev.com](https://nexoagenda.alvarocdev.com) | [nexo-agenda](https://github.com/nexo-tools/nexo-agenda) |
| **Nexo Short** | Encurtador de URLs self-hosted com stats privadas e sem cookies | [nexoshort.alvarocdev.com](https://nexoshort.alvarocdev.com) | [nexo-short](https://github.com/nexo-tools/nexo-short) |
| **Nexo Events** | Ingressos, passes e check-in por QR | [nexoevents.alvarocdev.com](https://nexoevents.alvarocdev.com) | [nexo-events](https://github.com/nexo-tools/nexo-events) |

## Como se relacionam

- **Uma identidade.** Todas compartilham um design system (`nexo-brand`): paleta de tokens violeta (claro + escuro, WCAG AA), uma família de isotipos e um chrome compartilhado (header, app-switcher, footer). A cor primária se troca editando um único arquivo.
- **Uma conta opcional.** **Nexo ID** é o provedor OpenID Connect do ecossistema. Qualquer ferramenta pode oferecer "entrar com Nexo ID" (authorization code + PKCE, id_token verificado contra JWKS, nonce, logout central) — mas cada uma também funciona com suas próprias contas. O SSO é env-gated, desligado por padrão.
- **Um mesmo padrão.** Todas trazem as mesmas garantias: três idiomas (es/en/pt), central de ajuda, claro + escuro, mobile-first, analytics opcional sem cookies (sem cookies, sem terceiros, respeita o Do Not Track), headers/CSP estritos e um gate de CI (Pint + análise estática + sync de i18n + testes).

## Stack

Laravel 13 · PHP 8.3+ · Blade + Alpine.js · Tailwind CSS · Pest · MySQL (SQLite nos testes). O Nexo ID adiciona Laravel Passport + uma bridge OIDC. O hub e o site de marca não fazem nenhuma requisição externa (fontes de sistema, SVG inline, sem CDNs).

## Self-hosting

Cada repo é MIT e self-hostable em shared hosting barato. Cada repo traz um `DEPLOYMENT.md` com os passos reais e a referência de ambiente; o README é o passeio. Multi-instância: rode a sua, aponte para o seu domínio, seus dados são seus.

## Quem

Feito por **[Alvaro](https://alvarocdev.com)** — o site é a cara técnica do ecossistema (como e por que cada ferramenta foi construída). Cada commit é co-autorado com Claude; assistido por IA, com dono humano.
