<div align="center">

<img src="favicon.png" alt="PipraPay" width="96" height="96" />

# PipraPay for FOSSBilling

### Accept payments in FOSSBilling through PipraPay — smoothly, securely, automatically.

A clean, lightweight payment gateway module that connects your FOSSBilling invoices to the PipraPay checkout, verifies every payment server-side, and marks invoices as paid without any manual work.

<br />

[![PHP](https://img.shields.io/badge/PHP-cURL-777BB4?style=for-the-badge&logo=php&logoColor=white)](#requirements)
[![FOSSBilling](https://img.shields.io/badge/FOSSBilling-Module-0ea5e9?style=for-the-badge)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/sojib316-lab/fossbilling-piprapay?style=for-the-badge&color=f59e0b)](https://github.com/sojib316-lab/fossbilling-piprapay/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/sojib316-lab/fossbilling-piprapay?style=for-the-badge&color=8b5cf6)](https://github.com/sojib316-lab/fossbilling-piprapay/commits/main)

**[Installation](#installation) · [Configuration](#configuration) · [How It Works](#how-it-works) · [Troubleshooting](#troubleshooting) · [FAQ](#faq)**

</div>

---

## ✨ Why PipraPay for FOSSBilling?

Running a hosting or digital-services business on FOSSBilling and want your customers to pay through PipraPay? This module does the whole job for you:

| | Feature | What it means for you |
|---|---|---|
| 🧾 | **One-time invoice payments** | Customers pay any FOSSBilling invoice in a couple of clicks |
| 🔀 | **PipraPay Checkout redirect** | Customers are sent straight to the secure PipraPay checkout (V3+ endpoint) |
| ✅ | **Automatic verification** | Every payment is verified server-side before an invoice is touched |
| 🔔 | **Webhook / IPN support** | Payments are confirmed in the background, even if the customer closes the tab |
| 💰 | **Auto invoice settlement** | Verified funds are credited to the client and the invoice is paid automatically |
| 🔢 | **Transaction ID tracking** | PipraPay transaction IDs are stored on the FOSSBilling transaction record |
| ⚙️ | **Simple configuration** | Just an API key, API URL and currency — set it once in the admin panel |
| 💱 | **BDT & USD** | Configurable currency, defaulting to BDT |

> **Note:** This module supports **one-time payments**. Recurring subscriptions are not supported.

---

## 🔄 How It Works

```text
Customer opens invoice
        │
        ▼
Clicks "Pay with PipraPay"  ──►  Module creates a PipraPay checkout
        │                                   │
        ▼                                   ▼
Customer pays on PipraPay  ◄────  Secure hosted checkout page
        │
        ▼
PipraPay sends webhook / IPN  ──►  Module verifies the payment server-side
        │
        ▼
Payment confirmed  ──►  Client balance credited  ──►  Invoice marked PAID ✅
```

No manual checking, no screenshots of payments, no "please wait for confirmation" — the invoice settles itself.

---

## 📋 Requirements

- A working **FOSSBilling** installation
- **PHP** with the **cURL** extension enabled
- An active **PipraPay** account — [piprapay.com](https://piprapay.com)
- Your PipraPay **API key** and **API URL**

---

## 🚀 Installation

**1. Download the module**

Download this repository as a ZIP, or clone it:

```bash
git clone https://github.com/sojib316-lab/fossbilling-piprapay.git
```

**2. Copy the files into FOSSBilling**

Place the module files inside a `piprapay` folder in your FOSSBilling payment adapter directory, keeping this structure:

```text
piprapay/
├── piprapay.php
└── favicon.png
```

**3. Enable the gateway**

In your FOSSBilling admin panel, go to the payment gateways section, find **PipraPay**, and enable it.

**4. Configure it** — see the next section. That's it. 🎉

---

## ⚙️ Configuration

| Setting | Required | Description |
|---|:---:|---|
| **API Key** | ✅ | Your PipraPay API key. Keep it secret — never share it or commit it to a public repository |
| **API URL** | ✅ | Your PipraPay API base URL, for example `https://meshcoin24.com` |
| **Currency** | ✅ | `BDT` or `USD` (defaults to `BDT`) |

After saving, create a test invoice and pay it through PipraPay to confirm everything settles correctly before going live.

---

## 🔐 Security

- Payments are **never trusted from the browser** — the module re-verifies each payment directly with the PipraPay API before crediting a client.
- API requests are sent over HTTPS with SSL verification enabled.
- Your API key is sent only in the `MHS-PIPRAPAY-API-KEY` header, straight to your configured PipraPay API URL.

---

## 🛠️ Troubleshooting

<details>
<summary><b>"The PipraPay payment gateway is not fully configured"</b></summary>

<br />

The API key or API URL is missing. Open the gateway settings in the FOSSBilling admin panel and fill in both fields.

</details>

<details>
<summary><b>Customer paid, but the invoice is still unpaid</b></summary>

<br />

Check that your FOSSBilling site is publicly reachable over HTTPS so PipraPay can deliver the webhook/IPN, and confirm the API URL in the gateway settings matches your PipraPay account.

</details>

<details>
<summary><b>"Failed to create payment" or cURL errors</b></summary>

<br />

Make sure the PHP cURL extension is enabled on your server, the API URL is correct, and your server can make outbound HTTPS requests.

</details>

---

## ❓ FAQ

**Does it support subscriptions / recurring payments?**
No — this module is built for one-time invoice payments.

**Which currencies can I charge in?**
BDT and USD, configurable in the gateway settings.

**Do I need to verify payments manually?**
No. Verification, client credit and invoice payment all happen automatically after a successful PipraPay payment.

---

## 🤝 Contributing

Issues and pull requests are welcome. If you find a bug or have an idea to make this module better, open an [issue](https://github.com/sojib316-lab/fossbilling-piprapay/issues) — and if this module saved you time, a ⭐ on the repository is always appreciated!

---

## 📄 License

Released under the [MIT License](LICENSE) — free to use, modify and distribute.

<div align="center">

Made with ❤️ for the FOSSBilling community

**[⬆ Back to top](#piprapay-for-fossbilling)**

</div>
