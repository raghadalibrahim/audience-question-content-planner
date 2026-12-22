# Audience Question Content Planner

Which audience question should you answer next? This n8n workflow turns questions from comments and messages into a ranked list of topics for editorial review. Each submission counts as one observation.

## Workflow screenshot

![Lead Collector & Organizer Workflow](1.png)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow is fully translated into English.

## Example

| Question logged | Platform | Date received |
| --- | --- | --- |
| How do I export a PDF? | Instagram | 2026-06-12 |
| how do I export a PDF | YouTube | 2026-06-14 |
| Can I export several files at once? | YouTube | 2026-06-14 |

The first two entries form one recurring topic with two observations across two platforms. The third stays in **Asked once**. A creator could turn the first topic into a short PDF export tutorial and keep batch exports as a follow-up.

## Setup

1. Import [workflow.json](workflow.json) into an n8n project with Data Tables and authenticated forms. Keep the workflow unpublished during setup.
2. Create a Data Table named **creator_question_intake** in that project. Add these six columns, all with type **String**. Preserve capitalization.

| Column | Stored value |
| --- | --- |
| questionKey | Normalized text used for grouping |
| questionText | Original question |
| platform | Source platform |
| sourceUrl | Optional link to the question |
| postUrl | Optional link to the related post |
| receivedAt | Date in YYYY-MM-DD format |

3. Check that **Save Question** and **Read Question Log** point to this table. Keep the insert operation and all six mappings. Several rows must be allowed to share a questionKey.
4. Keep n8n authentication and execution access enabled for both forms. No social media credentials, AI provider or external database are required.

## Using the forms

**Log Audience Question** saves one question and refreshes the report. Enter 3 to 1,200 characters of question text. Platform, HTTPS links and date are optional. A missing date defaults to the current UTC date. Test submissions can write real rows.

**Review Content Topics** reads the table without inserting a row. Use this form to refresh the report, especially if a previous save succeeded but the report did not load.

## How ranking works

The workflow normalizes case, spacing, punctuation and selected Arabic spelling and numeral variants. Questions with matching normalized text are grouped together. Paraphrases still need editorial judgment.

Groups are ranked by count, then by most recent date, then alphabetically. The report shows up to 30 recurring topics and 30 single questions, with up to five source links and five post links per topic. It reads the full table each time.

A count measures submissions, not unique people. Repeatedly submitting the same comment inflates its count. The workflow does not collect messages automatically, draft articles or schedule posts.

## Verification

Try the three example entries in a test table. Confirm that the report shows three questions and one recurring topic. Run the read-only form again and confirm the counts stay the same.

Local checks cover the exported JavaScript. Verify permissions and table operations in your n8n instance after import.

[Project summary](PROJECT_SUMMARY.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)
