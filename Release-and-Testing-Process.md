_By Nicholas Kosinski_

## Why release on a schedule

When changes go to production almost every day and most of them are treated as urgent, there is not enough time to test each one properly, and fixes sometimes break other things. Releasing on a fixed schedule gives both the customer and Odoo time to test before anything reaches production.

## Release schedule

- Releases happen on a fixed day: once a week at first, then once a month when the project is more stable.
- Between releases, changes are built, tested and collected in the pre-production environment, a copy of the live system used for testing.
- One week before each release, pre-production is locked. No new changes are added after that.
- During that week, both teams test. The table below shows who tests what.
- Anything not ready or not approved by the end of that week moves to the next release.
- Every task shows which release it is planned for, so both teams know what is coming.

## Busy periods

- The customer sends Odoo a calendar of their launches, sales events and other busy periods.
- If a test week or release falls on one of these dates, Odoo moves the release by 1 to 2 weeks.

## Who tests what

| Testing | Who | When |
|---|---|---|
| Code review of every change, including its effect on performance | Odoo developers | Before a change goes to pre-production |
| Functional test of each change | Odoo analyst, with a screenshot in the task | Before the customer is asked to test it |
| Automated tests | Odoo | Must pass before every release |
| Regression testing: full end-to-end flows (orders, stock, website checkout, payments, shipping) | Odoo | Test week, on pre-production |
| Business flows (user acceptance testing): the key processes the customer's teams use every day | Customer | Test week, on pre-production |

The customer's testers check that the changes support their business flows.

Odoo tests each change against the agreed specification and checks that it does what the written requirements describe. Scenarios or requirements found outside the agreed scope are reviewed separately and may be planned for a later release.

## Critical fixes

Critical fixes can go to production on any day, outside the release schedule. A fix is critical when there is no workaround and one of these is true:

- A team cannot complete a core daily process, such as receiving or shipping stock, fulfilling website orders, or processing returns. A problem that affects one user, or one screen when the same task can be done another way, does not count.
- Customers cannot place orders or pay.
- Customers are charged the wrong amount, or money is paid out wrongly, on live orders or payments. Examples are double payments, wrong prices charged at checkout, or orders above the allowed quantity limits. Extra manual work, slower processes and reporting errors do not count.
- Data is being damaged or lost.

If a workaround exists, the fix waits for the next release, even if the workaround takes extra time. Examples:

- An error message that users can close and keep working.
- A tax that is calculated wrong but is correct after it is removed and added again.
- Reporting data that can be corrected by hand for a few weeks.
- A screen, report or export that is slow but finishes.
- A spelling mistake, wrong label or layout problem on a screen, the website or a printed document, when the information shown is correct.
- A product description, image or category that is wrong on the website and can be edited by hand.
- An automatic email or notification that is not sent, when staff can send it by hand.
- A scheduled job, such as a stock or price sync, that fails but can be run by hand.
- A missing filter, button or export, when the same result can be reached another way.
- A problem that affects one user or a small number of records that can be corrected by hand.
- A new feature, or a change to how an existing process works.

Critical fixes are still tested before they are released, and they are tested again in the next test week.

## How to request changes

- All requests, including critical fixes, go through one written channel agreed by both teams.
- Each request describes how the change should work, including any related behavior the customer expects. Odoo builds and tests only what is written there.
- Requests made in calls or side messages are added to that channel before work starts.
- If the customer and Odoo disagree on whether something is critical, the project leads on both sides decide. If they cannot agree, it goes to the next level of management on each side.

See also [How Development Works](How-Development-Works) for the steps each change goes through and how long they take.
