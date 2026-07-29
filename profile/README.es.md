[English](README.md) · **Español** · [Português](README.pt.md)

<div align="center">

<img src="https://raw.githubusercontent.com/nexo-tools/.github/main/profile/nexo.svg" width="72" alt="Nexo">

# Nexo

**Una familia de herramientas web pequeñas, open source y self-hostables que comparten una identidad, una cuenta opcional y un mismo estándar de ingeniería.**

Cada herramienta funciona de forma independiente — el ecosistema es opt-in.

[nexotools.alvarocdev.com](https://nexotools.alvarocdev.com) · hecho por [alvarocdev.com](https://alvarocdev.com)

</div>

---

## Las herramientas

| Herramienta | Qué es | En vivo | Repo |
| --- | --- | --- | --- |
| **Nexo Tools** | El hub — descubrí las herramientas y administralas desde una cuenta | [nexotools.alvarocdev.com](https://nexotools.alvarocdev.com) | [nexo-tools](https://github.com/nexo-tools/nexo-tools) |
| **Nexo ID** | Una cuenta para todas — proveedor OAuth 2.0 / OIDC (PKCE, id_token, JWKS) | [nexoid.alvarocdev.com](https://nexoid.alvarocdev.com) | [nexo-id](https://github.com/nexo-tools/nexo-id) |
| **Nexo Links** | Link-in-bio que hospedás vos (alternativa a Linktree), métricas sin cookies | [nexolinks.alvarocdev.com](https://nexolinks.alvarocdev.com) | [nexo-links](https://github.com/nexo-tools/nexo-links) |
| **Nexo Agenda** | Reservas para negocios de servicios (alternativa a AgendaPro / Fresha) | [nexoagenda.alvarocdev.com](https://nexoagenda.alvarocdev.com) | [nexo-agenda](https://github.com/nexo-tools/nexo-agenda) |
| **Nexo Short** | Acortador de URLs self-hosted con stats privadas y sin cookies | [nexoshort.alvarocdev.com](https://nexoshort.alvarocdev.com) | [nexo-short](https://github.com/nexo-tools/nexo-short) |
| **Nexo Events** | Entradas, pases y check-in con QR | [nexoevents.alvarocdev.com](https://nexoevents.alvarocdev.com) | [nexo-events](https://github.com/nexo-tools/nexo-events) |

## Cómo se relacionan

- **Una identidad.** Todas comparten un design system (`nexo-brand`): paleta de tokens violeta (claro + oscuro, WCAG AA), una familia de isotipos y un chrome compartido (header, app-switcher, footer). El color primario se cambia editando un solo archivo.
- **Una cuenta opcional.** **Nexo ID** es el proveedor OpenID Connect del ecosistema. Cualquier herramienta puede ofrecer "iniciar sesión con Nexo ID" (código de autorización + PKCE, id_token verificado contra JWKS, nonce, logout central) — pero cada una también funciona con sus propias cuentas. El SSO es env-gated, apagado por default.
- **Un mismo estándar.** Todas traen las mismas garantías: tres idiomas (es/en/pt), centro de ayuda, claro + oscuro, mobile-first, analítica opcional sin cookies (sin cookies, sin terceros, respeta Do Not Track), headers/CSP estrictos y un gate de CI (Pint + análisis estático + sync de i18n + tests).

## Stack

Laravel 13 · PHP 8.3+ · Blade + Alpine.js · Tailwind CSS · Pest · MySQL (SQLite en tests). Nexo ID suma Laravel Passport + un bridge OIDC. El hub y el sitio de marca no hacen ningún request externo (fuentes de sistema, SVG inline, sin CDNs).

## Self-hosting

Cada repo es MIT y self-hosteable en shared hosting barato. Cada repo trae un `DEPLOYMENT.md` con los pasos reales y la referencia de entorno; el README es el recorrido. Multi-instancia: corré la tuya, apuntala a tu dominio, tus datos son tuyos.

## Quién

Hecho por **[Alvaro](https://alvarocdev.com)** — el sitio es la cara técnica del ecosistema (cómo y por qué se construyó cada herramienta). Cada commit es co-autoreado con Claude; asistido por IA, con dueño humano.
