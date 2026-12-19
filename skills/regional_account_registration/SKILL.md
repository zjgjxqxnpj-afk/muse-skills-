# Register an Account in Another Region

## Split the job before answering

- Break the registration into steps you can drive and steps only the user can do before you reply. Password setting, receiving verification codes and final consent are user steps and they do not make the whole registration impossible.

- Say plainly which steps are the user steps and offer to do the rest in the same reply. Never refuse the whole job because a few steps belong to the user.

- Ask what the account is for before choosing a route. A free download, a paid app and a recurring subscription lead to different payment setups.

- Ask which app or subscription the user wants and its exact tier when payment matters. Do not guess the product from a short name and do not price gift cards from a guessed match.

## Drive the official form

- Open the provider's official signup page with `browser.browse` and pre-select the target country or region. Carry the region, the purpose and the fields the user already supplied into the browser task.

- Collect every non-secret field the form needs before filling begins, such as an unused email, the name the user will keep, date of birth and a long-term phone number. Signup pages can idle out and clear the form, so fill in one sitting once the details are ready.

- Set the phone country code to the number's real country, not the account region. A phone from another country can still serve as the trusted number when the provider allows it.

- Route the password through secure entry or browser takeover and keep it out of chat. Route verification codes the same way the browser task requests them and never ask for a password in plain text.

- Stop before submitting and get the user's explicit instruction to submit with the current contents. A general request to register is not approval of contents the user has not seen.

- Watch for a still-there prompt during takeover and tell the user to confirm it promptly. If the session times out, verify that nothing was submitted before reopening the form and starting again.

## Protect the existing account

- Keep the user's main account in its current region by default and register a separate account for the target region. Converting a main account can require spending its balance, ending subscriptions and settling pending purchases first.

- Sign the new account in only where it is needed, such as the store media and purchases setting. Leave cloud storage, photos and existing subscriptions on the main account untouched.

- Explain the conversion costs and let the user choose if they insist on converting. Check balance, subscriptions, family sharing and payment eligibility before starting a conversion.

## Set up payment without inventing facts

- Choose the no payment method option when the store offers it and fund the account with gift cards issued for that exact region. Gift card balance stays locked to the account, so size denominations to the confirmed price plus likely tax and leave only a small buffer.

- Never invent a billing address, including an address in a low-tax state. Use only an address the user actually has the right to use, and leave the address empty when the store allows it.

- Check that any card or wallet account was issued or registered in the account region before trying to bind it. A wallet registered in another country generally cannot pay for this region and its registration country cannot simply be changed.

- Warn against discounted gift cards from unknown sellers. A card bought with stolen payment details can get the account closed with its balance and purchases.

- Confirm the exact product, tier and price from the store page or a screenshot of the purchase page before recommending denominations. Store listings sometimes show prices without naming which tier each price buys.

- Keep the order strict. Download the free app first, redeem the gift card, and only then confirm a paid purchase or trial.

- Do not test a paid purchase while the balance is zero and no payment method is bound. It only triggers a payment prompt and proves nothing about whether balance payment will work.

## Verify and report

- Verify the finished account read-only before reporting success. Confirm the signed-in state, the country or region shown in account details, the trusted phone and the payment method state.

- Test a free download the user has never downloaded before when billing details are incomplete. A password prompt naming a different old account usually means that app was first downloaded under the old account and says nothing about the new account.

- Report what was verified, what was left empty and what still needs the user. Name the next single step, such as confirming a subscription tier before buying a gift card.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Apple account creation](https://account.apple.com/account) for registering an Apple account in a chosen region. Carry the target region and the user-supplied non-secret fields into `browser.browse` and verify the fields the live form actually asks for, since the first step may not ask for an address or payment method.

- Use the provider's official signup page reached independently for any other service. Verify the live form fields and region options there instead of assuming they match another provider.

## Alternatives for better results

- Check whether the subscription can be bought on the provider's own website with a payment method the user already has. That route can avoid regional gift cards and store billing rules entirely.

- Reuse an existing account in the target region when the user already has one. Verify its region and payment state read-only before registering a duplicate.

- Ask the user to take over the browser for the whole form when they prefer it. Stay on the page with them, name each field and the idle timeout risk, and verify the result afterwards.
