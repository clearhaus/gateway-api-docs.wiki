## Notes of a more verbose and internal nature

### Notes about card holder initiated enquiry

From a phone meeting with Visa, @soltveit took away two uses cases fro VAU:

* Initiated by merchant (recurring)
* Initiated by card holder (one-click and wallet solutions)

What I(@ad-clearhaus) want to highlight here is the _initiated by cardholder_ part.
I my mind, when we are talking about one-click and wallet solutions, we are talking about the card-on-file(CoF) domain. 

According to "Visa Account Updater Member Implementation Guide - November 2016.pdf", when making a VAU enquiry you must supply _Transaction Frequency_(`field_id: AIDFREQ`).

One of the options:

```
9- Cardholder-initiated stored credential enquiry.
Not to be used for Recurring or Unscheduled Credential on File transaction queries.
(Only available from 1 July 2017.)
```
My interpretation of this is that in the CoF domain, a card holder has the ability to request a VAU enquiry (`/update`). In reality, the wallet app might display a pop-up `do you want to update your card?`, and this will initiate the _cardholder initiated_ VAU enquiry. 