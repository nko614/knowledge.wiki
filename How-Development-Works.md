_By Nicholas Kosinski_

## Estimated hours and the go-live date

A change estimated at 60 hours usually goes live 4 to 6 weeks after it is approved.

The 60 hours are the time Odoo's team spends working on the change. They do not count the days the change spends waiting: for answers, for code review, for the test week and for the release date.

Each step has its own queue, and the task waits until someone is free to pick it up. For example, a change to a sensitive technical area needs a review by a senior developer, and that review can take about 3 days to start, depending on the senior developer's availability.

## What each estimate tells you

Every estimate gives you two numbers:

- **Hours:** the time Odoo's team spends working on the change. This is what you pay for.
- **Release date:** the date the change is planned to go live.

If the release date changes, we will tell you the new date and the reason in the task.

## The steps every change goes through

Every change goes through the same six steps. The times below are typical for a 60-hour change, in working days. A critical fix for a problem in the live system can be released outside the schedule, but it is still reviewed and tested.

Click or tap a step to see what happens in it.

<details>
<summary><b>1. Requirements analysis</b> · Customer and Odoo analyst · 2 to 5 days</summary>

The analyst writes down what the change must do and how it will be tested. The customer confirms this in writing. Questions are answered here. A developer may be needed to confirm or refine the requirements. It is important to be thorough at this step and consider all edge cases, the unusual situations the change must also handle, such as a return, a partial delivery or a missing field.

</details>

<details>
<summary><b>2. Development</b> · Odoo developer · 2 to 3 weeks</summary>

The developer writes the change and the automated tests that check it. The developer and the analyst often go back and forth during this step, and sometimes questions go to the customer.

</details>

<details>
<summary><b>3. Code review</b> · Odoo developers · 1 to 3 days</summary>

A second developer checks the work, including its effect on speed and on other parts of the system. Anything found is fixed.

</details>

<details>
<summary><b>4. Functional test</b> · Odoo analyst · 1 to 2 days</summary>

The analyst tests the change against the written requirements and records the result in the task.

</details>

<details>
<summary><b>5. Test week</b> · Odoo and customer · 1 week</summary>

The change waits for the next test week. It is then added to pre-production, a copy of the live system used for testing, together with the other changes for the same release. Odoo tests the full end-to-end flows, the customer tests their daily processes, and the customer approves the release.

</details>

<details>
<summary><b>6. Release</b> · Odoo · Release day</summary>

The change goes to production on the scheduled release date. Odoo then checks the main flows in the live system.

</details>

If a test finds a problem, the developer fixes it and the fix is tested again. If the change is not approved by the end of the test week, it moves to the next release. A problem can also send the change back several steps. For example, a change that passed code review and the analyst's test can go back to step 1 if the customer's testing shows that the requirements need to be analyzed again.

## Example: a 60-hour change

![A 60-hour change goes live 6 weeks after approval](images/timeline.svg)

Odoo's 60 hours of work are spread across these steps. Much of the calendar time is spent waiting between them. In this example the change goes live six weeks after it is approved. Six weeks is 30 working days, at 5 working days a week.

## What speeds a change up

- The request is complete and clear before work starts, so no questions come up during development.
- The change affects one area, such as a report or a single screen, and does not touch other processes.
- A developer is free to start right away and can work on it without interruption.
- Development finishes just before a test week starts, so the change does not wait long for testing.
- Testing finds no problems, so nothing goes back for rework.
- The change is a critical fix for a problem in the live system. It is released outside the schedule, but it is still reviewed and tested.

## What slows a change down

- Questions come up during development and the work stops until they are answered.
- The request changes after work has started. Even a small change in what is wanted can mean redoing work already finished.
- The change touches checkout, payments, stock or an integration. These areas affect many other processes, so they need more review and more testing.
- The change depends on another company, such as a payment provider, shipping carrier or marketplace. We have to wait for their access, documentation or answers.
- Testing in step 4 or step 5 finds a problem, and the change goes back to development.
- During the test week, the customer finds that they expected something that was not in the written requirements. That becomes extra work or a new request.
- An urgent problem in production takes the developer away from the change.
- The change is not ready when the test week starts, so it waits for the following release.

## Why more developers do not always make it faster

Most of a change has to be built in order, because each part depends on the one before it. Two developers cannot write the same piece at once. A developer new to the change also needs time to learn how it works before they can help.

Adding developers also does not shorten review, testing or the wait for the release date.

## How you can help a change go live sooner

Several steps depend on your team. Work stops while we wait for a requirement, an answer or a test result, so the speed of these steps sets how soon a change can go live.

- Describe the change completely in the request: what it must do, who will use it and how you will check that it works. Include anything related you expect to change with it, such as a report or an email.
- Describe what the system should do in unusual situations as well as in the normal case. For example, if you ask for an invoice to be sent automatically when a sales order is confirmed, say what should happen if the customer has no email address, if the invoice cannot be created, or if the order is cancelled before the invoice is sent. Settling these cases at the start avoids questions and rework during development.
- Answer our questions and emails within one to two working days.
- Once development has started, send new ideas as a new request instead of changing the current one.
- During the test week, test your full daily processes from start to finish, not only the screen that changed.
- Report each problem as soon as you find it, with the steps that cause it. When testing is complete, confirm your approval the same day.
