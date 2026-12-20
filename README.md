<p align="center"><a name="start"></a><img src="https://capsule-render.vercel.app/api?type=checkered&amp;color=0.0:081225,66.0:172943,66.1:203A63,71.0:20395E,71.1:0F1B2F,73.0:0F1E34,73.1:1645AB,81.0:124AD4,81.1:0F1A2F,83.0:111E35,83.1:1673F9,94.0:187BF9,94.1:23D4FA,100.0:40DDF9&amp;height=198&amp;text=Patryk%20Pszeniczny&amp;fontSize=50&amp;fontAlign=33&amp;fontAlignY=43&amp;fontColor=F8FAFC&amp;desc=BACKEND%20ENGINEER%20%C2%B7%20AUTOMOTIVE%20%C2%B7%20EV%20CHARGING&amp;descSize=16&amp;descAlign=33&amp;descAlignY=67" alt="Patryk Pszeniczny — Backend Engineer · Automotive · EV Charging" width="100%" /></p>

<p align="center">
  <strong>
  <a href="#products">Products</a> &nbsp; · &nbsp;
  <a href="#automotive">Automotive</a> &nbsp; · &nbsp;
  <a href="#ev">EV charging</a> &nbsp; · &nbsp;
  <a href="#research">AI &amp; R&amp;D</a> &nbsp; · &nbsp;
  <a href="#stack">Stack</a> &nbsp; · &nbsp;
  <a href="#code">Code</a> &nbsp; · &nbsp;
  <a href="#principles">Principles</a>
  </strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&amp;logo=dotnet&amp;logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/Java-C84918?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-2862A4?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-102337?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-35658B?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge" alt="AWS" />
</p>

I'm Patryk, a backend engineer based in Poland. I build backend services and APIs, with a focus on automotive software and EV charging. I also run [RentDG](https://rentdg.pl/), an equipment rental business.

I built the booking system. If it double-books a generator, **I have to make that phone call.**

<p align="center">
  <a href="https://bitbridge.pl/">Website</a> &nbsp; · &nbsp;
  <a href="https://bitbridge.pl/contact">Contact</a> &nbsp; · &nbsp;
  <a href="https://github.com/patryk-pszeniczny?tab=repositories">Repositories</a> &nbsp; · &nbsp;
  <a href="https://twitter.com/verdun">X</a>
</p>

<a name="products"></a>

## <img src="https://img.shields.io/badge/01-1558D6?style=for-the-badge" alt="01" height="24" align="absmiddle" /> &nbsp;Products I build

<table>
<tr>
<td width="50%" valign="top">

<a href="https://rentdg.pl/"><img width="100%" src="https://bitbridge.pl/images/project-rentdg-v4.png" alt="RentDG equipment catalog on desktop and mobile" /></a>

### [RentDG](https://rentdg.pl/)

**Equipment rental**

Customers can browse equipment and request a booking. I use the admin panel to track availability, SMS reminders, handover photos and maintenance.

`Bookings` `SMS` `Maintenance`

