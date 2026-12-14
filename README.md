## Hey, I'm Moyses

Full stack dev from Curitiba, Brazil. I mostly write TypeScript: Next.js and React on the front, Node.js and Postgres on the back.

I spent the last two years on production systems at an ed-tech company (Node.js/TypeScript and some PHP/Laravel), and nights and weekends building my own SaaS products under **DaBi Tech**. Both are live, and you can log in and click around (links below).

I'm currently **looking for a remote role**, full-time or contractor. Happy to overlap with US hours.

<p>
  <img src="https://skillicons.dev/icons?i=ts,nextjs,react,nodejs,nestjs,postgres,prisma,tailwind,docker,githubactions,vercel,laravel" />
</p>

---

### DaBi Price
**Pricing for small businesses.** A lot of small business owners set their prices by gut feeling. DaBi Price helps them work out the real cost of a product (materials, time, fees, marketplace cuts) and what to charge for it. It started with 3D printing and now covers confectionery, resale and marketplaces.

<img src="./assets/dabi-price.jpg" width="700" alt="DaBi Price pricing calculator" />

Some things I'm happy with:
- Recurring billing with Mercado Pago, with webhooks that don't break when two arrive at the same time
- 62 unit test suites and 9 integration suites that run against a real Postgres
- Every PR goes through lint, typecheck, tests and build before merging
- I write down architecture decisions as ADRs, so future me knows why things are the way they are

[Website](https://price.dabitech.com.br) · [Try the demo](https://price.dabitech.com.br/login) · [How it's built](https://github.com/moysesemanuel/dabi-price-showcase)

### Emanor
**Online booking for barbershops, salons and studios.** Each business gets its own subdomain, its own data and its own booking page.

<img src="./assets/emanor-admin.jpg" width="700" alt="Emanor admin dashboard" />

- Serializable transactions, so two clients can't grab the same time slot
- Recurring billing, a loyalty program, and reminders by Web Push, Telegram and WhatsApp
- Playwright E2E tests against a real Postgres in CI

[Website](https://emanor.dabitech.com.br) · [Try the demo](https://demonstracao.dabitech.com.br/admin) · [How it's built](https://github.com/moysesemanuel/dabi-agendai-showcase)

**Demo logins** (the UI is in Portuguese):

| Product | E-mail | Password | Notes |
|---|---|---|---|
| DaBi Price | `demo@dabitech.com.br` | `DabiDemo#2026` | Shared account. You can price products and save calculations; billing is locked |
| Emanor | `demo@dabitech.com.br` | `Recrutador@2026` | Read-only, with sample data |

The code of both products is private since they're commercial. The showcase repos explain the architecture and the main technical decisions.

### Smaller projects
- **[DaBiSync](https://github.com/moysesemanuel/dabisync-api)**: syncs user identities between educational platforms. NestJS + Prisma API with sync logs and manual reprocessing, and a [Next.js dashboard](https://github.com/moysesemanuel/dabisync-web) to keep an eye on it.
- **[Login System](https://github.com/moysesemanuel/login_system)**: one login shared by several apps. Express, Prisma, Zod and transactional e-mail.

---

### How I work
I plan features as short specs before writing code, and I use Claude Code a lot to build them. I still review and test everything it writes, because I'm the one who gets the call when it breaks.

Most of my professional work lived in private repos, so the commit graph only shows part of it.

**Contact:** [LinkedIn](https://www.linkedin.com/in/moysesemanuel/) · mecs.cwb@gmail.com

<details>
<summary>Em português</summary>

<br>

Sou dev full stack em Curitiba e trabalho principalmente com TypeScript: Next.js e React no front, Node.js e Postgres no back. Passei os últimos dois anos em sistemas de produção numa empresa de educação (Node.js/TypeScript e um pouco de PHP/Laravel) e, nas horas vagas, construí meus próprios SaaS na **DaBi Tech**: o [DaBi Price](https://price.dabitech.com.br), de precificação para pequenos negócios, e o [Emanor](https://emanor.dabitech.com.br), de agendamento online. Os dois estão no ar e têm demo (logins na tabela acima).

Estou procurando uma vaga remota (CLT, PJ ou contractor). Me chama no [LinkedIn](https://www.linkedin.com/in/moysesemanuel/) ou em mecs.cwb@gmail.com.

</details>
