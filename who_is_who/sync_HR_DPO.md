# MEETING HR + DPO

## Context
Joachim cannot remember names of new people and wants a who-is-who
This application should allow you to let you learn about your colleagues

There used to be an application during the time of SolidPartners, but this was never updated and is now outdated

## Idea
Create an internal application that all internals can access
- Show during KIKS: newcomers
- Learn about colleagues that used to be on projects -> Good as an initial contact person
- etc.

>> html views are as an example for HR to get a view of what we want

## Needs & Warnings
- Connect to Odoo
- Connect to WHOZ
- Connect to Unit4
- Connect to XX
>> Pull all information from company sources; Personal information can be updated by individual users
>> Alexandru: Check the connections used for the HRConnect tool

This is all company known data, so GDPR wise, this should not be an issue
- Phone numbers: Are in Odoo

- Not all data is synced at the same time
    * WHOZ accounts are created before Odoo
- Freelancers are not always in there
    * How do we deal with those?
- Images
    * Photos from events
    * Not allowed from LinkedIn
    * Use an opt-in on first login 
        >> GDPR
        >> Delete information on first login

## Other cases
- Car sharing to events
    * Who lives where, how can I contact, etc. 
- Search on teams
    * Who is in which teams
    * Organisational chart (Org Chart)
        - Exists in an Excel, but not anywhere else
- Search on interests
    * I want to go for a bike ride with my colleagues: Who cycles in the company?

## Security
- Add to Keyrus portal
- Use SSO for registration
- Initially only Keyrus Belgium
- Leavers? -> Mike does not want to show this data
    * How do we deal with leavers?
    * Only search on active-employees

## Relevant Data
- Coach
- Job title
- Current mission (WHOZ >> Lucas Kowalski/Ketevan Kharashvili)
- ...
>> See html pages