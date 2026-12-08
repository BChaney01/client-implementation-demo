# WMS Integration & API Payload Samples

This folder contains sample integration messages demonstrating how order and fulfillment data flows between upstream e-commerce/ERP platforms and a Warehouse Management System (WMS).

## Included Payloads
* **`wms-order-payload.json`**: Inbound REST API JSON payload triggering warehouse picking and packing workflows.
* **`wms-shipment-confirmation.xml`**: Outbound XML confirmation sent upon order completion with carrier tracking and package weight.

## Field-Level Data Mapping

| Business Field | Inbound JSON Path | Outbound XML Tag | Validation Rule |
| :--- | :--- | :--- | :--- |
| **Order ID** | `order.orderId` | `<OrderId>` | Required; must match upstream ERP order ID |
| **Item SKU** | `order.lineItems[].sku` | `<SKU>` | Required; must exist in active WMS item master |
| **Quantity** | `order.lineItems[].quantityOrdered` | `<QuantityShipped>` | Must be integer > 0 |
| **Postal Code** | `order.shipTo.postalCode` | *N/A (Validated pre-ship)* | Required 5-digit or 9-digit ZIP for carrier label generation |

## Sample UAT & Troubleshooting Scenarios
1. **Missing SKU Error:** If `sku` in the inbound JSON is not yet configured in the WMS item master, the order fails validation and queues for analyst review before reaching the pick floor.
2. **Label Generation Failure:** If `postalCode` is null or malformed, carrier rate-shopping rejects the shipment request at the packing station.
3. **Short-Ship Exception:** If `QuantityShipped` in the outbound XML is less than `quantityOrdered`, the ERP triggers a backorder or inventory cycle-count audit.
