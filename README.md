<div align="center">
  <h1>Hey there 👋 I'm Ahmed Mohamed</h1>

  <a href="https://github.com/Ahmed-Mohamed-H">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=880&height=36&lines=.NET+10+Backend+Engineer+%7C+Clean+Architecture+%26+SQL+Server;Optimistic+Concurrency+(RowVersion)+%26+24h+Idempotency-Key;Verified+with+k6+(5.08M+Requests)+%E2%80%A2+OpenTelemetry+%26+Seq;B.Sc.+CS+%40+Suez+Canal+University+'28+%7C+ITI+.NET+Track+(162h)" alt="Typing SVG" />
  </a>

  <p>
    <a href="https://linkedin.com/in/ahmed-mohamed-dev333">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" />
    </a>
    <a href="mailto:ahmed.m.hussein.dev@gmail.com">
      <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://github.com/Ahmed-Mohamed-H/Finex-WMS">
      <img src="https://img.shields.io/badge/Featured-Finex--WMS-1F6FEB?style=for-the-badge&logo=github&logoColor=white" alt="Finex-WMS" />
    </a>
  </p>
</div>

---

### About Me

Backend engineer focused on **C# / .NET 10**, relational modeling, concurrency safety, and performance backed by **real load benchmarks**. Currently pursuing a **B.Sc. in Computer Science at Suez Canal University (Class of 2028)** and graduate of the **ITI 162-hour Web Development using .NET** track (July–August 2026).

---

### Featured Architecture — [Finex-WMS](https://github.com/Ahmed-Mohamed-H/Finex-WMS)

A 4-layer **Clean Architecture** `.NET 10` Web API (**38 endpoints**) engineered for warehouse and supply-chain reliability rather than basic CRUD:

```text
[Client] ──(HMAC-SHA256 + Nonce + Idempotency-Key)──> [ASP.NET Core 10 Web API]
                                                               │
                 ┌─────────────────────────────────────────────┴──────────────────┐
                 ▼                                                                ▼
      [Application Layer]                                                 [Observability]
   FluentValidation • Riok.Mapperly                                 Serilog • OpenTelemetry • Seq
                 │
                 ▼
       [Infrastructure Layer]
   FusionCache (L1) • EF Core 10 • SQL Server (RowVersion + OPENJSON)
