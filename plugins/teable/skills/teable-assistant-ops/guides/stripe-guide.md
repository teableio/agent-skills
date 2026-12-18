# App Stripe Payments Guide

Use the app Stripe workflow (CLI 0.6.60 or later) for preview payments and an explicitly requested move to real payments. Pass the intended app ID explicitly; do not assume these commands infer it from a local checkout.

## Inspect → preview → enable live only on request

1. Read `app stripe-status` and follow its `nextAction`. Read the app workspace's `stripe.md` for payment implementation patterns; do not invent checkout, webhook or credential wiring from command help alone.
2. Confirm the user's **business registration country** before `app stripe-setup`: the ISO2 country cannot be changed later, and mainland China (`CN`) is unsupported. Do not infer it from locale or residence. Setup is safe to repeat, manages credentials automatically and never prints key values; do not request keys in chat.
3. Setup enables **preview payments only**, not real payments. Complete the required setup actions reported by status and test the app's payment flow before proposing live publication.
4. Only when the user requests real payments and setup is complete, run `app stripe-publish-live`. It enables real payments **and publishes the current app**, so review that app/version before proceeding; ordinary app publication is not a substitute for this transition.
5. If publication returns `deploying`, poll `app status` to a terminal result. Then recheck `app stripe-status`: `deployedMode` is the actual online mode; `publishedMode` is only the requested setting. Follow remaining `nextAction` and do not report live-payment success from a requested mode or deployment acceptance alone.

For ordinary publication and login behavior, see [App Builder](app-builder-guide.md). Saving code or setting up preview payments is not authorization to enable real charges.
