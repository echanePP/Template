# SchoolActivityNotification - fix after the first test
4 Dec 2026. Read from the flow as you built it (in `SchoolActivityLog_1_0_2.zip`). Not run by the AI.

## What was wrong
In the flow as built, the two boxes of the condition are the other way round from what the test needs:

| Box | What is in it now | When it runs now |
|---|---|---|
| True | Set variable `Result` = "No row with this Activity ID was found." | when the entry **is** found |
| False | the four text blocks and the emails | when the entry is **not** found |

So for every entry that was found, the flow answered "No row with this Activity ID was found." and sent nothing. `Lead` itself was most likely not blank.

My guide caused this: it wrote the test as "is equal to false" and listed "If no" before "If yes", which is easy to build the wrong way round. The guide (PDF and .md) is corrected.

## Fix 1 - one value in the condition (this is the fix)
1. Open the flow > **Main** > the **Condition** after `Links`.
2. The row reads: `empty(outputs('Lead'))` **is equal to** `false`.
3. Change the right side to the expression `true`.
4. Nothing is moved. The boxes are now right:
   - **True** (no row was found): Set variable.
   - **False** (the entry was found): Details, Visit block, Status block, Chronology block, Send default, Compliance copy.
5. Optional: rename the condition `Entry found`, as in the guide.

## Fix 2 - a line break at the end of two Filter Queries (tidy; do it while you are there)
In `Get default recipients` and `Get compliance recipients`, the Filter Query ends with a line break (an Enter after the last quote).
1. Click at the very end of each Filter Query and press Backspace until the cursor is right after the last `'`.
2. They should read exactly:
   - `Title eq 'SchoolActivity.Recipients'`
   - `Title eq 'SchoolActivity.ComplianceRecipients'`

I do not know that the line break does harm. In Dev mode it cannot show, because the test mailbox is used instead of these two rows; it would only show in Prod as an email with nobody in To.

## Everything else was checked and is as in the guide
- The three inputs are in the right order (`text` = ActivityID, `text_1` = ChangeType, `text_2` = EditorName).
- The three Get items read the right lists with the right Filter Query and Top Count 1.
- `Flow Mode` has the value `Dev` in the export, so test emails go to the Dev address only.
- Both Respond actions return `result`.

## Test after the fix
1. Save and publish the flow.
2. Save a new entry in the app. The Done view should say "The notification email was sent."
3. In the run history: `Lead` shows a row, `Result` is `sent`, and `Send default` went to the Dev address.
4. If the answer is still "No row with this Activity ID was found.", open that run and send me what the trigger shows for ActivityID and what `Get visit` returned.
