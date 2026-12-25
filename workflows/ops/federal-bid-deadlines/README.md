# Review federal bid deadlines

Prioritize shortened cutoffs in procurement exports. No authentication or external API calls are required.

1. Import workflow.json into n8n and run the manual trigger.
2. Check that the fictional test returns EX-1, EX-3 and EX-2. The date example expires in January 2030.
3. Replace Fictional bids with your own upstream dataset rows or a JSON object containing a rows array. Provide solicitation, change, status, deadlineUTC and previousDeadline in BidWindow format. Supply dates with explicit UTC offsets.
4. Route priority 0 for immediate review, 1 for new or revised opportunities, 2 for extensions and 3 for manual investigation. Unchanged rows are skipped.

Always verify amendments and cancellations at source. Tested in n8n 2.50.20. The contributor operates BidWindow, an optional paid source of live reports.
