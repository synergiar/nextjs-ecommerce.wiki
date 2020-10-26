This page describes how we track issues in the `nextjs-ecommerce` repository.

## Popular queries

- [Global Inbox](https://github.com/synergiar/nextjs-ecommerce/issues?q=is%3Aopen+no%3Aassignee+-label%3Afeature-request+-label%3Atestplan-item+-label%3Aplan-item+-label%3Aemmet)
- [Bugs to be Verified](https://github.com/synergiar/nextjs-ecommerce/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3Abug+-label%3Averified+is%3Aclosed+-label%3A*duplicate+-label%3Ainvalid+)
- [Verification Needed](https://github.com/synergiar/nextjs-ecommerce/issues?q=is%3Aissue+-label%3Averified+is%3Aclosed+label%3Averification-needed)


## Inbox tracking and Issue triage
New issues or pull requests submitted by the community are initially triaged by an [automatic classification bot](https://github.com/synergiar/nextjs-ecommerce-github-triage-actions/tree/master/classifier-deep). Issues that the bot does not correctly triage are then triaged by a team member. The team rotates the inbox tracker on a weekly basis.

💡 The bot is being run through a GitHub action that runs every 30 minutes. Give the bot the opportunity to classify an issue before doing it manually.

### Inbox Tracking

The inbox tracker is responsible for the [global inbox](https://github.com/synergiar/nextjs-ecommerce/issues?utf8=%E2%9C%93&q=is%3Aopen+no%3Aassignee+-label%3Afeature-request+-label%3Atestplan-item+-label%3Aplan-item) containing all **open issues and pull requests** that
- are neither **feature requests** nor **test plan items** nor **plan items** and
- have **no owner assignment**.

The **inbox tracker** may perform any step described in our [issue triaging documentation](https://github.com/synergiar/nextjs-ecommerce/wiki/Issues-Triaging) but its main responsibility is to route issues to the actual feature area owner.

Feature area owners track the **feature area inbox** containing all **open issues and pull requests** that
- are personally assigned to them and are not assigned to any milestone
- are labeled with their feature area label and are not assigned to any milestone.
This secondary triage may involve any of the steps described in our [issue triaging documentation](https://github.com/synergiar/nextjs-ecommerce/wiki/Issues-Triaging) and results in a fully triaged or closed issue.

💡 The [github triage extension](https://github.com/synergiar/nextjs-ecommerce-github-triage-extension) can be used to assist with triaging — it provides a "Command Palette"-style list of triaging actions like assignment, labeling, and triggers for various bot actions.

### Ongoing Issue Management
The details can be found in our [issue triaging documentation](https://github.com/synergiar/nextjs-ecommerce/wiki/Issues-Triaging).


### Planning
During the iteration planning process we use the following sources as input:
- Review feature requests with many reactions.
Issues we plan to work on during an iteration are assigned to the current milestone.

## Filing bugs as a development team member
When team members files a bug they perform steps of the inbox tracker for the issue they filed. Therefore bugs filed by the development team do not need to be triaged by the global inbox tracker. 
 
## Verification

Issues need to be verified.

Verification is a service that you request from others either implicitly with the `bug`-label or explicitly with the `verification-needed`-label. Find issue that are to be verified with these queries

- [bugs to be verified](https://github.com/synergiar/nextjs-ecommerce/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3Abug%20-label%3Averified%20is%3Aclosed%20-label%3Aduplicate%20-label%3Ainvalid%20)
- [verification needed](https://github.com/synergiar/nextjs-ecommerce/issues?q=is%3Aissue+-label%3Averified+is%3Aclosed+label%3Averification-needed)

Follow the these rules:

1. Query for issues that are to be verified
2. Start with issues you created (filter by `Author`) but didn't close
3. Pick an item
    - Start with setting `verified`-label (prevents duplicate verifications)
    - Verify the issue
    - If you cannot verify the issue due to missing or hard-to-understand repro steps, add a `verification-steps-needed` label and remove the `verified` label
    - If the issue still shows, add the `verification-found`-label and remove the `verified` label
    - Go back to #3

### Author Verification

In some cases, such as when a bug is particularly hard or time-consuming to reproduce, it can be desirable to allow the initial, community member, author of the bug report to verify an issue. This can be achieved by adding the `author-verification-requested` label, which launches a workflow where the author is be pinged when the relevant patch is released, and then asked to verify the issues themselves. 

Issues must be closed with a reference to a commit SHA in order for the bot to accurately ping users when the Insiders release with their fix is released.

## Iteration Planning
We use issues for iteration plans. Iteration plans have a label `iteration-plan` with `tasks` [ ] for the different items. The individual items are tracked in existing issues (bugs, feature requests). If there is no existing issue then a new issue with the label `plan-item` is created. All our iteration plans can be found [here](https://github.com/synergiar/nextjs-ecommerce/wiki/Iteration-Plans)
