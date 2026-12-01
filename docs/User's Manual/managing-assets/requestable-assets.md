---
title: Requestable Items
excerpt: Request inventory, reserve it for a date, and fulfill checkout requests
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Use **Requestable Items** to ask for equipment, supplies, or a software license. Requests go to **Pending Requests**, where someone with checkout permission can review and fulfill them.

## What users can request

| Tab | What you're asking for |
| --- | --- |
| **Assets** | A specific tagged item, such as a particular loaner laptop. |
| **Asset Models** | One or more assets of a particular model. The person fulfilling the request picks which units to check out. |
| **Accessories**, **Consumables**, and **Components** | A quantity of a stocked item, such as keyboards, toner, or memory modules. |
| **Licenses** | A software license you need to use. |

To make a record available for requests, edit it and enable **Requestable**. On an asset model, the setting is **Users may request this model**.

## Request an item

1. Open **Requestable Items** in the sidebar and choose the item's tab.
2. Select **Request**. Enter the quantity if the form shows **QTY**. Use **Start Date**, **End Date**, or both if you need the item for specific dates. Add **Notes** if the person fulfilling it needs more context.
3. Select **Request** to submit. To review or cancel an open request, choose **My Requests** from your account menu and select **Cancel** next to the request you no longer need.

For example, if you need a laptop for a workshop, include the dates and your pickup plans. The request goes into the queue when you submit it. Checkout happens when someone fulfills it.

## Fulfill a request

Open **Pending Requests** in the sidebar. The queue is scoped to your checkout permissions and company access. Review the requester, requested quantity, and dates. Use the table's column picker to show **Notes** if you need them.

- Select **Checkout** on the request. Review the prefilled details and confirm the checkout. For a component, choose the asset that will receive it.
- For an asset model, select an available asset of that model. Each checkout fulfills one unit, so repeat for any units still pending.
- For a software license, checkout assigns an available seat.
- Open a reservation in the [Calendar](doc:getting-started#dashboard-and-calendar) to go directly to the checkout or model fulfillment screen. Dated requests appear there while pending and drop off when fully fulfilled or canceled.
- To cancel multiple requests, select the rows in **Pending Requests** and choose **Cancel this item request**.

### Fulfill multiple requests

When two or more requests are open for the same accessory, component, consumable, license, or asset model, use **Fulfill Multiple** in **Pending Requests**. Select the rows you can fulfill, review the quantity or target asset for each row as applicable, and select **Checkout**. Unselected rows and partly fulfilled quantities stay pending.

If you have permission to update an accessory, component, or consumable, use **Adjust Quantity** in **Pending Requests** to replenish it when more stock comes in.
