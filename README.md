<h1 align="center">Kashyap Chudasama</h1>

<p align="center">
  <b>Software Engineer · Full Stack</b><br/>
  C# · ASP.NET Core · Angular · SQL Server · Azure
</p>

<p align="center">
  <i>I build enterprise software that stays fast, correct and easy to own.</i>
</p>

<p align="center">
  <a href="https://kashyapchudasama.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-kashyapchudasama.com-0e75b6?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/kashyap1807/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-kashyap1807-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjk0OCAxLjYzNy0xLjY3IDMuMzctMS42NyAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYTIuMDYyIDIuMDYyIDAgMSAxIDAtNC4xMjUgMi4wNjIgMi4wNjIgMCAwIDEgMCA0LjEyNXpNNy4xMTkgMjAuNDUySDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAweiIvPjwvc3ZnPg=="></a>
  <a href="mailto:kashyapchudasama0@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

---

### 👨🏻‍💻 About

Full stack engineer with ~3 years of shipping production software in **C#, ASP.NET Core, Angular, SQL Server and Azure**. Most of my work happens where performance, data correctness and business rules collide.

Today I work on the **core enrollment engine of an employee-benefits platform for a Fortune 500 insurance broker operating in 40+ countries**. Before that, I shipped features for **FundzBazar, a fintech investment platform with 2M+ users**.

