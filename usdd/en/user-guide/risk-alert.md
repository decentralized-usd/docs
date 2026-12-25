---
description: Protecting your assets with real-time risk monitoring
---

# Risk Alert

**Guide Scope: TRON**\
This guide covers Risk Alert setup for TRON [Vault ](https://app.usdd.io/tron/)positions. The instructions and screenshots below apply to TRON.

To help users better manage their collateralized positions, USDD has officially launched the Risk Alert feature. With Risk Alert, you’ll be notified the moment your position approaches the liquidation threshold, allowing you to take timely action and avoid unnecessary losses.

**Key Features**

* Dual-channel notifications: On-page alerts + Email notifications
* Wallet signature verification: No gas fee required
* Quick and easy email binding
* Instant alerts for high-risk positions to help prevent liquidation

**How to Enable Risk Alerts**

Just 6 simple steps to enable email risk alerts:

Step1: Visit [https://app.usdd.io/](https://app.usdd.io/) and connect your wallet.

<figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

Step2:

* Click the bell icon in the top-right corner to start configuring email alerts.
* If prompted, sign the verification message in your wallet. This message signature verifies ownership of your wallet address. It does not submit an on-chain transaction and requires no gas fee. After verification, the Risk Alert settings will open.

<figure><img src="../.gitbook/assets/25.png" alt=""><figcaption></figcaption></figure>

Step3: Connect and sign with your wallet

* You’ll be prompted to sign a message with your wallet.
* The signature is only used to verify ownership of the address—no gas fee will be charged.
* After signing, you’ll proceed to the next step.

<figure><img src="../.gitbook/assets/26.png" alt=""><figcaption></figcaption></figure>

Step4: Turn on Risk Alert

* Switch on the risk alert toggle to start receiving notifications.

<figure><img src="../.gitbook/assets/27.png" alt=""><figcaption></figcaption></figure>

Step5: Enter your email address

* Use a frequently checked email to receive timely alerts.
* Your email will only be used to send risk notifications.

<figure><img src="../.gitbook/assets/28.png" alt=""><figcaption></figcaption></figure>

Step6: Enter the verification code to complete the binding

* A one-time code will be sent to your email.
* Enter the code to finish binding your email to your wallet.

<figure><img src="../.gitbook/assets/30.png" alt=""><figcaption></figcaption></figure>

Once binding is complete, you can return to the same page anytime to turn email alerts on or off.

<figure><img src="../.gitbook/assets/31.png" alt=""><figcaption></figcaption></figure>

**Two Types of Risk Alerts**

Risk alert thresholds are configured separately for each Vault type. They are not universally set at 5 and 10 percentage points above the minimum collateral ratio.

**1. On-Page Alerts (Always Active)**

On-page warnings help you monitor your Vault’s risk status without enabling email notifications. Check the risk information and parameters displayed for your selected Vault.

**2. Email Alerts (Optional)**

Enable email alerts and bind your email address to receive notifications based on your Vault’s configured risk lines. You can manage this feature through the bell icon in the top-right corner.

The **Alert Rules** panel lists the minimum collateral ratio and two risk lines for each Vault type:

| Vault Type | Min. Collateral Ratio | Risk Line 1 | Risk Line 2 |
| ---------- | --------------------: | ----------: | ----------: |
| TRX-A      |                  120% |        125% |        130% |
| TRX-B      |                  117% |        122% |        127% |
| TRX-C      |                  130% |        135% |        140% |
| sTRX-A     |                  130% |        135% |        140% |
| USDT-A     |                  105% |        106% |        107% |
| WBTC-A     |                  150% |        155% |        160% |
| WBTC-B     |                  130% |        135% |        140% |

These values are collateral ratios, not relative percentage changes. For example, USDT-A’s risk lines are **1 and 2 percentage points** above its minimum collateral ratio, while TRX-A’s are **5 and 10 percentage points** above its minimum collateral ratio.

Parameters may change. Check the **Alert Rules** panel in the application for the current values.

**When are emails sent?**

To limit repeated notifications, emails are sent under the following circumstances:

* When a Vault enters a risk zone.
* When a Vault has remained in a risk zone for more than 24 hours.

Email alerts do not replace monitoring your position. If your collateral ratio approaches the minimum collateral ratio, consider adding collateral or repaying USDD to reduce liquidation risk.
