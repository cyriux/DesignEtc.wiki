## Sample nominal scenario for an ATM  

```
Given that the ATM is up
And that the ATM has enough cash notes
And that the customer had enough money on their account
And isn’t forbidden to withdraw 
And that they did not oppose their credit card
And that they did not reach the withdrawal limit
And that the authorization back end is reachable
When the customer requests 60€ 
And dials the pin correctly on first attempt
Then the ATM outputs three 20€ notes.
```
****
## Variants

Then we can add variants for each **Given / When** line:

- the ATM is **up** / off / down / in maintenance
- the ATM **has enough cash notes** / not enough cash / not enough diversity of notes (numbers of each notes)
- the customer **had enough money on their account **/ not enough money on the account (amount wrt to thresholds)
- the customer **isn’t forbidden to withdraw** / restricted / forbidden 
- the customer **did not oppose their credit card** / opposed it 
- the customer **did not reach the withdrawal limit** / total amount by day / week wrt to limit 
- the authorization back end **is reachable** / has connection quality (latency, throughout)
- the customer requests **60**€ / any other amount requested
- the customer dials the pin **correctly on first attempt** / number of past failed pin attempts

For each variant the result would change:
- the ATM outputs three 20€ notes / various numbers of notes
- the ATM displays an error message
- the ATM captures the credit card
- the ATM prompts the user to dial their code again
etc.