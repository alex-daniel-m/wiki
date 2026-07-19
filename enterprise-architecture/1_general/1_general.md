---
title: "Solution Architecture - General"
author: "AlexD_"
toc: true
toc-depth: 3
numbersections: true
geometry:
    - left=2cm
    - right=2cm
    - top=2cm
    - bottom=2cm
---

\newpage

# BSS: Business Support Systems

## The front office

**BSS** deals with the business and customer-facing side of a telecom operator. If it involves a customer, a transaction, or a revenue stream, it falls under **BSS**.

## Key functions of BSS

- **Custmer Relation Ship Management (CRM):** Managing customer profiles, support tickets and interactions.

- **Order Management:** Taking a customer's order for a new phone or plan and initiating the setup process.

- **Product Management:** Creating and managing different tariff plans, discounts, and product bundles.

# OSS: Operating Support Systems

## The Back Office

**OSS** deals with the technical side, the actual telecommunication network, equipment and software. If it involves wires, cell towers, servers, or data traffic, it falls under **OSS**.

## Key functions of OSS

- **Network Inventory Management:** Keeping track of all physical assets (routers, cables, cell, towers) and logical assets (IP Addresses, phone numbers).

- **Network Monitoring & Assurance:** Watching the network in real time to detect outages, fix glitches, and ensure service quality.

- **Fulfillment & Provisioning:** Activating a service on the network (e.g., flipping a digital switch to give a specific SIM card access to 5G).

- **Field Service Management:** Dispatching technicians to fix physical issues on the ground.

# How They work together (BSS/OSS)

**BSS** and **OSS** cannot live in silos: they are deeply integrated. When a system is working smoothly, it is often referred to as a **BSS/OSS** architecture.

Here is a real-world example of how they interact when you buy a new phone plan:

- **BSS Step:** You go to a telecom website, select 5G plan, and enter your credit card info. The BSS handles your order, processes the payment, and creates your account.

- **The Bridge:** The BSS sends a command to the OSS saying, "Hey, account #12345 just bought a 5G plan. Please give them network access".

- **OSS Step:** The OSS configures the network, provisioning your SIM card, and ensures your phone connects to the nearest 5G tower.

- **The Loop:** If the OSS detects you are using data, it sends that usage data back to the BSS so the BSS can accurately calculate your next monthly bill.

With de rise of 5G, cloud computing, and eSIMs, the line between **BSS** and **OSS** is blurring even further, requiring these systems to communicate in real-time to instantly active and manage complex digital services.

# Common Telecom Billing Terms

Here are the common telecom billing terms and what they mean in English:

## Prorate (verb)

- **Meaning:** To calculate a charge proportionally based on partial based on partial usage of period.

- **Example:** The system will prorate the monthly fee because the service was activated mid-cycle.

## Proration (noun)

- **Meaning:** The process or result of calculating a proportional charge.

- **Example:** Proration was applied to the first invoice.

## Prorated Charge

- **Meaning:** A charge that has been calculated proportionally.

- **Example:** The customer received a prorated charge of $12.50.

## MRC (Monthly Recurring Charge)

- **Meaning:** A reurring fee charged every billing cycle, usually monthly.

- **Example:** The mobile plan has an MRC of $30.

## NRC (Non-Recurring Charge)

- **Meaning:** A one-time charge that is not billed repeatedly.

- **Example:** The installation fee is an NRC.

## OCC (One-Time Charge)

- **Meaning:** Another common term for a one-time fee. In many companies, OCC and NRC are used interchangeably.

- **Example:** SIM activation generates an OCC.

## Bill Cycle / Billing Cycle

- **Meaning:** The recurring interval used to generate invoices.

- **Example:** The customer's billing cycle runs from the 1st to the 30th of each month.

## Billing Period

- **Meaning:** The specific time span covered by a bill.

- **Example:** The billing period is June 1 through June 30.

## Invoice

- **Meaning:** The bill sent to the customer requesting payment.

- **Example:** The invoice was generated on June 30.

## Charge

- **Meaning:** A monetary amount billed to the customer.

- **Example:** A roaming charge was added to the invoice.

## Recurring Charge

- **Meaning:** A charge that repeats every cycle.

- **Example:** The subscription fee is a recurring charge.

## Credit

- **Meaning:** A negative amount that reduces what the customer owes.

- **Example:** The customer received a credit due to a service outage.

## Adjustment

- **Meaning:** A manual or automated correction applied to billing.

- **Example:** A billing adjustmend was issued.

# SKU (Stock Keeping Unit)

To truly understand **SKU (Stock Keeping Unit)**, we have to look at it through two lenses: its traditional home in supply chain management, and its complex adaptation inside moderm telecom architectures.

_**[Look at]** -> Pharsal Verb -> **1.** Turn your eyes in the direction of an object, person or scene to see it. **2.** We often use "look at" when a professional needs to check something to see if there is a problem, or when you need to review a document._

_**[Lens]** -> Plural "lenses" -> In a technology context, they are using the word metaphorically. They do not mean physical camera or lenses or glasses. Instead, a "lens" means a perspective, filter, or specific way of analyzing a problem._

## The Logistics Business Foundation

In core logistics, a SKU is a unique alphanumeric code assigned to a distinct product to track inventory.

|**Field**|**Value**|
|---------|---------|
|Brand/Type|APL|
|Model|IP15|
|Color|BLK|
|Capacity|128GB|

- **Granular Specificity:** Every single variation gets its own SKU. If an IPhone has 5 colors and 3 storage sizes, that sigle phone requires 5 x 3 = 15 unique SKUs.

- **Operational Purpose:** The SKU is the source of truth for the warehouse management system (WSM) and ERP (like SAP or Oracle). It answers: Where is it on the shelf? How many do we have left? When do we need to reorder?

- **Physical Attributes:** In logistics, a SKU is always linked to physical properties like weight, dimensions, and barcoding (UPC/ENA).

_**[Shelf]** -> **1.** In logistics technology context, it takes on a highly specific, technical meaning. It refers to finding the exact location address or slot coordinate within a digital database. **2.** It refers to a flat, horizontal surface, usually made of wood, glass, or metal._