[See how I built it →](https://bitbridge.pl/projects/rentdg)

</td>
<td width="50%" valign="top">

<a href="https://bitbridge.pl/"><img width="100%" src="https://bitbridge.pl/images/hero-bridge-v3.png" alt="The red bridge from the BitBridge website" /></a>

### [BitBridge](https://bitbridge.pl/)

**Software and e-commerce**

I build APIs, web apps and integrations. My e-commerce tools handle checkout, payments, customer records and invoicing.

`Storefronts` `KSeF` `Analytics`

[Visit BitBridge →](https://bitbridge.pl/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://czytofejk.pl/"><img width="100%" src="https://czytofejk.pl/brand/og-image.png" alt="CzyToFejk media verification" /></a>

### [CzyToFejk](https://czytofejk.pl/)

**Media and claim verification**

Paste a link, submit a claim or upload media. The tool looks for signs of AI generation and gives readers sources they can check themselves.

`Text` `Image` `Video`

[Check a claim →](https://czytofejk.pl/)

</td>
<td width="50%" valign="top">

<a href="https://grafikmeblowy.pl/"><img width="100%" src="https://grafikmeblowy.pl/opengraph-image.jpg" alt="Furniture campaign by GrafikMeblowy" /></a>

### [Grafik<wbr>Meblowy](https://grafikmeblowy.pl/)

**Furniture photography**

I'm building tools to turn a product photo into room scenes and marketplace images while keeping the furniture recognizable across variants.

`Spring Boot` `Next.js` `PostgreSQL`

[Explore the studio →](https://grafikmeblowy.pl/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://fortishare.pl/"><img width="100%" src="https://fortishare.pl/assets/navigation/products-secure-transfer.jpg" alt="FortiShare secure file transfer between rooms" /></a>

### [FortiShare](https://fortishare.pl/)

**My engineering thesis**

I'm building a file-sharing app with temporary rooms. A worker scans files in the background, and an audit log tracks access.

`.NET` `SQL Server` `RabbitMQ` `React`

[Explore FortiShare →](https://fortishare.pl/)

</td>
<td width="50%" valign="top">

<!-- Photo by Marek Studzinski on Unsplash · https://unsplash.com/photos/yDp14P9UQVw -->
<a href="https://chargetrace.app/"><img width="100%" src="https://images.unsplash.com/photo-1696835307664-bac3f44ff9a5?w=1200&amp;h=750&amp;fit=crop&amp;fm=jpg&amp;q=85" alt="ChargeTrace · Electric vehicle plugged in to charge, photo by Marek Studzinski on Unsplash" /></a>

### [Charge<wbr>Trace](https://chargetrace.app/)

**OCPP log analysis**

I use start and stop messages to reconstruct a session and flag changes hidden in repeated notifications.

`OCPP 1.6` `Session logs` `Rules`

[Explore ChargeTrace →](https://chargetrace.app/)

</td>
</tr>
</table>

<a name="automotive"></a>

## <img src="https://img.shields.io/badge/02-1558D6?style=for-the-badge" alt="02" height="24" align="absmiddle" /> &nbsp;Automotive data

I work on backend services and web apps in the automotive industry. A question I like to ask when two systems exchange data is **“Does this number mean the same thing on both sides?”**

<table>
<tr>
<td width="50%" valign="top">

### Backend & APIs

`Data modeling` `Validation` `Testing`

I like to make the meaning of a value clear at the API boundary.

- Keep values and units together
- Treat zero and missing data separately
- Test unit changes at the limits

</td>
<td width="50%" valign="top">

### Web apps

`UI design` `Forms` `Error handling`

I want the person reading a value to know what it means and when to trust it.

- Display units next to values
- Make missing readings visible
- Explain how to fix invalid input

</td>
</tr>
</table>

<details>
<summary><strong>Did the odometer go backwards?</strong> · A fictional debugging exercise</summary>

A car has two readings, recorded a day apart. The first is `100,000 km`. The second is `62,200 mi`. A dashboard flags a rollback.

The second reading converts to roughly **100,101 km**. The car has travelled about 101 km. I'd compare the readings in one unit and keep the original values for display.

</details>

<a name="ev"></a>

## <img src="https://img.shields.io/badge/03-1558D6?style=for-the-badge" alt="03" height="24" align="absmiddle" /> &nbsp;EV charging & eMobility

What happens between tapping **Start** in a driver app and the car drawing power? I'm interested in how a charging station, a charging station management system (CSMS) and a mobility provider coordinate that session.

<p>
  <img src="https://img.shields.io/badge/OCPP%201.6%20%2F%202.x-1558D6?style=for-the-badge" alt="OCPP 1.6 / 2.x" />
  <img src="https://img.shields.io/badge/OCPI-193759?style=for-the-badge" alt="OCPI" />
  <img src="https://img.shields.io/badge/OICP-193759?style=for-the-badge" alt="OICP" />
  <img src="https://img.shields.io/badge/Hubject-193759?style=for-the-badge" alt="Hubject" />
  <img src="https://img.shields.io/badge/Plug%20%26%20Charge-193759?style=for-the-badge" alt="Plug &amp; Charge" />
</p>

<table>
<tr>
<td width="50%" valign="top">

### 🔌 Charging stations

- Station setup and lifecycle
- EVSE and connector state
- RFID and remote access
- Meter readings and session data
- Plug & Charge (ISO 15118)

</td>
<td width="50%" valign="top">

### 📱 Driver experience

- React Native app and backend APIs
- Sign-in and station discovery
- Tariffs and price display
- Remote start and stop
- Session status and history

</td>
</tr>
</table>

### Roaming across networks

A driver can use a mobility provider's app at a station run by another operator. Here’s what those two parties typically exchange.

- **Before charging** · Publish locations, connector details and availability.
- **At the station** · Check the driver's token and route the authorization request.
- **After charging** · Sync session updates and exchange charge detail records (CDRs).

`CPO` `eMSP` `Hubject` `OICP` `OCPI`

### OCPP proxy and gateway

| Responsibility | What I look for |
| :--- | :--- |
| **Protocol** | Does the message match the negotiated version? Can I normalize it without losing the original payload? |
| **Routing** | Which tenant and backend own this station? Can the response get back to the right connection? |
| **Reliability** | After a reconnect, which messages need a retry and which ones have already taken effect? |

<details>
<summary><strong>Debug a charger in 30 seconds</strong> · A driver is charging, but the app says the plug is free.</summary>

Here are three simplified OCPP 1.6 status notifications from a fictional station.

```text
14:02:09   CP-07   connectorId=1   Preparing
14:02:12   CP-07   connectorId=1   Charging
14:02:13   CP-07   connectorId=0   Available
```

The app stores one status per station. Which assumption breaks?

<details>
<summary>Show the diagnosis</summary>

In OCPP 1.6, `connectorId=0` refers to the charge point's main controller. The last notification describes the controller. Connector 1 still reports `Charging`.

I'd store the station status separately and key each plug's state by `(stationId, connectorId)`. My regression test would replay these three messages and check that connector 1 stays occupied.

</details>
</details>

<a name="research"></a>

## <img src="https://img.shields.io/badge/04-1558D6?style=for-the-badge" alt="04" height="24" align="absmiddle" /> &nbsp;AI & engineering experiments

### [BitAgent](https://bitbridge.pl/projects/bitagent) · A desktop app for coding agents

When several agents are running, the one I need to find is the one waiting for me. BitAgent puts Claude Code and Codex sessions in a single Windows app and lets me review the changes each session made.

<a href="https://bitbridge.pl/projects/bitagent"><img width="100%" src="https://bitbridge.pl/images/bitagent/start.png" alt="BitAgent showing projects and running agent sessions" /></a>

[Explore BitAgent →](https://bitbridge.pl/projects/bitagent) &nbsp; `Session status` `Task boards` `Code graph` `Diff review`

### How much time does a coding agent really save?

I experiment with coding agents on my own projects. A fast first draft is easy to measure. I also want to count the time spent clarifying requirements, reviewing the diff and fixing regressions.

<table>
<tr>
<td width="50%" valign="top">

### From a ticket to a test

I start with a concrete example and a failure case. For a booking service, I might ask an agent to write a test where two customers request the last generator for the same dates.

`Claude Code` `Codex` `OpenCode`

</td>
<td width="50%" valign="top">

### From a script to an ad

I'm building an engine for short animated ads. I'm experimenting with how AI can turn a script into timed scenes, kinetic typography and cuts that follow the voiceover.

`Motion design` `Audio` `Generative AI`

</td>
</tr>
</table>

<a name="stack"></a>

## <img src="https://img.shields.io/badge/05-1558D6?style=for-the-badge" alt="05" height="24" align="absmiddle" /> &nbsp;Tech stack

I work mostly in **C# and TypeScript** these days. Java is where I spent years learning backend development, from sockets and messaging to Spring Boot.

<table>
<tr>
<td width="50%" valign="top">

### Languages

<p>
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" alt="C#" />
  <img src="https://img.shields.io/badge/Java-A94110?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-9B6C00?style=flat-square&amp;logo=javascript&amp;logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-306A99?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&amp;logo=php&amp;logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/C-3B536B?style=flat-square&amp;logo=c&amp;logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&amp;logo=cplusplus&amp;logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/VHDL-283854?style=flat-square" alt="VHDL" />
  <img src="https://img.shields.io/badge/Assembly-283854?style=flat-square" alt="Assembly" />
</p>

</td>
<td width="50%" valign="top">

### Backend

<p>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&amp;logo=dotnet&amp;logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&amp;logo=dotnet&amp;logoColor=white" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/EF%20Core-5332AA?style=flat-square&amp;logo=dotnet&amp;logoColor=white" alt="EF Core" />
  <img src="https://img.shields.io/badge/Java%208--21-A94110?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java 8-21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-39791F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring%20Core-39791F?style=flat-square&amp;logo=spring&amp;logoColor=white" alt="Spring Core" />
  <img src="https://img.shields.io/badge/Spring%20Data%20JPA-39791F?style=flat-square&amp;logo=spring&amp;logoColor=white" alt="Spring Data JPA" />
  <img src="https://img.shields.io/badge/Spring%20Security-39791F?style=flat-square&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&amp;logo=nestjs&amp;logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/Netty-283854?style=flat-square" alt="Netty" />
  <img src="https://img.shields.io/badge/Java%20Sockets-283854?style=flat-square" alt="Java Sockets" />
  <img src="https://img.shields.io/badge/Kryo-283854?style=flat-square" alt="Kryo" />
  <img src="https://img.shields.io/badge/KryoNet-283854?style=flat-square" alt="KryoNet" />
  <img src="https://img.shields.io/badge/Node.js-386E2A?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MediatR-412F85?style=flat-square" alt="MediatR" />
</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Databases & persistence

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square" alt="SQL Server" />
  <img src="https://img.shields.io/badge/MongoDB-287745?style=flat-square&amp;logo=mongodb&amp;logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-B8352C?style=flat-square&amp;logo=redis&amp;logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/SQL-283854?style=flat-square" alt="SQL" />
  <img src="https://img.shields.io/badge/Entity%20Framework-5030A2?style=flat-square" alt="Entity Framework" />
  <img src="https://img.shields.io/badge/TypeORM-993D21?style=flat-square&amp;logo=typeorm&amp;logoColor=white" alt="TypeORM" />
</p>

</td>
<td width="50%" valign="top">

### Messaging & events

<p>
  <img src="https://img.shields.io/badge/RabbitMQ-B5470A?style=flat-square&amp;logo=rabbitmq&amp;logoColor=white" alt="RabbitMQ" />
  <img src="https://img.shields.io/badge/MassTransit-1D4773?style=flat-square" alt="MassTransit" />
  <img src="https://img.shields.io/badge/Kafka-202B42?style=flat-square&amp;logo=apachekafka&amp;logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/MQTT-62265F?style=flat-square&amp;logo=mqtt&amp;logoColor=white" alt="MQTT" />
  <img src="https://img.shields.io/badge/EMQX-0E665F?style=flat-square" alt="EMQX" />
  <img src="https://img.shields.io/badge/SQS-815312?style=flat-square" alt="SQS" />
</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### APIs & protocols

<p>
  <img src="https://img.shields.io/badge/REST-283854?style=flat-square" alt="REST" />
  <img src="https://img.shields.io/badge/OpenAPI-467321?style=flat-square&amp;logo=openapiinitiative&amp;logoColor=white" alt="OpenAPI" />
  <img src="https://img.shields.io/badge/Swagger-4F7306?style=flat-square&amp;logo=swagger&amp;logoColor=white" alt="Swagger" />
  <img src="https://img.shields.io/badge/JSON-283854?style=flat-square&amp;logo=json&amp;logoColor=white" alt="JSON" />
  <img src="https://img.shields.io/badge/XML-283854?style=flat-square" alt="XML" />
  <img src="https://img.shields.io/badge/JWT-283854?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/OAuth2-283854?style=flat-square" alt="OAuth2" />
  <img src="https://img.shields.io/badge/Postman-C73C12?style=flat-square&amp;logo=postman&amp;logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/WebSockets-244568?style=flat-square" alt="WebSockets" />
  <img src="https://img.shields.io/badge/Keycloak-285670?style=flat-square&amp;logo=keycloak&amp;logoColor=white" alt="Keycloak" />
</p>

</td>
<td width="50%" valign="top">

### Frontend & mobile

<p>
  <img src="https://img.shields.io/badge/React-162B43?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-283854?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React%20Native-162B43?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React Native" />
  <img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&amp;logo=redux&amp;logoColor=white" alt="Redux" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-08748B?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/shadcn%2Fui-283854?style=flat-square&amp;logo=shadcnui&amp;logoColor=white" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/Vite-5949CA?style=flat-square&amp;logo=vite&amp;logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Webpack-175578?style=flat-square&amp;logo=webpack&amp;logoColor=white" alt="Webpack" />
  <img src="https://img.shields.io/badge/HTML5-B33710?style=flat-square&amp;logo=html5&amp;logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square" alt="CSS3" />
  <img src="https://img.shields.io/badge/TanStack%20Query-A23526?style=flat-square&amp;logo=reactquery&amp;logoColor=white" alt="TanStack Query" />
</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Cloud & DevOps

<p>
  <img src="https://img.shields.io/badge/Docker-0565B9?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker%20Compose-0565B9?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker Compose" width="116" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" alt="AWS" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&amp;logo=terraform&amp;logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Git-B83914?style=flat-square&amp;logo=git&amp;logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/GitLab-B23D12?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="GitLab" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-0D62B5?style=flat-square&amp;logo=githubactions&amp;logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/GitLab%20CI-B23D12?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="GitLab CI" />
  <img src="https://img.shields.io/badge/Jenkins-A73232?style=flat-square&amp;logo=jenkins&amp;logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/ECS-79500A?style=flat-square" alt="ECS" />
  <img src="https://img.shields.io/badge/ECR-79500A?style=flat-square" alt="ECR" />
</p>

</td>
<td width="50%" valign="top">

### Tools & tracing

<p>
  <img src="https://img.shields.io/badge/Maven-9D1834?style=flat-square&amp;logo=apachemaven&amp;logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/Gradle-0A3440?style=flat-square&amp;logo=gradle&amp;logoColor=white" alt="Gradle" />
  <img src="https://img.shields.io/badge/SLF4J-283854?style=flat-square" alt="SLF4J" />
  <img src="https://img.shields.io/badge/Logback-283854?style=flat-square" alt="Logback" />
  <img src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&amp;logo=datadog&amp;logoColor=white" alt="Datadog" />
  <img src="https://img.shields.io/badge/Rider-291F4F?style=flat-square&amp;logo=rider&amp;logoColor=white" alt="Rider" />
  <img src="https://img.shields.io/badge/IntelliJ%20IDEA-1B2640?style=flat-square&amp;logo=intellijidea&amp;logoColor=white" alt="IntelliJ IDEA" />
  <img src="https://img.shields.io/badge/OpenCode-283854?style=flat-square&amp;logo=opencode&amp;logoColor=white" alt="OpenCode" />
  <img src="https://img.shields.io/badge/Codex-283854?style=flat-square" alt="Codex" />
  <img src="https://img.shields.io/badge/Claude%20Code-A34429?style=flat-square&amp;logo=claude&amp;logoColor=white" alt="Claude Code" />
</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Testing & quality

<p>
  <img src="https://img.shields.io/badge/JUnit%205-17705A?style=flat-square&amp;logo=junit5&amp;logoColor=white" alt="JUnit 5" />
  <img src="https://img.shields.io/badge/Mockito-283854?style=flat-square" alt="Mockito" />
  <img src="https://img.shields.io/badge/Spring%20Test-39791F?style=flat-square&amp;logo=spring&amp;logoColor=white" alt="Spring Test" />
  <img src="https://img.shields.io/badge/Testcontainers-0A689D?style=flat-square" alt="Testcontainers" />
  <img src="https://img.shields.io/badge/Integration%20Tests-283854?style=flat-square" alt="Integration Tests" />
  <img src="https://img.shields.io/badge/REST%20API%20Testing-283854?style=flat-square" alt="REST API Testing" />
  <img src="https://img.shields.io/badge/Newman-C14115?style=flat-square&amp;logo=postman&amp;logoColor=white" alt="Newman" />
  <img src="https://img.shields.io/badge/xUnit-593698?style=flat-square" alt="xUnit" />
  <img src="https://img.shields.io/badge/Playwright-277244?style=flat-square" alt="Playwright" />
  <img src="https://img.shields.io/badge/SonarQube-1D5A76?style=flat-square&amp;logo=sonarqubeserver&amp;logoColor=white" alt="SonarQube" />
</p>

</td>
<td width="50%" valign="top">

### System design

<p>
  <img src="https://img.shields.io/badge/Event--driven-26405D?style=flat-square" alt="Event-driven" />
  <img src="https://img.shields.io/badge/CQRS-1249B5?style=flat-square" alt="CQRS" />
  <img src="https://img.shields.io/badge/DDD-26405D?style=flat-square" alt="DDD" />
  <img src="https://img.shields.io/badge/Onion-26405D?style=flat-square" alt="Onion" />
  <img src="https://img.shields.io/badge/Microservices-26405D?style=flat-square" alt="Microservices" />
  <img src="https://img.shields.io/badge/Background%20jobs-26405D?style=flat-square" alt="Background jobs" />
</p>

</td>
</tr>
</table>

<details>
<summary><strong>How I put these tools together</strong> · APIs, messaging and infrastructure</summary>

| Area | How I use it |
| --- | --- |
| Backend engineering | Build REST APIs with ASP.NET Core or Spring Boot. Separate authentication, permissions, persistence and background work. |
| Distributed systems | Keep domain boundaries explicit. Use queues for asynchronous work, idempotency keys for retries and read models for reporting. |
| Data pipelines | Map external records to a shared model, retain source identifiers and make failed imports safe to rerun. |
| Infrastructure | Run local dependencies in Docker Compose, automate builds in CI and manage AWS resources with Terraform. |
| Operations | Trace requests across services using correlation IDs, structured logs and metrics. |

</details>

<a name="code"></a>

## <img src="https://img.shields.io/badge/06-1558D6?style=for-the-badge" alt="06" height="24" align="absmiddle" /> &nbsp;Selected public work

The questions below link straight to the relevant lines of code. The project names take you to the full repositories.

<table>
<tr>
<td width="50%" valign="top">

### [FlowOps](https://github.com/patryk-pszeniczny/FlowOps)

`.NET` `EF Core` `CQRS`

A [billing system](https://bitbridge.pl/projects/flowops) with separate services for subscriptions, invoices and reporting.

[What happens when a client reuses an idempotency key? →][retry]

</td>
<td width="50%" valign="top">

### [Ticket Booking API](https://github.com/patryk-pszeniczny/ticket-booking-app)

`Java` `Spring Boot` `PostgreSQL`

A cinema backend that checks seat availability, reservation deadlines and gaps between seats.

[A4, A5 and A6 are free. Why does booking A4 and A6 fail? →][seats]

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Gallstone AI Lab](https://github.com/patryk-pszeniczny/gallstone-ai-lab)

`Python` `NumPy` `Fuzzy logic`

A university project comparing a neural network and a fuzzy logic model on the same classification task.

[How do I code a backward pass with NumPy? →][mlp]

</td>
<td width="50%" valign="top">

### [CV Analyzer 3000™](https://github.com/patryk-pszeniczny/bitbridge-ai-cv-analyzer)

`Python` `PDF` `JSON`

An experiment that extracts text from a résumé and compares it with configurable hiring criteria.

[How does the model turn gaps in a CV into interview questions? →][cv]

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [BitBridge Auth](https://github.com/patryk-pszeniczny/bitbridge-springboot-authentication)

`Spring Security` `OAuth2` `JWT`

I paired a Spring backend with a React client to explore sign-in, tokens and authorization.

[Backend →](https://github.com/patryk-pszeniczny/bitbridge-springboot-authentication) &nbsp; [Frontend →](https://github.com/patryk-pszeniczny/bitbridge-frontend-authentication)

</td>
<td width="50%" valign="top">

### [Kafka Example](https://github.com/patryk-pszeniczny/kafka-example)

`Kafka` `REST` `Docker`

A small messaging project that follows an HTTP request through a producer, a topic and a consumer.

[View the message flow →](https://github.com/patryk-pszeniczny/kafka-example#example-route)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [GitHub Repo Scrapper](https://github.com/patryk-pszeniczny/GitHub-Repositories-Scrapper)

`REST` `GitHub API` `Docker`

A small API that lists public repositories for a GitHub user and filters out forks.

[See the endpoint →](https://github.com/patryk-pszeniczny/GitHub-Repositories-Scrapper#restapi-params-and-description)

</td>
<td width="50%" valign="top">

### [Sudoku C++/CLI](https://github.com/patryk-pszeniczny/sudoku-cpp)

`C++/CLI` `Desktop` `OOP`

A university Sudoku app with three windows. One is a login screen, because apparently even Sudoku needs access control.

[Explore the project →](https://github.com/patryk-pszeniczny/sudoku-cpp)

</td>
</tr>
</table>

<a name="principles"></a>

## <img src="https://img.shields.io/badge/07-1558D6?style=for-the-badge" alt="07" height="24" align="absmiddle" /> &nbsp;Engineering principles

<table>
<tr>
<td width="50%" valign="top">

### Explicit state

A charging session can be active while the car draws no power. I keep those two facts separate.

</td>
<td width="50%" valign="top">

### Safe failure

When a request times out, I want to know whether retrying can create a second booking or invoice.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Clear boundaries

Before adding a service, I ask what it owns and whether it needs to fail or deploy independently.

</td>
<td width="50%" valign="top">

### Tracing

I want to take a single session ID and follow it from an API request to the last message from the station.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### API contracts

I keep examples of missing fields, duplicates and late messages alongside the happy path.

</td>
<td width="50%" valign="top">

### Clear tests

A good test explains why two free seats can't always be booked together. The next person can change the rule with confidence.

</td>
</tr>
</table>

---

<p align="center">
  <strong>Is Java Swing still alive?</strong> <a href="https://github.com/patryk-pszeniczny/study-frame">I have a pie chart to prove it.</a>
</p>

<p align="center">
  <a href="#start">Back to top ↑</a> &nbsp; · &nbsp;
  <a href="https://github.com/patryk-pszeniczny?tab=repositories">All repositories</a> &nbsp; · &nbsp;
  <a href="https://bitbridge.pl/">BitBridge</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=verdun1337&amp;label=Profile%20views&amp;color=1558D6&amp;style=flat-square" alt="Profile views" height="20" />
</p>

[retry]: https://github.com/patryk-pszeniczny/FlowOps/blob/660d0e51d1ee09612270cfe20d7a53ed4c10eeb7/FlowOps/Controllers/Subscription/SubscriptionsController.cs#L38-L71
[seats]: https://github.com/patryk-pszeniczny/ticket-booking-app/blob/1eb31395462fc77042a873f7f2f4f21119326c44/src/main/java/com/pszeniczny/backend/service/CinemaService.java#L133-L164
[mlp]: https://github.com/patryk-pszeniczny/gallstone-ai-lab/blob/34eed355918d0bd9839f2c78633784e0c90f67ea/core/mlp.py#L37-L86
[cv]: https://github.com/patryk-pszeniczny/bitbridge-ai-cv-analyzer/blob/2e08844c6237a4ede71e78f33d1f70aad6ac6987/cv_analyzer.py#L38-L81
