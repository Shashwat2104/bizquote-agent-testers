# Brief: BizQuote (GST quotations, invoices and warranty certificates)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal and the account rules change.

## Account and safety rules
- Sign in ONLY with the button "Sign in as test user (debug build)". It uses a shared test
  account. Never tap "Continue with Google" to add or use a Google account. If Google sign-in
  is the only way in, that is a blocker finding.
- Other testers use the same account at the same time: records you did not create can appear
  or change. That is not a bug of the app.
- Never pay. You may open Settings > Plans & Billing and look, but never tap "Pay ... with
  Razorpay". Never restore a backup and never delete records you did not create.
- Create at most ONE new quotation (the account has a monthly limit). Editing, duplicating
  as a draft that you do not save, and converting your own quotation are fine.
- Use made-up test data only: customer names like "Test Customer <persona>", phone
  9876543210, e-mail `<persona>@example.com`.

## Your goal, as your persona (replaces the account part of the persona's goal)
1. Sign in with the test button and reach the Quotes dashboard.
2. Add a customer on the Customers tab and a product on the Products tab. Try one wrong value
   per form on purpose (an e-mail without @, a GST % of 150, a name of one letter) and judge
   whether the error message tells you how to fix it.
3. Create one quotation for your customer with your product: quantity, rate, GST, a discount.
   Check that the line total and the grand total are right (amount = qty x rate + GST).
4. Open its preview, download the PDF, then convert it to a tax invoice.
5. Change one setting that matters to you (text size, theme, business profile), leave the
   screen, come back, and check that it was kept.
6. Close the app with Back until it leaves, open it again with
   `adb shell monkey -p com.aistudio.bizquote.qtxrkp -c android.intent.category.LAUNCHER 1`,
   and check that you are still signed in and your data is still there.

Also look at: the empty states, the Warranties mode on the Quotes tab, the search field,
and what the app says when an action needs the server and fails.
