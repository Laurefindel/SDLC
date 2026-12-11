# Диаграммы статической структуры QueueFlow

## 1. Диаграмма классов

```plantuml
@startuml
title Диаграмма классов QueueFlow
skinparam classAttributeIconSize 0
hide empty members

enum QueueEntryStatus {
  Waiting
  Called
  InService
  Completed
  Cancelled
  NoShow
}

enum QueueEventType {
  Registered
  Called
  Recalled
  ServiceStarted
  ServiceCompleted
  Cancelled
  NoShow
}

class Service {
  +Id : int
  +Name : string
  +IsActive : bool
  +Deactivate() : void
}

class ServiceWindow {
  +Id : int
  +Name : string
}

class StaffUser {
  +FullName : string
  +Role : string
  +CanServe(serviceId : int) : bool
}

class QueueEntry {
  +Id : int
  +Code : string
  +DisplayName : string
  +RegisteredAt : DateTime
  +Status : QueueEntryStatus
  +ServiceStartedAt : DateTime?
  +ServiceCompletedAt : DateTime?
  +Call() : void
  +Start() : void
  +Complete() : void
  +Cancel() : void
  +MarkNoShow() : void
}

class QueueEvent {
  +Id : int
  +Type : QueueEventType
  +OccurredAt : DateTime
  +StaffUserId : string?
}

interface IQueueService {
  +RegisterVisitor(name : string, serviceId : int) : QueueEntry
  +GetStatus(code : string) : QueueEntry
  +CancelEntry(code : string) : void
  +CallNext(serviceId : int, operatorId : string) : QueueEntry?
  +RepeatCall(entryId : int, operatorId : string) : void
  +StartService(entryId : int, operatorId : string) : void
  +CompleteService(entryId : int, operatorId : string) : void
  +MarkNoShow(entryId : int, operatorId : string) : void
}

interface IReportService {
  +BuildReport(filter : ReportFilter) : OperationalReport
  +ExportCsv(filter : ReportFilter) : byte[]
}

class QueueService {
  -repository : IQueueRepository
  -notifier : IQueueNotifier
}

class ReportService {
  -repository : IQueueRepository
}

class ReportFilter {
  +From : Date
  +To : Date
  +ServiceId : int?
}

class OperationalReport {
  +Registrations : int
  +Completed : int
  +Cancelled : int
  +NoShows : int
  +AvgServiceMinutes : double?
}

interface IQueueRepository {
  +GetEarliestWaiting(serviceId : int) : QueueEntry?
  +TryMarkCalled(entryId : int) : bool
  +AddEvent(event : QueueEvent) : void
  +CountAhead(entry : QueueEntry) : int
}

interface IQueueNotifier {
  +PublishCall(entry : QueueEntry) : void
}

class QueueRepository {
  -dbContext : QueueDbContext
}

Service o-- QueueEntry
QueueEntry *-- QueueEvent
StaffUser -- Service
StaffUser -- ServiceWindow
QueueEvent --> StaffUser
QueueEntry --> QueueEntryStatus
QueueEvent --> QueueEventType

QueueService ..|> IQueueService
ReportService ..|> IReportService
QueueRepository ..|> IQueueRepository

QueueService --> IQueueRepository : -repository
QueueService --> IQueueNotifier : -notifier
ReportService --> IQueueRepository : -repository

QueueService ..> QueueEntry : <<use>>
ReportService ..> ReportFilter : <<use>>
ReportService ..> OperationalReport : <<use>>
@enduml
```

## 2. Диаграмма компонентов

```plantuml
@startuml
title Диаграмма компонентов QueueFlow
skinparam componentStyle uml2

package "Presentation (Blazor)" {
  component "Visitor Pages" as VP
  component "Operator Panel" as OP
  component "Admin Panel" as AP
  component "Display Page" as DP
}

package "Application" {
  component "Queue Service" as QS
  component "Report Service" as RS
  component "Admin Service" as ADS
}

package "Domain" {
  component "Queue Domain" as DOM
}

package "Infrastructure" {
  component "Persistence (EF Core)" as PER
  component "Identity" as IDN
  component "Realtime (SignalR Hub)" as RT
}

database "SQLite" as DB

interface IQueueService
interface IReportService
interface IAdminService
interface IQueueRepository
interface IQueueNotifier
interface IAuthentication
interface IQueueRules

QS -up- IQueueService
RS -up- IReportService
ADS -up- IAdminService
DOM -up- IQueueRules
PER -up- IQueueRepository
RT -up- IQueueNotifier
IDN -up- IAuthentication

VP ..> IQueueService
OP ..> IQueueService
DP ..> IQueueService
AP ..> IReportService
AP ..> IAdminService
OP ..> IAuthentication
AP ..> IAuthentication

QS ..> IQueueRules
QS ..> IQueueRepository
QS ..> IQueueNotifier
RS ..> IQueueRepository
ADS ..> IQueueRepository

PER --> DB : EF Core
DP ..> RT : подписка SignalR
OP ..> RT : подписка SignalR
@enduml
```

## 3. Диаграмма развёртывания

```plantuml
@startuml
title Диаграмма развёртывания QueueFlow

node "Устройство пользователя\n(ПК, планшет, смартфон)" as Client {
  node "Веб-браузер" <<execution environment>> as B1
}

node "Экран электронного табло" as Screen {
  node "Веб-браузер" <<execution environment>> as B2
}

node "Сервер приложения" <<device>> as Server {
  node ".NET 9 Runtime\n(Kestrel, ASP.NET Core)" <<execution environment>> as RTM {
    artifact "QueueFlow.Web.dll" as WEB
    artifact "QueueFlow.Application.dll" as APP
    artifact "QueueFlow.Domain.dll" as DOMA
    artifact "QueueFlow.Infrastructure.dll" as INF
    artifact "appsettings.json" as CFG
  }
  database "queueflow.db\n(SQLite)" as DB
  artifact "logs/queueflow.log\nlogs/security.log" as LOG
}

component "Presentation" as C1
component "Application" as C2
component "Domain" as C3
component "Infrastructure" as C4

B1 --> WEB : HTTPS
B2 --> WEB : HTTPS, WebSocket (SignalR)
B1 ..> WEB : WebSocket (SignalR)

WEB ..> APP
APP ..> DOMA
INF ..> APP
WEB ..> INF
INF --> DB : EF Core (файловый доступ)
RTM --> LOG : журналирование

WEB ..> C1 : <<manifest>>
APP ..> C2 : <<manifest>>
DOMA ..> C3 : <<manifest>>
INF ..> C4 : <<manifest>>
@enduml
```

Примечания: четыре сборки соответствуют слоям ADR-001; отдельный сервер СУБД не нужен (ADR-002); файл `queueflow.db` лежит на постоянном диске сервера; резервное копирование выполняется копированием этого файла.