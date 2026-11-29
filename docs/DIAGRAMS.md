# AutoCare UML Diagrams

> Maintained by: Enoch Kibet (architecture & class model)

This document contains the standalone UML Use Case and Class diagrams for AutoCare, grounded in the repository's routes, permission matrix ([docs/WORKSHOP-WORKFLOWS.md](WORKSHOP-WORKFLOWS.md)), payment provider layer (`src/server/payments/provider.ts`), and PostgreSQL schema (`supabase/migrations/`).

---

## 1. UML Use Case Diagram

Actors and responsibilities match the workshop permission matrix in [docs/WORKSHOP-WORKFLOWS.md](WORKSHOP-WORKFLOWS.md) and route handlers under `src/app/api/`:

- **Customer:** Registers/logs in, manages vehicles and maintenance reminders, requests garage visits, uploads/views repair photos, approves or declines itemized repair quotes, views/shares service history and downloads printable reports, and pays invoices.
- **Service Advisor:** Reviews booking requests (approve/decline), schedules repair bays and mechanics, checks in vehicles to create repair jobs, sends itemized repair quotes, manages repair steps/stages and parts usage, uploads repair photos, issues invoices, and views shared vehicle history.
- **Garage Owner:** Inherits all **Service Advisor** use cases (`FRANCHISE_OWNER` holds all advisor capabilities in `src/lib/permissions.ts`) and adds staff invitations & member management, inventory management, garage settings & bay configuration, and Paystack payout subaccount & platform subscription billing.
- **Mechanic:** Views own workshop schedule, updates assigned repair steps and job stages, records service mileage, records approved parts usage/returns, uploads repair photos, and views shared service history.
- **Payment Provider (Paystack / M-Pesa Daraja):** External secondary actor that processes invoice checkouts and STK push requests, verifies transactions, and settles garage subscriptions and subaccount payouts.

```mermaid
flowchart LR
  %% Actors
  Customer(["Customer"])
  Advisor(["Service Advisor"])
  Owner(["Garage Owner"])
  Mechanic(["Mechanic"])
  Provider(["Payment Provider<br/>(Paystack / M-Pesa)"])

  %% Actor Inheritance: Garage Owner inherits Service Advisor use cases
  Owner -. "≪inherits≫" .-> Advisor

  subgraph AutoCare["AutoCare System Boundary"]
    direction TB

    subgraph CustomerUC["Customer Use Cases"]
      UC01(["UC-01: Register & Authenticate"])
      UC02(["UC-02: Manage Vehicles & Mileage"])
      UC03(["UC-03: Request Garage Visit"])
      UC07B(["UC-07b: Approve or Decline Itemized Quote"])
      UC10(["UC-10: Pay Invoice (Paystack / M-Pesa)"])
      UC13(["UC-13: Share & View Repair Photos"])
      UC14(["UC-14: View Service History, Share Consent & Export Report"])
      UC16(["UC-16: Manage Maintenance Reminders"])
    end

    subgraph AdvisorUC["Service Advisor Use Cases (Inherited by Garage Owner)"]
      UC04(["UC-04: Review & Approve/Decline Booking Requests"])
      UC05(["UC-05: Check In Visit & Create Repair Job"])
      UC07A(["UC-07a: Send Versioned Itemized Repair Quote"])
      UC09(["UC-09: Issue Repair Invoice & View Payments"])
      UC12(["UC-12: Schedule Confirmed Visit to Bay & Mechanic"])
    end

    subgraph MechanicUC["Workshop Execution Use Cases"]
      UC06(["UC-06: Update Repair Steps, Mileage & Job Status"])
      UC08A(["UC-08a: Record Job Parts Usage & Returns"])
      UC12B(["UC-12b: View Assigned Schedule & Jobs"])
    end

    subgraph OwnerUC["Garage Owner Exclusive Use Cases"]
      UC08B(["UC-08b: Manage Inventory Stock & Prices"])
      UC11(["UC-11: Invite Staff & Manage Memberships"])
      UC12C(["UC-12c: Configure Garage Settings, Opening Hours & Bays"])
      UC15(["UC-15: Manage Platform Subscription & Payout Subaccount"])
    end
  end

  %% Customer associations
  Customer --> UC01
  Customer --> UC02
  Customer --> UC03
  Customer --> UC07B
  Customer --> UC10
  Customer --> UC13
  Customer --> UC14
  Customer --> UC16

  %% Service Advisor associations
  Advisor --> UC01
  Advisor --> UC04
  Advisor --> UC05
  Advisor --> UC06
  Advisor --> UC07A
  Advisor --> UC08A
  Advisor --> UC09
  Advisor --> UC12
  Advisor --> UC13
  Advisor --> UC14

  %% Garage Owner exclusive associations
  Owner --> UC08B
  Owner --> UC11
  Owner --> UC12C
  Owner --> UC15

  %% Mechanic associations
  Mechanic --> UC01
  Mechanic --> UC06
  Mechanic --> UC08A
  Mechanic --> UC12B
  Mechanic --> UC13
  Mechanic --> UC14

  %% External Payment Provider associations
  UC10 --> Provider
  UC15 --> Provider
```

