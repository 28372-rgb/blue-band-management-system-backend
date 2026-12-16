# Study guide - Blue Band Management System (Karengera Fred, 28372)

This file is NOT part of the repository. Read it before the live demo: the lecturer picks three requirements at
random, you run them in Postman (one success, one error) and explain your code in one or two sentences.
"Code you cannot explain scores 0", so make sure every sentence below makes sense to you.

Note on the rules: the updated paper allows AI tools but says the work must not look AI generated. The code in the repository now uses short
plain comments in the same style as your clinic project. The real protection is the live demo: read this guide, run every request yourself and
change anything you would write differently, so the code is truly yours.

## 1. The clinic -> Blue Band map (same architecture, new names)

| Clinic | Blue Band | Role |
|---|---|---|
| Patient | **Retailer** | who the work is done for (business key `shopCode`, like `ssNumber`) |
| Doctor | **Distributor** | who handles it; owns the many-to-many and the warehouse link |
| Specialization | **ProductLine** | many-to-many with the distributor (inverse side, `@JsonIgnore`) |
| Office | **Warehouse** | where a distributor is assigned (`@ManyToOne` on the distributor; the warehouse knows nothing about it) |
| Appointment | **SupplyOrder** | dated transaction with a status |
| Prescription | **StockBatch** | only for a finished order (DELIVERED / COMPLETED) |
| AppointmentStatus | **SupplyStatus** | same state machine |

Layers: **controller** (path + HTTP status) -> **service** (rules, returns a String message / List / Optional)
-> **repository** (Spring Data) -> **domain** (entities). Identical to the clinic.

## 2. Concepts you must be able to explain

- **Owning vs inverse side.** `Distributor.productLines` has `@JoinTable` = owner: the link rows are written when you change
  *its* list and save the Distributor (D3). `ProductLine.distributors` is `mappedBy` = read-only mirror, `@JsonIgnore` so the JSON
  does not loop (product line -> distributors -> product lines ...). `Warehouse` has no back-reference at all.
- **`@ManyToOne` = a foreign key column** (`warehouse_id`, `retailer_id`, `distributor_id`, `supply_order_id`).
- **`@Enumerated(EnumType.STRING)`** stores `"PLACED"` not `0`, so reordering the enum never corrupts data.
- **`@Transient` fields** (`warehouseNumber`, `productLineIds`, `retailerId`, `distributorId`) are NOT columns; they only let the
  JSON body carry ids that the service converts to real objects (same trick as `Doctor.officeNumber`).
  `@JsonProperty(access = WRITE_ONLY)` keeps them out of responses.
- **DERIVED vs JPQL.** DERIVED = Spring builds the query from the method NAME. JPQL = you write `@Query` with entity/field names
  (never table/column names). Using the wrong kind scores 0.
- **Collections need a JOIN, single relations use a dot.** `JOIN d.productLines p` (C1) but `b.supplyOrder.retailer.shopCode` (E2).
- **`@Modifying` + `@Transactional`** for UPDATE/DELETE queries; they return the number of rows changed (F2).
- **`@Transactional` on D3** keeps the lazy `productLines` list usable inside the method.
- **Services return Strings, controllers decide the HTTP status** with `if/else` on the message.
- **Boot property** `ddl-auto=update` lets Hibernate create/alter the tables; `show-sql=true` prints the SQL (use it when a query returns nothing).

## 3. Requirement by requirement (what to say in the demo)

