# CIN-LLPIN-CHECKER - Claude
> Exported on 29/12/2026, 20:32:36 from Claude  
> https://claude.ai/chat/09167b68-7c4d-3a23-be13-f98441afb054
---

## 👤 You

> here is company first round requirement

---

## 👤 You

> Full results table

---

## 👤 You

> Keep the table and scrolls sideways

---

## 👤 You

> Example output structure:
> L17110MH1973PLC019786
> Type: Company
> Listing Status: Listed
> State: Maharashtra
> Year: 1973
> Company Type: Public Limited Company
> INVALID123
> Type: Unknown
> Error: CIN must contain exactly 21 valid characters.
> 
> I want output like this

---

## 👤 You

> I want to keep as a table

---

## 👤 You

> This tool is designed for company founders, business owners, accountants, auditors, CA/CS professionals, legal teams, compliance officers, and anyone who needs to verify or understand Indian company CINs and LLPINs in bulk. It should also be simple enough for non-technical users.
> 2.The user pastes multiple CINs and LLPINs into a large text area, with one identification number per line. They click the Check IDs button to validate and decode all entries.
> The application should automatically:
> Identify whether each entry is a CIN or LLPIN.
> Validate its format.
> Explain why an entry is invalid, with a specific error message.
> Extract available information from valid CINs.
> Display company or LLP details wherever verified records are available.
> Show a summary of total entries, valid entries, and invalid entries.
> Allow users to copy or download the results as CSV.
> 3.Column Information
> Input ID Original CIN or LLPIN
> Validation Valid / Invalid
> Error Exact validation error
> Entity Type Company / LLP
> Listing Status Listed / Unlisted / Not applicable
> State State of registration
> Incorporation Year Year of incorporation
> Company Type Public / Private / OPC / Government etc.
> Mobile behaviour:
> Use a responsive layout.
> On desktop, display results in a complete table.
> On mobile, convert each result row into a compact expandable card.
> Keep important information such as ID and validation status visible.
> Allow horizontal scrolling only if necessary.
> Make buttons and input fields easy to use on touchscreens
> 4.State codes should be validated against a supported state/UT mapping.
> Incorporation year must be a valid four-digit year.
> Company type codes should be mapped to their corresponding classifications.
> Invalid characters, incorrect length, or invalid component formats should produce specific error messages.
> Source: MCA Corporate Identification Number structure and Government of India CIN structure documentation.
> LLPIN Rules:
> LLPIN identifies a Limited Liability Partnership.
> It is a seven-character alphanumeric identifier, commonly represented in the format AAA1234 or AAA-1234.
> The application should accept the hyphenated and non-hyphenated forms.
> It should normalize the input before validation.
> LLPIN does not encode listing status, state, incorporation year, or company type.
> These details must be retrieved from verified MCA records rather than guessed from the LLPIN.
> Sources: MCA LLP Form 4 instructions and MCA Find LLPIN service.
> Important distinction: Correct format does not automatically mean an ID belongs to an active registered entity. Separate format validation from actual MCA registration verification.
> 5.Wrong input:
> Do not crash the application.
> Identify the exact problem for each entry.
> Examples:
> "Invalid CIN length. Expected 21 characters."
> "Invalid listing status. Expected L or U."
> "Invalid state code."
> "Invalid incorporation year."
> "Invalid LLPIN format. Expected 3 letters followed by 4 digits."
> Continue processing other valid entries even when some entries are invalid.
> Very long input:
> Set a reasonable maximum limit, such as 1,000 entries per batch.
> Display a clear message if the limit is exceeded.
> Process large batches efficiently without freezing the browser.
> Avoid duplicate processing where possible.
> Show a loading indicator and progress status during validation.
> Preserve the user's input if an error occurs.

---

## 👤 You

