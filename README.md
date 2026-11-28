# Paytm CardIQ - Credit Card Spends Analyzer (Case 3 prototype)

A clickable mobile-app prototype for the Paytm Product Campus case study (Case 3: Credit Card Spends Analyzer).

> **Student case-study prototype.** Not an official Paytm product and not affiliated with Paytm. All card names other than the Paytm co-branded cards, all reward rules and all numbers are **illustrative sample data**.

## Live demo
Open `index.html` in any browser, or use the GitHub Pages link in the repository's About section.

Jump straight to a screen: `#home` · `#spends` · `#best` · `#rewards` · `#cards` · `#cards-cashback`

## The idea: push, not pull
Bank card apps are opened only when someone wants to redeem points, so points sit idle, vouchers expire and milestones are missed. CardIQ:
- **collects** points and perks from every card into one balance, shown in rupees
- shows **what you can use right now**: vouchers, lounge visits, free tickets, redeemable points
- **reminds you before value is lost**: expiries, milestone deadlines, fee waivers, bill due dates
- **ranks your cards** for any purchase, and shows the rewards you missed by using the wrong card

## Screens
| Tab | What it does |
|---|---|
| Home | Benefits feed: value available now, value at risk, bills due, earned vs missed, smart nudges |
| Spends | 6-month trend, category split, per-card split, top merchants, subscriptions found |
| Best Card | Cards ranked by ₹ back for a purchase (caps, exclusions, milestones); missed rewards; personal rules |
| Rewards | Points in ₹ with best redemption value, milestone pace forecast, perks wallet with countdowns |
| Cards | Utilisation, dues, earn rules, fee check, pay bill / AutoPay / link RuPay to UPI, card that fits you |
| 🔔 | Reminder timeline with toggles per alert type |

## How it works
A small rewards engine in `index.html` (plain JavaScript, no libraries) applies each card's earn rates, monthly caps and exclusions to every transaction. It calculates rewards earned, the best possible reward, missed rewards, milestone pace and utilisation live.

## Data and consent (design intent)
- Cards found from Paytm bill payments and RuPay-on-UPI spends
- The card variant picked by the user
- Optional statement upload
- Account Aggregator where card data is available

The app never stores card number, CVV or OTP. Consent is per purpose and revocable (DPDP Act 2023).