| ID | Where | One-two sentence explanation | Error case to show |
|----|-------|------------------------------|--------------------|
| A1 | `domain/*` | Five entities + enum with the exact annotations; Hibernate created 7 tables incl. `distributor_product_line`. | - |
| A2 | `*Controller` / `*Service` | Standard CRUD; save -> 201, unknown id -> 404 with the "does not exist" message. | get/update/delete unknown id -> 404 |
| B1 | `RetailerRepository.findByOwnerNameIgnoreCaseOrderByShopNameAsc` | DERIVED: `IgnoreCase` ignores letter case, `OrderBy...Asc` sorts by shopName. | no match -> `[]` |
| B2 | `SupplyOrderRepository.findByStatusOrderByOrderDateAsc` | DERIVED with the enum as parameter; earliest date first. | - |
| B3 | `findByOrderDateBetweenOrderByOrderDateAsc` | DERIVED `Between` is inclusive on both ends; controller parses the Strings with `LocalDate.parse`. | - |
| C1 | `DistributorRepository.findByProductLineName` | JPQL JOIN through the many-to-many; `LOWER(...) LIKE` so `original` matches `Blue Band Original`; `DISTINCT` avoids repeats. | - |
| C2 | `WarehouseRepository.findFreeWarehouses` | `NOT EXISTS` subquery: no distributor points to this warehouse. | - |
| C3 | `ProductLineRepository.findUnusedProductLines` | `p.distributors IS EMPTY` (not a count). | - |
| C4 | `RetailerRepository.findRetailersByDistributorId` | `SELECT DISTINCT o.retailer FROM SupplyOrder o WHERE o.distributor.id = ...` lists each retailer once. | unknown distributor -> 404 |
| D1 | `SupplyOrderService.saveSupplyOrder` | Rejects past dates (400), rejects a second non-cancelled order of the distributor that day via `existsByDistributorAndOrderDateAndStatusNot` (409), always sets PLACED. | past date 400, busy day 409 |
| D2 | `SupplyOrderService.changeStatus` | Compares enums with `==`: PLACED->DISPATCHED/CANCELLED, DISPATCHED->DELIVERED/CANCELLED, final otherwise; PUT never touches the status. | DELIVERED->PLACED 400, unknown 404 |
| D3 | `DistributorService.addProductLine` | Adds to the owner's list (keeps the old ones), saves the Distributor. | duplicate 409, unknown ids 404 |
| D4 | `DistributorService.changeWarehouse` | `existsByWarehouseAndIdNot` = is the warehouse used by SOMEONE ELSE? If not, assign; old warehouse is free automatically (C2 shows it). | taken 409, unknown 404 |
| E1 | `StockBatchService.saveStockBatch` | Loads the order, requires DELIVERED, sets `receivedDate = today`, links the order. | not delivered 400, unknown 404 |
| E2 | `StockBatchRepository.findHistoryByShopCode` | JPQL navigating `b.supplyOrder.retailer.shopCode`, `ORDER BY receivedDate DESC`. | none -> `[]` |
| E3 | `StockBatchService.deleteStockBatch`, `SupplyOrderService.deleteSupplyOrder` | `existsBySupplyOrder` blocks deleting an order that still has batches. | order with batches 409, batch unknown 404 |
| F1 | `countSupplyOrdersByStatus` | `GROUP BY status` + `COUNT`; statuses with zero rows simply do not appear. | - |
| F2 | `cancelDistributorOrdersForDay` | ONE `UPDATE` JPQL, `@Modifying`, `@Transactional`, skips DELIVERED, returns the row count. | - |
| Bonus | `DashboardService`, `SupplyOrderController.getSupplyOrdersPage` | `LinkedHashMap` of counts reusing C2; `PageRequest.of(page, size, Sort.by(...))` built in the controller. | - |

## 4. Choices I made where the paper is open (know them, they may be asked)

1. **C1 uses `LIKE '%name%'`**, not `=`: the paper's example `?name=original` must find `Blue Band Original`.
2. **F2 follows the paper literally**: it excludes only DELIVERED orders, so an already CANCELLED order of that day is set to
   CANCELLED again and is counted in the number. If you prefer the count to include only real changes, add
   `AND o.status <> ...CANCELLED` to the query in `SupplyOrderRepository`.
3. **Extra safety (not in the paper):** duplicate `shopCode` / `warehouseNumber` -> 409; unknown retailer/distributor id when saving an
   order -> 404; deleting a distributor/retailer that has orders, or a warehouse that is occupied -> 409 instead of a database error;
   a distributor cannot be saved into a warehouse another distributor already uses.
4. **Seed data and rule D1 collide:** once D1 exists you cannot enter past dates or DELIVERED orders through `/save`. So the Postman
   Step 0 seeds with dates relative to today and moves orders along with the D2 endpoint, and `seed/seed-data.sql` gives the exact
   dates of the paper (2026-10-20 ...). Use ONE of them.
5. **Bad date text** (`start=abc`) gives a 500 because the paper forbids try/catch.

## 5. What was checked, and what is still yours to do

Checked here: the project compiles against the real Spring Boot 4.1.1 / Hibernate 7 libraries; every repository was created by
Spring Data against the entity model (all derived queries and all JPQL parsed successfully); the PostgreSQL schema Hibernate generates
has the 7 tables, the join table, the foreign keys, the unique `shop_code` and the status check.

**Not done here:** I could not start PostgreSQL, so the API was never run end to end and the Postman collection was never executed.
Your first run is the real test:
1. create the `blueband` database, set your password in `application.properties`, `./mvnw spring-boot:run`;
2. import the collection and run **Step 0**, then each part in order - every request has a status-code test, red = look at it;
3. fix anything you see, then rehearse two or three requirements per part out loud.

## 6. Submission checklist (from the paper)

- Public GitHub repository named `blue-band-management-system-backend` containing this folder's contents (README with your names,
  ID, project name and run steps is included).
- `blue-band-management-system-midterm.postman_collection.json` at the repo root (included). If you change requests in Postman,
  re-export it with the same name.
- Last commit before the deadline; send the repository link to the lecturer.
  ```bash
  cd blue-band-management-system-backend
  git init && git add . && git commit -m "Blue Band Management System mid-term"
  git branch -M main
  git remote add origin https://github.com/<your-user>/blue-band-management-system-backend.git
  git push -u origin main
  ```
