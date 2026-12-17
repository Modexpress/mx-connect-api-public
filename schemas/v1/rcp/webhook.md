# Modexpress MX Connect Receipt Orders v1 Webhook configuration

**Webhook "Receipt Orders"**

The Modexpress Receipt Orders webhook allows you to stay informed about order status changes. When the `rcp.status.update` event is triggered and you have subscribed to this event update, we&#39;ll send a `HTTP POST` payload to the webhook&#39;s configured URL. The webhook payload for receipt orders contains the following properties:

| **Key**                       | **Type** | **Description**                                                                      |
| ----------------------------- | -------- | ------------------------------------------------------------------------------------ |
| action                        | string   | The specific activity that triggered the event which defaults to order.status.update |
| payload                       | object   | Container for the payload                                                            |
| payload.Id                    | string   | The id of the order for which the status was updated                                 |
| payload.Type                  | string   | Designation of the order type: either `PURCHASE` or `RETURN`                         |
| payload.ProcessingStatus      | object   | Container for the receipt order status detail information                            |
| payload.ProcessingStatus.Id   | string   | The status Id (see table below)                                                      |
| payload.ProcessingStatus.Name | string   | The receipt order status description                                                 |

---

**Processing status Id field values**

| **Processing status Id**  | **Name**    | **Description** |
| --------------------------| ----------- |------------------
| N                         | New         | New, not yet started
| I                         | In Progress | In progress, receipt has started
| C                         | Closed   | Closed, receipt has been closed

---

**Webhook payload example**

```json
{
  "action": "rcp.status.update",
  "payload": {
    "Id": "123456",
    "Type": "PURCHASE",
    "ProcessingStatus": {
      "Id": "I",
      "Name": "In progress"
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

You can subscribe to outbound order status update events. This webhooks can be registered on the test and production server. Please contact your Modexpress representative to register your webhook URL and secret (Bearer token).
