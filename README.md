# Hola, soy Adrián Joaquín Naum

**Desarrollador C# / .NET** · Análisis de Sistemas · Argentina

Desarrollo aplicaciones de escritorio (**WPF / MVVM**), APIs en **ASP.NET Core** y herramientas CLI en **.NET**, con foco en arquitectura limpia, modelos de dominio testeables y sistemas *offline-first* orientados a negocio real.

[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-adrianbeep-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/adrianbeep)
[![.NET](https://img.shields.io/badge/.NET-8.0%20%7C%2010.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C%23](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Aguara POS](https://img.shields.io/github/v/release/adrianbeep/aguara-pos-releases?label=Aguara%20POS&color=F05032)](https://github.com/adrianbeep/aguara-pos-releases/releases/latest)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-naumadrian-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naumadrian/)

---

## Proyectos destacados

- **Aguará POS** *(v0.1.x · en desarrollo · código fuente privado)*: Sistema de Punto de Venta *offline-first* para comercios en Argentina (`.NET 10`, **WPF / MVVM**, Arquitectura Hexagonal, CQRS, SQLite con migraciones EF Core, integración de lectores HID, balanzas y tickets ESC/POS, +570 tests automatizados). → [Descargas para Windows](https://github.com/adrianbeep/aguara-pos-releases/releases/latest)
- **[dotnet-slnx-items](https://github.com/adrianbeep/dotnet-slnx-items)**: Herramienta global de .NET publicada en NuGet para agregar archivos y carpetas a soluciones `.sln` / `.slnx` desde la CLI.
- **Sistema de gestión hotelera** *(producción)*: Sistema de administración de reservas y operación diaria en producción para un hotel de 16 habitaciones.
- **Open Source**: Contribuciones con PRs en [Gentleman-Programming/gentle-shell-gpui](https://github.com/Gentleman-Programming/gentle-shell-gpui).

---

## Stack

### Desktop & UI

[![WPF](https://img.shields.io/badge/WPF-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://learn.microsoft.com/dotnet/desktop/wpf/)
[![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://learn.microsoft.com/dotnet/desktop/winforms/)

- **WPF (MVVM)**: Interfaces de escritorio en XAML con `CommunityToolkit.Mvvm`, separación estricta entre vistas y ViewModels, sistema de temas Light/Dark por `DynamicResource`, mensajería desacoplada y servicios de modales.
- **Windows Forms**: Base nativa de escritorio en Windows (`DataGridView`, formularios modales, `UserControl` y arquitectura por capas).

### Backend & Arquitectura

[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/core/)
[![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/ef/core/)
[![CQRS](https://img.shields.io/badge/CQRS-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/azure/architecture/patterns/cqrs)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io)

- **Arquitectura Hexagonal / Clean Architecture**: Separación de `Domain`, `Application`, `Infrastructure` y capa de presentación, con dominio libre de dependencias externas.
- **CQRS & Pipeline Behaviors**: Comandos transaccionales, consultas de lectura, autorización declarativa (RBAC) y manejo explícito de errores de negocio (`Result<T>`).
- **ASP.NET Core & EF Core**: Minimal APIs, migraciones code-first, autenticación JWT y control de roles.

### Datos & Tooling

[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://xunit.net/)
[![NuGet](https://img.shields.io/badge/NuGet-0033CC?style=for-the-badge&logo=nuget&logoColor=white)](https://www.nuget.org/)

- **Bases de datos:** SQLite (arquitectura local-first), PostgreSQL, MySQL / MariaDB.
- **Testing & CI/CD:** xUnit, FluentAssertions, GitHub Actions (build, tests y publicación), Docker y NuGet.

**Formación:** Analista de Sistemas (egreso diciembre 2027).

---

<div align="center" style="display: flex; justify-content: center; gap: 20px; flex-wrap: wrap;">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=adrianbeep&show_icons=true&count_private=true&theme=transparent&title_color=ffffff&icon_color=666666&text_color=ffffff&hide_border=true">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=adrianbeep&show_icons=true&count_private=true&theme=default">
    <img alt="GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=adrianbeep&show_icons=true&count_private=true&theme=default" height="200px">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=adrianbeep&layout=compact&langs_count=8&hide=c%2B%2B,typescript,html,css,astro,cmake,javascript&theme=transparent&title_color=ffffff&text_color=ffffff&hide_border=true">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=adrianbeep&layout=compact&langs_count=8&hide=c%2B%2B,typescript,html,css,astro,cmake,javascript&theme=default">
    <img alt="Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=adrianbeep&layout=compact&langs_count=8&hide=c%2B%2B,typescript,html,css,astro,cmake,javascript&theme=default" height="200px">
  </picture>
</div>
