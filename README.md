# LaserCalc — Laser Job Costing Calculator

A lightweight Windows desktop app for calculating the true cost of laser cutting and engraving jobs. Enter your material, electricity, and profit details and get an instant cost breakdown.

---

## Installation

Download the latest release from the [Releases page](../../releases):

| File | Use |
|---|---|
| `Laser Job Costing_x64-setup.exe` | Standard installer — recommended for most users |
| `Laser Job Costing_x64_en-US.msi` | MSI installer for IT / enterprise deployment |
| `Laser Job Costing_x64_portable.zip` | No installation — unzip and run |

**Requirements:** Windows 10 (1803+) or Windows 11, 64-bit. WebView2 is required and is pre-installed on most up-to-date Windows machines.

---

## How to Use

### 1. Set Your Currency

At the top of the app, select your local currency from the dropdown. All cost fields and results will update to use that currency symbol.

Supported: BDT, USD, EUR, GBP, INR, AED, SAR, MYR, SGD.

---

### 2. Material

This section calculates how much of your sheet material the job consumes.

**Sheet / Board dimensions**
- Select your unit of measurement (cm, mm, inches, or feet).
- Enter the full **Length** and **Width** of the material sheet you are cutting from.
- Enter the **Cost of the whole sheet** — what you paid for the entire board.

**Work area**
- Select the unit for the job dimensions (can be different from the sheet unit).
- Enter the **Length** and **Width** of a single cut piece.
- Enter the **Quantity** — how many pieces you are cutting from this job.

The app calculates the total work area as a proportion of the sheet and charges you only for the material you actually use.

> **Example:** A 60 × 40 cm acrylic sheet costs BDT 500. You are cutting 5 pieces each 10 × 10 cm. The app calculates those 5 pieces use 500 cm² out of 2400 cm² (≈ 20.8%), so material cost = BDT 104.

---

### 3. Electricity

This section calculates the power cost of running the machine for the job.

| Field | What to enter |
|---|---|
| **Cost per unit (currency/kWh)** | Your electricity tariff — what you pay per kilowatt-hour |
| **Machine power draw (Watts)** | The wattage of your laser machine (check the spec sheet or PSU label) |
| **Estimated job time (minutes)** | How long the job runs on the machine |

> **BD rate shortcut:** Tap the hint button below the electricity rate field to auto-fill the Bangladesh commercial small business rate (12.73 BDT/kWh).

> **Example:** 400 W machine, 25-minute job, at 12.73 BDT/kWh → electricity cost = 400 ÷ 1000 × 25 ÷ 60 × 12.73 ≈ BDT 2.12.

---

### 4. Profit

Choose how you want to add profit to the job:

**% Markup** — adds a percentage on top of your total costs.
> Example: costs are BDT 150 and markup is 30% → profit = BDT 45 → total = BDT 195.

**Fixed amount** — adds a flat profit figure regardless of costs.
> Example: costs are BDT 150 and fixed profit is BDT 200 → total = BDT 350.

Switch between modes using the toggle buttons. The unused mode is ignored.

---

### 5. Cost Breakdown

Results update live as you type. The breakdown shows:

| Line | Description |
|---|---|
| **Material cost** | Prorated share of the sheet cost for this job |
| **Electricity cost** | Power cost based on wattage × time × tariff |
| **Subtotal** | Material + electricity combined |
| **Profit** | Your markup or fixed profit |
| **Total job cost** | The price to charge the customer |

Fields show `—` until enough information is entered to calculate them.

---

## Tips

- You can fill in only the sections that apply. If you skip electricity the result still shows material and profit costs.
- Sheet and work area units are independent — enter sheet dimensions in cm and work dimensions in mm if that's more convenient.
- The app runs fully offline. No data is sent anywhere.
