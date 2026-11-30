# 🔔 Notification System (bildirim-sistemi)

[![CI](https://github.com/semihkn0/bildirim-sistemi/actions/workflows/ci.yml/badge.svg)](https://github.com/semihkn0/bildirim-sistemi/actions/workflows/ci.yml)

A Java project that manages **Email, SMS and Push** notifications, built step by step with classic design patterns.
Individual assignment for the *Software Design Patterns* course at Konya Technical University.

## Design Patterns Used

| Phase | Pattern | Purpose |
|-------|---------|---------|
| Phase 1 | Factory Method | Centralize object creation |
| Phase 2 | Decorator | Separate the logging layer |
| Phase 2 | Facade | Expose a complex system through a simple interface |
| Phase 3 | Observer | Event-based notification broadcasting |
| Phase 3 | Strategy | Switch message formats at runtime |

More detail: [PATTERNS.md](bildirim_sistemi/PATTERNS.md) · [PROBLEMS.md](bildirim_sistemi/PROBLEMS.md)

## Architecture

```mermaid
classDiagram
    class Bildirim {
        <<interface>>
        +gonder(alici, icerik)
    }
    class EmailBildirim
    class SmsBildirim
    class PushBildirim
    class BildirimFactory
    class BildirimDecorator
    class LoglamaBildirim
    class BildirimFacade
    class BildirimYayinci
    class MesajFormatlayici {
        <<interface>>
        +formatla(mesaj)
    }
    class KisaFormat
    class HtmlFormat

    Bildirim <|.. EmailBildirim
    Bildirim <|.. SmsBildirim
    Bildirim <|.. PushBildirim
    BildirimFactory ..> Bildirim
    BildirimDecorator ..|> Bildirim
    LoglamaBildirim --|> BildirimDecorator
    BildirimFacade ..> BildirimFactory
    BildirimYayinci ..> BildirimGozlemci
    MesajFormatlayici <|.. KisaFormat
    MesajFormatlayici <|.. HtmlFormat
```

## How to Run

1. Open the `bildirim_sistemi` folder in Eclipse
2. Find `src/bildirim_sistemi/BildirimSistemi.java`
3. Right-click → **Run As → Java Application**

## Tech
Java · Eclipse · GitHub Actions (CI)