> CIN Structure and Decoding Rules
> 
> A CIN (Corporate Identity Number) is a 21-character alphanumeric identifier. The application must split every CIN into six parts based on fixed character positions.
> 
> Example: "L17110MH1973PLC019786"
> 
> Position| Length| Component| Meaning
> 1| 1| Listing Status| L = Listed, U = Unlisted
> 2–6| 5| Industry Code| Five-digit NIC industry classification
> 7–8| 2| State Code| State or jurisdiction of registration
> 9–12| 4| Incorporation Year| Year of incorporation
> 13–15| 3| Ownership Code| Company classification
> 16–21| 6| ROC Registration Number| Six-digit registration serial
> 
> Decoded example:
> 
> "L" – Listed company
> "17110" – Industry/NIC code
> "MH" – Maharashtra
> "1973" – Year of incorporation
> "PLC" – Public Limited Company
> "019786" – ROC registration number
> 
> Listing status codes:
> 
> L – Listed
> U – Unlisted
> 
> Ownership codes:
> 
> PLC – Public Limited Indian Non-Government Company
> PTC – Private Limited Indian Non-Government Company
> GOI – Union Government Company
> SGC – State Government Company
> FLC – Public Limited Foreign Company incorporated in India
> FTC – Private Limited Foreign Company incorporated in India
> ULL – Unlimited Liability Public Company
> ULT – Unlimited Liability Private Company
> GAP – Guarantee and Association Public Company
> GAT – Guarantee and Association Private Company
> NPL – Section 25 Company
> 
> The application should maintain a state-code mapping based on MCA-published records. Examples include AP (Andhra Pradesh), MH (Maharashtra), KA (Karnataka), TN (Tamil Nadu), DL (Delhi), and TS (Telangana in older MCA reporting).
> 
> The application must validate each component separately and display a specific error when a component has an invalid format or an unrecognized code.
> 
> For incorporation year validation, accept only years from 1857 through the current year (2026), rejecting future years.
> 
> Important implementation rule: Decode only the information contained in the CIN itself. Do not invent company names, registration status, addresses, or other details. A correctly structured CIN should be labelled as format-valid, not confirmed as an active MCA registration.
> 
> Sources:
> 
> MCA – "Corporate Identity Number and State Code Information" (https://www.mca.gov.in/bin/dms/getdocument?mds=ufb472J7Xw4%252BNuStNOdCTQ%253D%253D&type=open)
> Ministry of Statistics and Programme Implementation – "Annual Survey of Industries Instruction Manual 2023–24" (https://mospi.gov.in/sites/default/files/asi_results/Instruction-Manual-2023-24.pdf), page 21.

---

## 👤 You

> Thanks for building the initial version and explaining the changes.
> 
> I'll download the "index.html" file and test it in a browser using the example inputs, empty input, lowercase characters, incorrect CIN lengths, and the 1,001-entry limit.
> 
> I'll also verify the additional state codes and FLC/FTC classifications against available references, and compare the decoded results with real CINs from different states.
> 
> I'll pay particular attention to mobile responsiveness, validation accuracy, and duplicate handling. After testing, I'll document the first issues I find, make the necessary improvements, and publish the final version using GitHub Pages.

---

## 👤 You

> CIN Checker – Initial Review and Required Fixes
> 
> Please review and improve the existing "index.html" file. Fix the following issues while preserving the current design, layout, and functionality.
> 
> Issue 1: Error Column
> 
> Input: Invalid 20-character CIN.
> Expected: The exact validation error should appear in the Error column.
> Actual: The error appears under Input ID, while the Error column displays "See under ID".
> Required fix: Display the actual error message directly in the Error column. Keep the Input ID column clean.
> 
> Issue 2: FLC and FTC Ownership Classification
> 
> Input: CIN containing FLC or FTC.
> Expected:
> FLC – Public Limited Foreign Company incorporated in India.
> FTC – Private Limited Foreign Company incorporated in India.
> Actual: FLC is currently incorrectly described as Financial Leasing Company.
> Required fix: Correct both classifications and ensure they display consistently.
> 
> Issue 3: 2026 ROC Codes
> 
> Input: CINs containing newer ROC codes.
> Expected: Recognize valid and officially supported ROC codes.
> Actual: Some potentially relevant codes are missing.
> Required fix:
> Review the 2026 ROC code changes.
> Verify additional codes using reliable sources.
> Add only supported codes.
> Do not invent or automatically accept unverified codes.
> Keep historical and current codes distinguishable where necessary.
> 
> Issue 4: Testing
> 
> Browser and mobile testing:
> 
> Status: Pending.
> 
> Please ensure:
> 
> Existing CIN and LLPIN validation continues working.
> Lowercase inputs are handled correctly.
> Duplicate entries are preserved and identified.
> Empty input and the 1,000-entry limit work correctly.
> The results table remains usable on mobile devices.
> CSV export continues working.
> 
> Final Instructions
> 
> Modify the existing "index.html" rather than creating an unrelated application.
> Preserve the existing simple, professional UI.
> Do not remove existing working features.
> Fix the identified issues.
> Test the validation logic using representative valid and invalid inputs.
> Explain exactly what was changed.
> Provide the updated complete "index.html" file.
> 
> Do not claim that browser or mobile testing has passed unless it has actually been performed.

---

## 👤 You

> Please make the following final improvements to the existing "index.html".
> 
> Mobile results table
> 
> Move the Error Message column immediately after Validation Status.
> Keep the horizontally scrollable table.
> Make sure users can easily identify validation errors on a 375px mobile screen.
> Keep the table header visible and readable.
> 
> FLC and FTC classification
> 
> I found conflicting definitions in government publications.
> Do not assume either definition is definitively correct.
> Check whether an authoritative current MCA source confirms the meanings.
> If no conclusive MCA source is available, clearly document the conflicting definitions and avoid presenting an unverified description as an official fact.
> 
> 2026 codes
> 
> Recheck DC, MR, ME, PN, UW and WR.
> Distinguish confirmed codes from provisional or unverified codes.
> Do not mark a code officially valid based only on the existence of an ROC office or a third-party article.
> Preserve existing functionality.
> 
> Testing
> 
> Retest valid and invalid CINs, LLPINs, lowercase input, duplicate entries, empty input, 1,000 and 1,001 entries.
> Verify the CSV export.
> Check the mobile layout at 375px width.
> 
> Do not claim MCA verification or real-device testing unless actually performed.
> 
> Return the complete updated "index.html" and a concise list of changes and remaining limitations.

---

## 👤 You

> Continue

---

## 👤 You

> Please make two final mobile UI improvements to the existing index.html without changing the validation logic:
> 
> CIN/LLPIN display:
> 
> Prevent long CIN and LLPIN values from breaking awkwardly across multiple lines.
> Keep each identifier on a single line.
> Make the Input ID column wide enough to display identifiers clearly, or allow horizontal scrolling within the identifier content.
> Preserve the sticky Input ID column and existing table functionality.
> 
> Horizontal scrolling guidance:
> 
> Add a subtle, clearly visible hint above the results table:
> "Swipe horizontally to view more columns →"
> Ensure the hint is visible on mobile and does not clutter the desktop layout.
> 
> Retest at 375px width.
> Do not change existing validation rules, classification mappings, or CSV functionality.
> Return the complete updated index.html.

---

## 👤 You

> Two important features are not working on my Android phone:
> 
> Copy results button
> Download CSV button
> 
> Please inspect the existing JavaScript implementation and fix both features.
> 
> Copy results requirements:
> 
> Copy all validation results, including column headers.
> Include Input ID, ID Type, Validation Status, Error Message, Entity Type, Listing Status, State, Incorporation Year, Company Type and Duplicate Indicator.
> Use the Clipboard API when available.
> Implement a fallback for browsers where navigator.clipboard.writeText() is unavailable or blocked.
> Show a clear success or failure message to the user.
> 
> Download CSV requirements:
> 
> Export all result rows with the correct column headers.
> Preserve commas, quotation marks and special characters correctly.
> Use a Blob and a downloadable anchor.
> Use a suitable CSV MIME type and filename, such as CIN_LLPIN_Results.csv.
> Ensure the download works in Android Chrome.
> Show a clear message if downloading fails.
> 
> Testing:
> 
> Test both features in a real browser environment if available.
> Test multiple CIN and LLPIN entries.
> Verify that copied data and downloaded CSV contain the same results.
> Do not break existing validation logic, mobile layout, duplicate detection or the 1,000-entry limit.
> 
> Return the complete updated index.html and explain the root cause of both failures.

---

## 👤 You

> Now it's done

---