- 🏢 **Now:** Software Engineer at [MagnusMinds IT Solution](https://www.magnusminds.net/), on the Census/Enrollment team and project owner of an enterprise Outlook add-in
- 🔎 **Strengths:** SQL performance tuning · root-cause analysis in production · owning features from stored procedure to UI
- 🤖 **AI-native:** daily MCP-based agent workflow connected to Azure DevOps, GitHub, SQL Server and Datadog
- 🧑‍🏫 **Team:** onboard and mentor developers, review code, interview for project hiring
- 🏆 **Employee of the Quarter (Top Performer)** and **Innovation & Continuous Improvement Award**, MagnusMinds, 2026
- 📍 Ahmedabad, India · open to relocation

```csharp
public sealed class Kashyap : Engineer
{
    public override string Role => "Full Stack Software Engineer";
    public override string[] Stack => ["C#", ".NET", "Angular", "SQL Server", "Azure"];

    public async Task<Impact> ShipAsync(Problem problem)
    {
        var cause = await FindRootCauseAsync(problem);
        return await FixAndMeasureAsync(cause);
    }
}
```

### 📈 Impact in production

| Result | How |
|:--|:--|
| **30% faster** AutoEnrollment | Removed locking, trigger and table-contention bottlenecks in stored procedures; validated on 3K–10K member census imports across regions |
| **20+ failure reasons** made visible | Designed an enrollment failure-tracking framework with a troubleshooting table and automated 45-day cleanup, so failed enrollments explain themselves |
| **50% faster** page loads | Tuned stored procedures and queries behind high-traffic screens; server response times down 30% |
| **35% less** manual intervention | Built FundzBazar's insurance module end to end: quotation → KYC → medical history → nominee → declaration |
| **60% less** manual data processing | Shipped 16+ filterable insurance reports used by 1,000+ employees |
| **50+ issues · 90+ PRs** | Production defects and features delivered across DEV → QA → UAT → Prod in a 15-member Agile team |

### 💼 Experience

**MagnusMinds IT Solution** · Software Engineer · *Dec 2025 – present*
- **Employee-benefits platform** (Fortune 500 insurance broker, 40+ countries): moved from Billing to the core Census/Enrollment team based on performance. Work on complex enrollment logic (EDI effective dates, member and family triggers, eligibility regeneration), SQL performance and production support.
- **Document-Upload Outlook add-in**, *project owner* (Angular · NestJS · Office.js): documentation, features, remediation of security-flagged dependencies, CI/CD fixes and deployments; onboarded 2 developers through structured KT.
- **Video Management System:** microservices work alongside the lead developer on the API Gateway, a reverse proxy, device management and health alerts.
- **Internal products:** built a leave-approval Outlook add-in for 10+ managers and closed an authorization flaw in it; led a junior developer on the company blog platform rebuild.

**Prudent Corporate Advisory Services** · FundzBazar fintech platform · *Oct 2024 – Dec 2025*
- Delivered 25+ full-stack features (ASP.NET Core · Angular · MVC · SQL Server) for a 2M+ user investment platform; owned the insurance module, WhatsApp and email quotation sharing with PDFs across six insurance lines, and reporting.

**Civica** · Enterprise web applications · *Jan 2024 – Oct 2024*
- Built 15+ REST APIs in ASP.NET Core with EF Core (20+ migrations); xUnit and Jasmine/Karma tests at 90%+ coverage cut regression bugs by 65%.

### 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,angular,ts,js,reactivex,nodejs,nestjs,html,css,bootstrap,azure,git,github,postman,visualstudio,vscode&perline=9" alt="C#, .NET, Angular, TypeScript, JavaScript, RxJS, Node.js, NestJS, HTML, CSS, Bootstrap, Azure, Git, GitHub, Postman, Visual Studio, VS Code" />
</p>

| Area | Tools |
|:--|:--|
| **Backend** | C#, .NET 8, ASP.NET Core Web API, ASP.NET MVC, Entity Framework Core, LINQ, REST, Microservices, API Gateway, Node.js (NestJS) |
| **Frontend** | Angular, TypeScript, RxJS, HTML5, CSS3, Bootstrap, Outlook Add-ins (Office.js) |
| **Data** | SQL Server, T-SQL, stored procedures, triggers, indexing, query performance tuning |
| **Cloud & DevOps** | Azure Functions, Blob Storage, Azure AD B2C, Key Vault, Application Insights, Azure SQL, Azure DevOps, CI/CD |
| **Quality** | xUnit, Jasmine, Karma, Postman, Swagger, code review, security remediation |
| **AI-assisted dev** | Model Context Protocol (MCP), AI agents, Claude, GitHub Copilot, ChatGPT |

### 🚀 Featured projects

**[EduVerse](https://eduversebykashyap.azurewebsites.net/home)**, a cloud-native learning platform · `.NET 8` `EF Core` `Angular 18` `Azure`
- Enrollment, reviews, video requests and course management on a 3-layer architecture with dependency injection
- Azure AD B2C authentication with role-based claims issued through Azure Functions; media in Azure Blob Storage
- Azure DevOps YAML pipelines with build artifacts and release stages; Serilog, health checks and Application Insights
- 🔗 [Live site](https://eduversebykashyap.azurewebsites.net/home) · [API](https://github.com/kashyap1807/EduVerse.API) · [Angular client](https://github.com/kashyap1807/EduVerseAngular) · [Azure Functions](https://github.com/kashyap1807/EduVerseFunction)

**[FundzBazar](https://www.fundzbazar.com/)**, insurance module (professional work) · `ASP.NET Core` `Angular` `SQL Server`
- Owned ICICI Term Life and Investment plans with a fully digital purchase journey on a 2M+ user platform
- Quotation sharing over WhatsApp and email with generated PDFs, built on reusable components across six insurance lines

<details>
<summary><b>Earlier projects</b></summary>
<br/>

- [CarRent](https://github.com/kashyap1807/CarRent): car-rental system with an admin console, time-boxed bookings and Stripe payments (MERN)
- [MEcommerce](https://github.com/kashyap1807/M_Ecommerce): storefront with JWT auth, product catalog, cart and Braintree payments (MERN)

</details>

### 🧭 How I work

- **Measure before optimizing.** Trace the real bottleneck first, then prove the fix on production-sized data.
- **Make failures explain themselves.** Named, queryable failure reasons beat a debugger session.
- **Own it end to end.** Docs, features, security fixes, pipelines and deployments, and staying close to users after release.
- **Raise the team.** Structured KT, code review and mentoring.
- **Use AI as leverage.** Agents get real context from work items, code, data and logs through MCP; I verify everything they suggest.

### 📬 Let's connect

I'm interested in **full stack and backend roles** on products where correctness and performance matter. Email is the fastest way to reach me.

[Portfolio](https://kashyapchudasama.com) · [LinkedIn](https://www.linkedin.com/in/kashyap1807/) · [Email](mailto:kashyapchudasama0@gmail.com) · [X](https://x.com/kashyapp_01)