---

## 2. UML Class Diagram

All domain classes, columns, types, and multiplicities below are derived directly from `supabase/migrations/202610240001_initial_schema.sql`, `20261026043559_paystack_billing.sql`, `20261027073932_garage_client_experience.sql`, `20261102133752_workshop_workflows.sql`, and `20261104084900_mpesa_stripe_payments.sql`, plus the payment abstraction in `src/server/payments/provider.ts`, `src/server/payments/paystack.ts`, and `src/server/payments/mpesa.ts`.

### Schema & Source Mapping

| Class | Backing Table / Source File |
| --- | --- |
| `Profile` | `public.profiles` (`202610240001_initial_schema.sql`) |
| `Vehicle` | `public.vehicles` (`202610240001_initial_schema.sql`) |
| `Membership` | `public.memberships` (`202610240001_initial_schema.sql`) |
| `Franchise` | `public.franchises` (`202610240001_initial_schema.sql`, `20261026043559_paystack_billing.sql`) |
| `Shop` | `public.shops` (`202610240001_initial_schema.sql`, `20261027073932_garage_client_experience.sql`) |
| `Booking` | `public.bookings` (`202610240001_initial_schema.sql`, `20261027073932_garage_client_experience.sql`) |
| `RepairJob` | `public.jobs` (`202610240001_initial_schema.sql`, `20261027073932_garage_client_experience.sql`, `20261102133752_workshop_workflows.sql`) |
| `RepairQuote` | `public.repair_quotes` (`20261102133752_workshop_workflows.sql`) |
| `Invoice` | `public.invoices` (`202610240001_initial_schema.sql`) |
| `Payment` | `public.payments` (`202610240001_initial_schema.sql`, `20261026043559_paystack_billing.sql`, `20261104084900_mpesa_stripe_payments.sql`) |
| `PaymentProvider` | `src/server/payments/provider.ts` |
| `PaystackPaymentProvider` | `src/server/payments/paystack.ts` |
| `MpesaPaymentProvider` | `src/server/payments/mpesa.ts` |

