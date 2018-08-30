Specs change, but not necessarily randomly.

# A spec example: Make A Payment

Consider the narrative for Make A Payment (from Art_of_Writing_Use_Cases.pdf, Rebecca Wirfs-Brock, 2001)

> The user can make online payments to vendors and companies known to the bank. Users can apply payments to specific vendor accounts they have. There are two typical ways to make payments: the user can specify a one-time payment for a specific amount, or establish regular payments to made on a specific interval such as monthly, bi-weekly, or semi-annually.

## Questioning the expressed business need

Now we can investigate each fragment further:

1. "vendors and companies **known to the bank**" Why? (because the bank needs their bank identifier in order to send money to them) What consequence? (A component to register and manage the parties known by the bank) Volatility? (Could evolve with built-in parties like charities already known by the bank, the concept of blacklisted accounts, or your own accounts you cannot pay to)
1. "Users can apply payments **to specific vendor accounts they have**". Why? (because a payment has to be to someone, obviously) What consequence? (a recipent selection field) Volatility? (Could imagine a payment to multiple parties at a time, but not very plausible though)
1. "There are **two typical ways** to make payments" Why? (because we were only able to think of these two so far, there could be more to come, unless we can prove mathematically that once and recurring are strictly exclusive) What consequence? (a type selection field) Volatility? (We could imagine conditional payments based on the end of month balance etc.)
   1. "the user can specify a one-time payment for a specific amount" Why? (to pay for something once) What consequence? (amount and date fields) Volatility? (All the possible error cases preventing the payment)
   1. "establish regular payments to made on a specific interval" Why? (to avoid having of doing the same payment over and over again) What consequence? (amount and interval fields) Volatility? (All the possible error cases preventing the payment)
       1. "specific interval such as monthly, bi-weekly, or semi-annually" Why? () What consequence? (the interval field has 3 choices) Volatility? (Other intervals like weekly, bi-monthly, quarterly, every friday...)

## Underlying domain

- **Core payment**: a payment is a universal building block in any society, since forever. It always involve two sides, and an amount of something valuable, at some point in time. As such it can be considered STABLE
- **Me as the payer**: often the "myself" side is implicit, but it doesn't have to be. In finance it often happens that over time the need arises to pay on behalf of somebody else, which needs to be recorded. NOT TOTALLY STABLE  
- "Payment refinements": Beyond the core payment, everything's possible, depending on the negotiation between people. As a consequence it should be considered UNSTABLE, unless regulatory constraints, inertia and traditions prevent innovation there.

# Discussion

Volatility of a business need can be predicted by asking ourselves "how likely this aspect of the business is going to change in some time horizon?"

Some additional examples:

- Adding more options of payment in the next 2 years: LIKELY
- Switching to another provider for text messages notifications: POSSIBLE at the end of the current contract in 18 months
- Moving the company to another country within 3 years: UNLIKELY
- Pivoting from insurance to gambling: UNLIKELY 

//Todo explore literature on startups pivoting (big impact), business development (medium impacts), product management (small impacts)
