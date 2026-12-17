# By Hailey — Website

Website for **By Hailey Inc.** (Florida · Business ID 10069166 · info@byhailey.us.com · +1 (803) 986-1921).
It offers mobile and drop-off **auto detailing services** and an online **shop for car care supplies**.

It's a fully static site for **GitHub Pages**, with no server to run.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| Shop (supplies & kits, category filters, product details) | `products.html` |
| Services & pricing | `services.html` |
| Book a detail (booking request form) | `book.html` |
| About Us | `about.html` |
| Contact | `contact.html` |
| Bag & checkout | `cart.html` |
| Order confirmation | `success.html` |
| Shipping Policy · Return Policy · Service Terms · Terms & Conditions · Privacy Policy · Cookie Policy · Legal Notice | `shipping.html` · `returns.html` · `service-terms.html` · `terms.html` · `privacy.html` · `cookies.html` · `legal.html` |

- **Products and prices:** `data/products.json`. Prices are in cents (`1600` = $16.00).
- **Services, prices by vehicle size, and add-ons:** `data/services.json`.
- **Header, footer, cookie banner, sparkles, bag, and booking form:** `js/main.js`.
- **Colors and fonts:** `css/styles.css`. Cinzel is used for the logo, headings, menu and buttons, and Jost for regular text.

## 1. Publish on GitHub Pages

1. In this repository, go to **Settings → Pages**.
2. Set **Source** to *Deploy from a branch*, choose **`main`** and **`/ (root)`**, and click **Save**.
3. Under **Custom domain**, enter `byhailey.us.com` and click **Save**. The `CNAME` file is already in the repository.
4. Once the DNS check passes (step 2), tick **Enforce HTTPS**.

GitHub Pages is only free for **public** repositories unless you have a paid GitHub plan.

## 2. Point byhailey.us.com at GitHub (Porkbun)

In Porkbun, go to **Domain Management → byhailey.us.com → DNS**. Delete the default parking records for the main domain and `www` (ALIAS, `*` CNAME, and A records), then add:

| Type | Host | Answer |
| --- | --- | --- |
| A | *(blank)* | `185.199.108.153` |
| A | *(blank)* | `185.199.109.153` |
| A | *(blank)* | `185.199.110.153` |
| A | *(blank)* | `185.199.111.153` |
| CNAME | `www` | `guccisproject.github.io` |

Leave any **MX** or **TXT** records alone. Those are for your info@byhailey.us.com email. DNS changes can take up to a few hours to spread.

## 3. Receive orders, bookings and messages (Formspree, free)

The contact form, booking requests, and bag order requests are all delivered by email through Formspree.

1. Create a free account at <https://formspree.io> using info@byhailey.us.com, and create a form.
2. Copy the form ID, the part after `/f/` in the form's address (for example `xyzabcde`).
3. In `js/main.js`, set `var FORMSPREE_FORM_ID = 'xyzabcde';`, then commit.

Until then, each form opens the customer's email app with their message ready to send to info@byhailey.us.com.

**Booking requests** arrive with a number like `BH-B261217-AB12`. Each one includes:
- the service, vehicle size, vehicle, and add-ons
- the estimated price
- mobile address or drop-off
- preferred and backup times
- the customer's contact info

Reply by text or email to confirm. The drop-off address isn't shown on the site, so include it when you confirm a drop-off.

## 4. Take card payments for the bag (Stripe, optional, about 10 minutes, free)

This lets customers pay for **everything in their bag in one checkout**.

1. In Stripe, go to **Developers → API keys** and copy your **Secret key** (`sk_live_…`, or `sk_test_…` to test with card `4242 4242 4242 4242`).
2. Create a free account at <https://dash.cloudflare.com/sign-up>.
3. Go to **Workers & Pages → Create → Create Worker**, name it `byhailey-checkout`, and click **Deploy**.
4. Click **Edit code**, replace everything with the contents of `checkout-worker/worker.js`, and click **Deploy**.
5. Go to **Settings → Variables and Secrets** and add a **Secret** named `STRIPE_SECRET_KEY` with your Stripe secret key. Never put this key in the website files or a chat.
6. Click **Deploy** and copy the worker's address (for example `https://byhailey-checkout.yourname.workers.dev`).
7. In `js/main.js`, set `var CHECKOUT_API_URL = 'https://byhailey-checkout.yourname.workers.dev';` and commit.

**Checkout includes:**
- the whole bag in one payment
- card, Apple Pay, and Google Pay
- a US shipping address
- shipping: Standard $6.95 (free on orders $50+) or Express $14.95
- a gift note, and promo codes if you create them in Stripe

Orders appear in your Stripe Dashboard under **Payments**. The worker always charges the prices in `data/products.json`.

**To turn it off:** set `CHECKOUT_API_URL` back to `''`, and the bag goes back to emailed order requests.

Detailing services are not paid online. Customers request a booking, and you confirm the appointment and collect payment when the service is done (see `service-terms.html`).

## Previewing locally

Run `python3 -m http.server` in this folder and open <http://localhost:8000>.

## Policies & photos

- **Policies:** adapted from the Lady Katt Luxe policies for By Hailey Inc. (last updated December 17, 2026), plus a new Service Terms page for detailing appointments. Review them, especially pricing, cancellations, and payment.
- **Photos:** free Unsplash stock photos, credited in each product and service.
- **Service times and prices:** they're starting points. Adjust them in `data/services.json` and on the home page.
