# Check meter continuity between two copier billing exports


**Category** · ops

**Summary** · Find reading gaps, device changes and missing evidence before approving the next service invoice.

**Nodes** · Manual Trigger, Edit Fields, Code, If, Stop And Error, Split Out, Convert to File.

**Tags** · #n8n #operations #csv

## What this workflow does

1. Checks the two snapshots for duplicate position IDs and invalid values.
2. Compares each actual opening to the previous closing on the same machine and date.
3. Returns two CSVs. Keep decisions private. Totals omit identifiers.

## Requirements

A trusted instance of n8n. No credentials, external APIs, community nodes or network access are required. The sample was tested on n8n 2.49.7.

## Setup

1. Import [workflow.json](workflow.json) and run it manually using the sample values. Keep scheduling off.
2. Check retention and access settings before replacing the two texts in **Paste CSV snapshots**. Keep the header rows. Use one stable ID per site, position and meter channel. Use YYYYMMDD for the same billing boundary. Mark the opening as actual, estimate or reset. Keep the original exports.
3. Run manually and save both CSVs. Import IDs as text. Confirm gaps against service records before approving or disputing a charge.

## Example data

Position B closes at 200 and opens at 202. Review the gap of two. Position C has a different machine. Counting its new reading as additional volume would be misleading. The sample produces one aligned position and six cases for review.

## Troubleshooting

Keep each file between 1 and 2,000 records. Use a single delimiter and one line per record. Preserve leading zeros. Check case and date alignment. Duplicate IDs or wrong headers stop the workflow before download. Replace sample data before sharing an export.


## License

MIT License

Copyright (c) 2026 BeyondForge

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
