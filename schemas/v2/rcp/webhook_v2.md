# Modexpress MX Connect Receipt Orders v2 Webhook configuration

**Webhook "Receipt Orders"**

We are introducing a **new webhook variant** alongside the current version. The new webhook uses the `rcp.phase.update` action instead of `rcp.status.update`. We **strongly advise using the new version**, as the old webhook may not provide sufficient detail about the receipt status. For example, an order may be reported as closed while customs activities are still pending. In such cases, stock might not yet be available for ordering, which could result in rejected orders due to unavailable inventory.

---

**Webhook Payload**

The Modexpress Receipt Orders webhook allows you to stay informed about order status changes. When the `rcp.phase.update` event is triggered and you have subscribed to this event, we’ll send a `HTTP POST` payload to your configured webhook URL. The webhook payload for receipt orders contains the following properties:

| **Key**                       | **Type** | **Description**                                                                      |
| ----------------------------- | -------- | ------------------------------------------------------------------------------------ |
| action                        | string   | The specific activity that triggered the event. New version uses `rcp.phase.update`  |
| payload                       | object   | Container for the payload                                                            |
| payload.Id                    | string   | The id of the order for which the status was updated                                 |
| payload.Type                  | string   | Designation of the order type: either `PURCHASE` or `RETURN`                         |
| payload.ProcessingStatus      | object   | Container for the receipt order status detail information                            |
| payload.ProcessingStatus.Id   | number   | The numeric status Id (see table below)                                              |
| payload.ProcessingStatus.Name | string   | The receipt order status description                                                 |

---

**Processing status Id field values**

| **Processing status Id** | **Name**                           | **Description**                                                                 |
|--------------------------|------------------------------------|---------------------------------------------------------------------------------|
| 10                       | Concept order                      | Initial draft of the order                                                      |
| 12                       | Concept, shipment assigned         | Shipment has been assigned to the concept order                                |
| 20                       | New order                          | Order has been created and registered                                          |
| 22                       | New order, shipment assigned       | Shipment has been assigned to the new order                                    |
| 30                       | Unloading requested                | Request for unloading has been sent                                            |
| 32                       | Unloading in progress              | Goods are currently being unloaded                                             |
| 34                       | Unloading report sent to customs   | Report of unloading has been sent to customs authorities                       |
| 36                       | Unloading completed                | Unloading has finished                                                         |
| 40                       | Awaiting receiving                 | Waiting to begin receiving process                                             |
| 42                       | Receiving in progress              | Items are currently being received                                             |
| 44                       | Receiving completed                | All goods have been successfully received                                      |
| 50                       | Processing declaration             | Customs declaration is being processed                                         |
| 52                       | Declaration accepted               | Customs declaration has been accepted                                          |
| 54                       | Awaiting customs clearance         | Waiting for customs to release the goods                                       |
| 60                       | Goods released                     | Goods have been cleared by customs                                             |
| 62                       | Goods released, customer notified  | Goods released and customer has been informed                                  |

---

**Webhook payload example (new version)**

```json
{
  "action": "rcp.phase.update",
  "payload": {
    "Id": "123456",
    "Type": "PURCHASE",
    "ProcessingStatus": {
      "Id": 42,
      "Name": "Receiving in progress"
    }
  }
}
```

---

---

**Delivery and retries**

Each event is delivered as a single `HTTP POST` to your configured URL. Your endpoint
must respond with a `2xx` status code to acknowledge receipt.

A delivery is treated as **failed** when:

- the response status is anything outside `2xx` — this includes `4xx` (e.g. `401`, `404`)
  as well as `5xx`;
- the request times out. The timeout is **15 seconds per attempt**, including connection
  setup. If no response is received within that time, the attempt counts as failed;
- the connection cannot be established (DNS resolution, SSL/TLS, connection refused).

Redirects are followed. The status returned after the final redirect is the one that counts.

A failed delivery is retried on the schedule below. Each interval is measured from the
previous attempt:

| Attempt     | Delay since previous attempt | Time since first attempt |
| ----------- | ---------------------------- | ------------------------ |
| 1 (initial) | –                            | 0                        |
| 2           | 1 minute                     | 1 minute                 |
| 3           | 5 minutes                    | 6 minutes                |
| 4           | 30 minutes                   | 36 minutes               |
| 5           | 1 hour                       | 1 hour 36 minutes        |
| 6           | 6 hours                      | 7 hours 36 minutes       |
| 7           | 12 hours                     | 19 hours 36 minutes      |

This gives **7 attempts in total**: the initial delivery plus 6 retries, with the final
attempt approximately 19.5 hours after the first. If the final attempt also fails, no
further attempts are made and the webhook is marked as failed.

A retried delivery repeats the original payload unchanged. Your endpoint should therefore
be idempotent and handle a repeated event without side effects.

---

**Configuration**

You can subscribe to inbound order phase update events. These webhooks can be registered on both the test and production environments. Please contact your Modexpress representative to register your webhook URL and authentication token (Bearer token).
