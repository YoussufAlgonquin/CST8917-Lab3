# FleetBook — Vehicle Booking with Service Bus, Logic Apps & Functions

CST8917 Lab 3. A customer submits a booking through `client.html`, which sends it to a Service Bus queue. A Logic App picks it up, calls an Azure Function to check fleet availability and calculate pricing, then branches: confirmed bookings get a confirmation email, rejected bookings get a rejection email. Both branches publish the result to a Service Bus topic with filtered subscriptions routing confirmed/rejected messages separately.

## Architecture

```
client.html --POST--> booking-queue --> Logic App (process-booking)
                                              |
                                              v
                                    Azure Function (check-booking)
                                              |
                                     confirmed / rejected?
                                        /              \
                          Send confirmation email   Send rejection email
                          Publish (label=confirmed)  Publish (label=rejected)
                                        \              /
                                     booking-results topic
                                        /              \
                              confirmed-sub          rejected-sub
```

## Repo Contents

| File | Purpose |
|---|---|
| `function_app.py` | Azure Function — evaluates bookings against fleet data and calculates pricing |
| `requirements.txt` | Python dependencies |
| `test-function.http` | REST Client test requests (8 test cases) |
| `client.html` | FleetBook web app for submitting/tracking bookings |
| `local.settings.example.json` | Settings template (copy to `local.settings.json` for local dev — never commit real keys) |
| `host.json` | Azure Functions host configuration |

## Setup

### 1. Azure Function (local)

```bash
python -m venv .venv
source .venv/Scripts/activate   # or .venv/bin/activate on macOS/Linux
python -m pip install -r requirements.txt
cp local.settings.example.json local.settings.json
func start
```

Test with `test-function.http` (VS Code REST Client extension) against `http://localhost:7071/api/`.

### 2. Azure resources

Provisioned via Azure CLI:

- Resource group: `rg-serverless-lab3` (Canada Central)
- Service Bus namespace (Standard tier) with:
  - Queue: `booking-queue`
  - Topic: `booking-results`
  - Subscriptions: `confirmed-sub` (filter `sys.label = 'confirmed'`), `rejected-sub` (filter `sys.label = 'rejected'`)
- Function App (Python 3.12, Linux, Consumption) — deployed with `func azure functionapp publish <app-name> --python`
- Logic App (Consumption) `process-booking` — deployed via ARM template with:
  - Service Bus trigger on `booking-queue`
  - Compose (base64 decode) + Parse JSON steps
  - Azure Function call to `check-booking`
  - Parse JSON on the function response (nullable `vehicleId`/`estimatedPrice` for rejections)
  - Condition on `status == 'confirmed'`, branching to email + topic-publish actions on each side

### 3. Web client

Open `client.html` in a browser. Fill in the Service Bus namespace name and SAS primary key (Portal → Service Bus namespace → Shared access policies → RootManageSharedAccessKey), then submit a booking. The client polls `confirmed-sub`/`rejected-sub` for results.

### 4. Outlook.com connector

The Logic App's `Send an email (V2)` actions use the Outlook.com connector, which requires an interactive OAuth sign-in — this is done once in the Logic App designer (Portal → Logic App → the `outlook` connection → Authorize) and cannot be scripted.

## Demo Video

[Demo Link](https://youtu.be/EeBBYgAsEv8)


## Academic Integrity

Claude code was used for the documentation/explanation of the lab including but not limited to: Code comments and the README file. 