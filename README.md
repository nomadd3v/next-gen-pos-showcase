# Next-Gen POS

A restaurant point-of-sale system: register, kitchen display, customer screen, self-order kiosk, online ordering, driver app and back office. One menu, one order, every screen in step, and the store keeps selling when the internet drops.

![One order from register to kitchen to paid](media/demo.gif)

*One real run, about 25 seconds: ring it up, send it, take cash, clear the ticket. [Sharper video](media/demo.mp4)*

> **Source is private.** This repository is a code-free showcase. Every screen is the running product with invented data (a fictional "Demo Bistro"). In development; not yet running in a live restaurant.

## Register

| Main menu | Taking an order |
|---|---|
| ![Main menu](media/reg-menu.png) | ![Order screen](media/reg-order.png) |

| Required choices | Payment |
|---|---|
| ![Choosing a side](media/reg-mods.png) | ![Cash payment](media/reg-pay.png) |

The same register runs on a phone for table-side ordering. It is a layout of the same app, not a second product.

<p><img src="media/ph-menu.png" width="260" alt="Phone main menu"> <img src="media/ph-mods.png" width="260" alt="Phone item choices"></p>

## Kitchen and customer screens

![Kitchen board: the table leads each ticket](media/kds-board.png)

The kitchen board works by touch or with a TV remote, in English or Spanish. The customer screen follows the register live.

![Customer screen](media/display-order.png)

## Ordering without staff

<p><img src="media/kiosk-start.png" width="220" alt="Kiosk start screen"> <img src="media/kiosk-menu.png" width="220" alt="Kiosk menu"> <img src="media/web-menu.png" width="220" alt="Online ordering menu"> <img src="media/web-item.png" width="220" alt="Online ordering item"></p>

## Back office

| Sales | Busy times |
|---|---|
| ![Sales summary](media/bo-reports.png) | ![Orders by day and hour](media/bo-heatmap.png) |

| Menu | Floor plan |
|---|---|
| ![Menu editor](media/bo-menu.png) | ![Floor plan](media/bo-floor.png) |

## How it keeps selling offline

```mermaid
flowchart LR
  subgraph Store["In the store"]
    R[Registers and phones] <--> E[(Store server)]
    K[Kitchen screens] <--> E
    C[Customer screens] <--> E
    S[Kiosks] <--> E
  end
  E <-->|syncs when online| CL[(Cloud)]
  CL <--> B[Back office]
  O[Online ordering] --> CL
```

Orders, kitchen tickets and cash payments go through a small server inside the store, so they do not wait on the internet. The cloud holds the lasting record: menu changes flow down, sales flow up. The store server can be replaced and refilled from the cloud.

## Built to be trusted with money

- **Tested as a whole system.** Each release candidate is built from a clean checkout, started for real and driven through a browser. The run of 27 December 2026 passed 398 browser tests with no failures. Behind it are about 1,400 store-server tests and 1,700 cloud tests.
- **Devices are approved one by one.** A new screen shows a code that a manager confirms, and it can be removed on its own. Staff PINs are kept on the store's server.
- **Accessible.** Automated WCAG checks, large touch targets, and never colour alone to carry meaning.
- **AI is optional.** Menu import and report questions can use AI. Nothing at the register depends on it.

**Stack:** Rust and SQLite in the store, TypeScript and PostgreSQL in the cloud, React on every screen, native Android wrappers for store devices.

---

© 2026 Aaron Neece. All rights reserved. Images and text may not be reused without permission.
