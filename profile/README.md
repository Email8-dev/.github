# Email8 - Email Platform

**Autonomous, Quantum-Safe, Ultra-Low-Latency Email Delivery.**

**Built on [Sentin8](https://sentin8.dev), which is [OpenID Certified](https://sentin8.dev/certification)** - the platform underneath this vertical is certified by the OpenID Foundation.

Email8 is the email vertical of the Sentin8 platform - a complete mail infrastructure: SMTP/IMAP/POP3/SIEVE protocols, message storage, access control, and webmail. Every new Sentin8:Auth user with an email address automatically gets a mail account with INBOX/Trash/Junk/Drafts/Sent/Archive mailboxes provisioned within seconds of sign-up.

## Infrastructure independence

**Sentin8** and Email8 redefine infrastructure independence by delivering
massive scale directly onto bare-metal, private cloud, and all major
public cloud environments - including **AWS, GCP, and Azure**. Engineered
to bypass the complexity and overhead of Kubernetes or heavy service
meshes, Sentin8 features native auto-scaling and self-healing capabilities
built directly into its core with **minimal to no external dependencies**.
It is purpose-built for ultra-low latency and maximum efficiency, proven
in testing to power real-time services with a blistering throughput of
5,000,000 transactions per second (TPS). With Sentin8, you get
cloud-native resilience and elite performance, stripped of the operational
tax.

Architected for ultimate versatility, Sentin8 is being designed and tested
to power infrastructure across the entire business spectrum, from
**Tier 1 global enterprises to fast-growing startups**. Whether you are
managing massive legacy workloads at the highest enterprise scale or
launching a lean, high-velocity application from a garage, Sentin8
provides the exact same battle-tested reliability and performance to
match your operational needs.

> **A note on our history.** If you found your way here looking for
> **PRIME** - `authPrime`, `exchangePRIME`, and family - you're in the
> right place. Those projects are this one: our open-source
> work is now rebranded to **Sentin8** (this vertical is **Email8**) to
> avoid confusion with other brand names and products. At the same
> time we left our self-hosted **Apache SVN** behind and moved
> everything to GitHub. The lineage goes back further than you might
> expect - here's a fun LinkedIn read from 2017, when the platform was
> still called PRIME and still lived on SVN:
> [Advanced Hybrid Securities Exchange](https://www.linkedin.com/pulse/advanced-hybrid-securities-exchange-hamid-jahanzad/).

## Services

| Service | Domain | What it does |
|---|---|---|
| **[Email8:Gate](https://github.com/Email8-dev/email8-gate)** | Protocol Gateway | SMTP (ports 25/587/465), IMAP (143/993), POP3 (110/995), SIEVE (4190) - protocol termination, proxy to MTA/access |
| **[Email8:MTA](https://github.com/Email8-dev/email8-mta)** | Mail Transfer Agent | Inbound/outbound mail routing, DNS lookups, delivery, bounce handling |
| **[Email8:Store](https://github.com/Email8-dev/email8-store)** | Message Storage | Email message storage, indexing, retrieval, search |
| **[Email8:Access](https://github.com/Email8-dev/email8-access)** | IMAP/POP3 Access Service | IMAP/POP3 protocol handlers, mailbox management, message access control |

## Flutter Apps

| Repository | Description |
|---|---|
| [`email8-webmail`](https://github.com/Email8-dev/email8-webmail) | Web-based email client |
| [`email8-access`](https://github.com/Email8-dev/email8-access) | API access layer for mobile/third-party clients |
| `email8-admin` | Vertical admin console (SDUI) |

## SDK & Tooling

| Repository | Contents |
|---|---|
| [`email8-sdk`](https://github.com/Email8-dev/email8-sdk) | The `email8` facade crate: typed clients and wire contracts for every email8 service |
| [`email8-site`](https://github.com/Email8-dev/email8-site) | The public website at [email8.dev](https://email8.dev) |

## Platform Dependencies

Email8 depends on these Sentin8 platform services for cross-cutting concerns:

| Platform Service | What Email8 gets from it | Dependency direction |
|---|---|---|
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | User identity, sign-in, automatic mailbox provisioning | email8 → Auth (user provisioning via `sentin8:auth:user:created`) |
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | Proxy, delegation gateway, client session custody | email8 ← BFF (user tokens proxied to services) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Durable event transport, producer outbox relay, consumer DLQ, SSE push | email8 → Bus (produce + consume domain events) |
| **[Sentin8:Cron](https://github.com/Sentin8/sentin8-cron)** | Recurring job scheduling (cleanup, retention policies) | email8 → Cron (schedule registration) |
| **[Sentin8:Func](https://github.com/Sentin8/sentin8-func)** | Tenant-authored executable hooks (mail filters, processing rules) | email8 ← Func (proxy-back handlers for hooks) |
| **[Sentin8:Storage](https://github.com/Sentin8/sentin8-storage)** | Object/file storage (attachments, message bodies) | email8 → Storage (document PUT/GET) |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Business metrics aggregation and telemetry | email8 → Stat (event ingestion) |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Organization/environment lifecycle, service enablement | email8 → Sys (env-init events) |

## Key Invariants

- **Automatic provisioning** - every new Sentin8:Auth user with an email address automatically gets a mail account: the `sentin8:auth:user:created` event provisions a principal + INBOX/Trash/Junk/Drafts/Sent/Archive mailboxes within seconds of sign-up
- **Idempotent provisioning** - a redelivered event never duplicates mailboxes
- **Protocol compliance** - full SMTP, IMAP, POP3, and SIEVE protocol support with tenant isolation on every mailbox operation
- **No infrastructure operation** - the vertical never operates infrastructure; the platform group does
- **Composable enrollment** - any subset of services enrolls independently via `vertical enroll`

---

**Architecture & Design:** email8 and its underlying concepts were designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
