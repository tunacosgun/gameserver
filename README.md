<div align="center">

# .NET Modern Game Server

<br/>

[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![.NET](https://img.shields.io/badge/.NET-API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Entity Framework](https://img.shields.io/badge/Entity_Framework-Core-0078D7?style=for-the-badge)](https://docs.microsoft.com/en-us/ef/core/)

<br/>

A robust, scalable backend server architecture built with modern **.NET C#**. Architected explicitly for multiplayer game sessions, real-time data streaming (via Hubs/SignalR protocols), and reliable state management bridging players seamlessly.

<br/>

[Features](#-features) · [Architecture](#-architecture) · [Getting Started](#-getting-started)

</div>

<br/>

---

<br/>

## ✨ Features

- **Real-Time Hubs**: Dedicated directories (`/Hubs`) wiring up high-speed persistent connections necessary for multiplayer action logic.
- **Domain Services**: Segregated `/Services` and `/Contracts` layers executing intricate game validations separately from the networking layer.
- **Entity State**: Integration with Entity Framework for solid object-relational mapping, utilizing auto-generated database `/Migrations`.
- **Modular Data Segregation**: Decoupled infrastructure mapping database contexts clearly via the `/Data` module.

<br/>

---

<br/>

## 🏗 Architecture Context

The project operates under a classic tiered server structure:
- **Presentation (Hubs/Controllers)**: Intercepts raw WebSockets, UDP/TCP streams, or HTTP calls.
- **Business Logic (Services)**: The heart calculating collision validation, score manipulation, map generation, and anti-cheat checks.
- **Data Access (Data/Migrations)**: Reliable persistence layer syncing player inventories or leaderboard statuses onto the relational DB.

<br/>

---

<br/>

## 🚀 Getting Started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download)
- An SQL Server or IDE (like Rider or Visual Studio)

### Launch Sequence

1. **Clone the code**
   ```bash
   git clone https://github.com/tunacosgun/gameserver.git
   cd gameserver
   ```

2. **Restore Dependencies & Build**
   ```bash
   dotnet restore
   dotnet build
   ```

3. **Apply Database Migrations**
   ```bash
   dotnet ef database update
   ```

4. **Boot the Server**
   ```bash
   dotnet run
   ```
   *The server will initialize its listener loops on the ports defined inside `appsettings.json`.*

<br/>

---

<div align="center">
<b>High-performance backend logic for modern games.</b>
</div>


## Contributors

- Tunahan Coşgun — <info@tunahancosgun.dev>
- Duygu Durmuş — <duygudurmus12@gmail.com>
