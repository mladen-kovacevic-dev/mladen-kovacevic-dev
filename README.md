# Mladen Kovačević

Student 4. godine Primenjenog softverskog inženjerstva (PSI / E3) na Fakultetu tehničkih nauka u Novom Sadu. Bavim se razvojem C# / .NET i C++ aplikacija, SCADA / Modbus TCP sistema i web aplikacija.

Fakultetski repozitorijumi imaju prefiks skraćenice predmeta kako bi se lakše videlo šta je iz kog predmeta rađeno.

## Tehnologije

- C#, .NET 8 / .NET 10, C / C++, TypeScript, JavaScript, Python, SQL
- Modbus TCP, WPF (XAML / MVVM), WCF, WinSock2 (TCP/UDP soketi)
- ASP.NET Core Minimal API, EF Core, React 19, Node.js, Express, Flask, Socket.IO, Redis
- MySQL 8 (Master/Replica), SQLite, Docker Compose, Git, NUnit, Moq

## SCADA, protokoli i telemetrija (FTN Novi Sad)

| Predmet | Repozitorijum | Opis |
| --- | --- | --- |
| **AUS** - Akviziciono upravljački sistemi | [aus-modbus-scada-dcom](https://github.com/mladen-kovacevic-dev/aus-modbus-scada-dcom) | C#, WPF, binarni Modbus TCP (FC01/03/04/05/06), periodična akvizicija RTU tačaka (2s/4s) |
| **IKP** - Industrijski komunikacioni protokoli | [ikp-tcp-replicator](https://github.com/mladen-kovacevic-dev/ikp-tcp-replicator) (tim) | C++ bez STL-a, WinSock2, sinhrona/asinhrona TCP replikacija, HashMap, kružni red, UMDH provera |
| **MIS** - Primena računarskih mreža u infrastrukturnim sistemima | [mis-scada-client-server](https://github.com/mladen-kovacevic-dev/mis-scada-client-server) | C#, .NET 10, UDP inicijalizacija, TCP socket multipleksiranje, telemetrija i alarmi |
| **VP** - Virtuelizacija procesa | [vp-wcf-wind-turbine-telemetry](https://github.com/mladen-kovacevic-dev/vp-wcf-wind-turbine-telemetry) (tim) | C#, WCF, prenos CSV telemetrije vetrogeneratora, čuvanje sesija i upozorenja po pragovima |

## Distribuirani sistemi, bezbednost i softversko inženjerstvo

| Predmet | Repozitorijum | Opis |
| --- | --- | --- |
| **DRS** - Distribuirani računarski sistemi | [drs-hiking-platform](https://github.com/mladen-kovacevic-dev/drs-hiking-platform) (tim) | Python Flask, Socket.IO, Redis (JWT opoziv, blokada prijava), React, Docker Compose |
| **ODP** - Osnove distribuiranog programiranja | [odp-pulsegrid](https://github.com/mladen-kovacevic-dev/odp-pulsegrid) (tim) | Node.js, Express, TypeScript, React, MySQL 8 Master + 2 Read-Replica čvora u Docker-u |
| **OIB** - Osnove informacione bezbednosti | [oib-security-lab](https://github.com/mladen-kovacevic-dev/oib-security-lab) (fork) | C#/.NET `AUD-01` (`AuditWriter`, integracija audit događaja i testovi; PR #72, #113, #261, #323, #336) |
| **ERS** - Elementi razvoja softvera | [ers-winery-management-system](https://github.com/mladen-kovacevic-dev/ers-winery-management-system) | C# .NET 8, 6 slojeva, XML čuvanje podataka, 99 NUnit + Moq testova |
| **WEB** - Veb programiranje u infrastrukturnim sistemima | [web-staybook-fullstack](https://github.com/mladen-kovacevic-dev/web-staybook-fullstack) | ASP.NET Core (.NET 10) Minimal API, EF Core SQLite, JWT RBAC, React 19 + TypeScript |

## Lični projekti

| Repozitorijum | Opis |
| --- | --- |
| [blokator-desktop](https://github.com/mladen-kovacevic-dev/blokator-desktop) | C# .NET 8 WinForms alat za DNS i browser politike + Chromium Manifest V3 ekstenzija |
| [Zivot OS](https://zivot-os.mladenkovacevic802.workers.dev) (privatni repo) | Offline-first PWA, Node.js server bez eksternih paketa, HTTP 206 streaming, PBKDF2 / AES-GCM-256 sync |

## Kontakt

Tražim studentsku praksu (uživo, hibridno ili na daljinu) u oblasti razvoja softvera ili SCADA/industrijskih sistema.  
E-mail: mladenkovacevic802@gmail.com
