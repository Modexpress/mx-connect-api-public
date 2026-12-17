# Modexpress MX Connect Outbound Orders Webhook configuration

**Webhook "Outbound Orders"**

The Modexpress Outbound Orders webhook allows you to stay informed about order status changes. When the `shp.status.update` event is triggered and you have subscribed to this event update, we&#39;ll send a `HTTP POST` payload to the webhook&#39;s configured URL. The webhook payload for outbound orders contains the following properties:

| **Key**                       | **Type** | **Description**                                                                      |
| ----------------------------- | -------- | ------------------------------------------------------------------------------------ |
| action                        | string   | The specific activity that triggered the event which defaults to order.status.update |
| payload                       | object   | Container for the payload                                                            |
| payload.Id                    | string   | The id of the order for which the status was updated                                 |
| payload.ProcessingStatus      | object   | Container for the order status detail information                                    |
| payload.ProcessingStatus.Id   | string   | The status Id (see table below)                                                      |
| payload.ProcessingStatus.Name | string   | The order status description                                                         |

---

**Status field values**

| **Processing status Id**  | **Name**    |
| --------------------------| ----------- |
| N                         | New         |
| I                         | In progress |
| R                         | Released    |
| K                         | Picked      |
| P                         | Packed      |
| S                         | Shipped     |
| C                         | Cancelled   |

---

**Webhook payload example**

```json
{
  "action": "shp.status.update",
  "payload": {
    "Id": "123456",
    "ProcessingStatus": {
      "Id": "I",
      "Name": "In progress"
    }
  }
}
```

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

**Testing**

To verify if the implementation of your webhook is set up correctly, you should place a new order via a Modexpress SalesKit API shp `POST` request. Upon receipt, the order status will be initialized with `New`. The status will automatically be set to `In progress` once the request is successfully processed. This update triggers a webhook event.