```mermaid
classDiagram
  direction TB

  class Profile {
    +uuid id PK
    +text email UK
    +text first_name
    +text last_name
    +text phone_encrypted
    +text phone_search_hash UK
    +text global_role
    +boolean is_active
    +timestamptz created_at
    +timestamptz updated_at
  }

  class Vehicle {
    +uuid id PK
    +uuid owner_id FK
    +text registration
    +text vin_encrypted
    +text make
    +text model
    +integer year
    +text color
    +integer mileage_km
    +timestamptz created_at
    +timestamptz updated_at
  }

  class Membership {
    +uuid id PK
    +uuid user_id FK
    +uuid franchise_id FK
    +uuid shop_id FK
    +text role
    +boolean is_active
    +timestamptz created_at
    +timestamptz updated_at
  }

  class Franchise {
    +uuid id PK
    +text name
    +text slug UK
    +text status
    +text email
    +text phone_encrypted
    +text registration_number
    +text logo_url
    +uuid owner_id FK
    +text paystack_subaccount_code UK
    +timestamptz created_at
    +timestamptz updated_at
  }

  class Shop {
    +uuid id PK
    +uuid franchise_id FK
    +text name
    +text slug
    +text email
    +text phone_encrypted
    +text address
    +text county
    +numeric latitude
    +numeric longitude
    +text timezone
    +integer booking_capacity
    +boolean is_active
    +boolean accepts_bookings
    +jsonb opening_hours
    +timestamptz created_at
    +timestamptz updated_at
  }

  class Booking {
    +uuid id PK
    +text reference UK
    +uuid franchise_id FK
    +uuid shop_id FK
    +uuid customer_id FK
    +uuid vehicle_id FK
    +uuid service_id FK
    +text status
    +timestamptz scheduled_at
    +text customer_notes
    +text internal_notes
    +text decision_note
    +timestamptz created_at
    +timestamptz updated_at
  }

  class RepairJob {
    <<public.jobs>>
    +uuid id PK
    +text reference UK
    +uuid franchise_id FK
    +uuid shop_id FK
    +uuid booking_id FK,UK
    +uuid customer_id FK
    +uuid vehicle_id FK
    +uuid assigned_mechanic_id FK
    +uuid current_quote_id FK
    +text status
    +integer odometer_in_km
    +timestamptz promised_at
    +timestamptz completed_at
    +numeric estimate_amount
    +text estimate_note
    +timestamptz created_at
    +timestamptz updated_at
  }

  class RepairQuote {
    +uuid id PK
    +uuid job_id FK
    +integer version
    +text status
    +numeric total
    +text note
    +uuid created_by FK
    +uuid decided_by FK
    +timestamptz decided_at
    +timestamptz created_at
  }

  class Invoice {
    +uuid id PK
    +text number UK
    +uuid franchise_id FK
    +uuid shop_id FK
    +uuid customer_id FK
    +uuid job_id FK,UK
    +text status
    +numeric subtotal
    +numeric tax_amount
    +numeric total_amount
    +numeric amount_paid
    +text currency
    +timestamptz issued_at
    +timestamptz due_at
    +timestamptz created_at
    +timestamptz updated_at
  }

  class Payment {
    +uuid id PK
    +text reference UK
    +uuid franchise_id FK
    +uuid shop_id FK
    +uuid customer_id FK
    +uuid invoice_id FK
    +text provider
    +text provider_reference UK
    +text status
    +numeric amount
    +text currency
    +text failure_reason
    +timestamptz paid_at
    +text checkout_url
    +boolean is_test
    +text mpesa_checkout_id UK
    +timestamptz created_at
    +timestamptz updated_at
  }

  class PaymentProvider {
    <<interface>>
    +PaymentProviderName name
    +initiatePayment(input: InitiatePaymentInput) Promise~InitiatePaymentResult~
    +verifyPayment(reference: string) Promise~VerifyPaymentResult~
  }

  class PaystackPaymentProvider {
    +PaymentProviderName name = "PAYSTACK"
    +initiatePayment(input: InitiatePaymentInput) Promise~InitiatePaymentResult~
    +verifyPayment(reference: string) Promise~VerifyPaymentResult~
  }

  class MpesaPaymentProvider {
    +PaymentProviderName name = "MPESA"
    +initiatePayment(input: InitiatePaymentInput) Promise~InitiatePaymentResult~
    +verifyPayment(reference: string) Promise~VerifyPaymentResult~
  }

  %% Core Multiplicities from Migrations
  Profile "1" --> "1..*" Vehicle : owns (owner_id)
  Profile "1" --> "1..*" Membership : holds (user_id)
  Franchise "1" --> "1..*" Shop : has branches (franchise_id)
  Franchise "1" --> "1..*" Membership : scopes staff (franchise_id)
  Shop "0..1" --> "0..*" Membership : assigns branch (shop_id)
  Booking "1" --> "0..1" RepairJob : creates (booking_id)
  RepairJob "1" --> "1..*" RepairQuote : versioned quotes (job_id)
  RepairJob "1" --> "0..1" Invoice : billed by (job_id)
  Invoice "1" --> "1..*" Payment : settled via (invoice_id)

  %% Additional Foreign Key Associations
  Profile "1" --> "0..*" Booking : requests (customer_id)
  Vehicle "1" --> "0..*" Booking : serviced in (vehicle_id)
  Shop "1" --> "0..*" Booking : receives (shop_id)
  Membership "0..1" --> "0..*" RepairJob : assigned mechanic (assigned_mechanic_id)

  %% PaymentProvider Interface Realization
  PaymentProvider <|.. PaystackPaymentProvider : implements
  PaymentProvider <|.. MpesaPaymentProvider : implements
  Payment ..> PaymentProvider : processed by
```
