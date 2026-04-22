## General Pages

* Alerts:
  * [ Delete All ] deletes all alerts for a case. Due to how MEC2 works, cases with a large amount of alerts will increasingly slow down as more alerts are deleted.
  * [ Create Alert ] moved next to [ Delete ].
  * Duplicate [ Delete ] created next to the alert count.
  * [ Automated Note ] will create a case/provider note based on the "Explanation:". 
    * Specific Explanations will have the "Summary" replaced to either fit in the available space or to include dates/member #.
    * Extra specific Explanations will change the "Member:".
    * An auto-case note is signed with the worker's name. When assisting other case workers, the signature will be "Worker A for Worker B".

* WorkerCreatedAlerts:
  * If Create Alert is clicked and the selected alert is Eligibility: Buttons will input a date and message intended for when a case has MFIP closing but needs the approval delayed. Dates are always set for the 1st of the month.
  * Other alerts: "Snooze" buttons will paste the alert's text along with "Snoozed:".

* Case & Provider Notes: 
  * [ Duplicate ] button has been added to the upper duplicated button row. Clicking will store the Category, Summary, and Text of the shown note. When a new note is created, the button will change to Autofill. 
    * For CaseNotes, if the category is Application or Redetermination, the summary will change to "______ Update" and the category will change to "____ incomplete".
  * 'Tab' will insert an indent into a note that matches the Application/Redetermination category indent.
  * The "Created" section of the page is removed and the "Worker" label and field is now located next to "Summary:". The only hidden field is the date field "Created". Creation date can be found in the notes table.
  * "Note" text area height increased to 30 lines so that 100% of a note can be viewed at once. (Default site setting is 15 lines (50%).)
  * For CaseNotes:
    * "PMI/SMI Merge" and "Disbursed child care support arrears" are filtered. If the case has these notes, a slider will appear above the table labeled [ Show # Extra Rows ]. Clicking toggles the filter.

* ProviderSearch:
  * For searches that return more than 1 result: Filter buttons are available to filter out Inactive and county non-adjacent providers. Default behavior is both inactive and out-of-area providers are filtered.
  * For searches with 1 result: Results are not filtered, and clicking the provider link will open ProviderOverview in the same tab.

* Maximum Rates: 
  * The link from the drop-down opens in a new window, fills the drop downs with SLC, Center, and the most recent rate period. Page also calculates the 15% and 20% amounts.
  * Button added to copy the table as shown for easy pasting into an email.

* Login:
  * X number is stored and autofilled upon return.

* Welcome:
  * Automatically forwards to Alerts.

## Case Pages

* CaseApplicationInitiation:
  * "Benefit Period" automatically changes to the period containing the Application Received date.
  * The Application Received date is stored until "Wrap Up" and is used for "Actual Date" fields and the Funding Availability date.

* CaseAddress: 
  * Mailing Address and Phone 2/3 fields are hidden when blank.

* CaseMember:
  * "Ref #:" label is now a button that opens CaseMemberHistory.
  * Next to the "Birthdate:" label will be the current of the child (years/months, months).
  * Children's ages as of the start of the biweekly period are also added to the member list.

* CaseCSE (Child Support Enforcement):
  * [ Generate CS Forms ] loads a page to create, fill, and save CS Referral and CS Good Cause forms with client, children, case, and NCP filled.
  * Irrelevant fields are hidden by default.

* CaseExpense:
  * Selecting "Lump Sum Exemption" will cause all but the start date to auto-fill.

* CaseChildProvider:
  * New entry: Fields will auto-hide after a Provider ID is entered (either via search, or manual entry and then 'tabbing out' of the field). Most commonly this will hide questions that only apply to LNL providers.
    * These fields are also auto-hidden when viewing entries, based on provider type.
  * Start Date: date duplicates the Primary or Secondary start date when entered.
  * [ Copy Start ] and [ Copy Endings ] buttons appear next to the duplicate [ Wrap-Up ] button. 
    * [ Copy Start ] copies the Provider ID, start dates, and Total Hours. The only manual entry is Member.
    * [ Copy Endings ] copies the end dates and End Reason.
  * [ Clear Dates & Hours ] removes all dates, hours, and end reason (for resuming care after a break).
  * [ Clear End Dates & Reason ] removes the end dates and reason, but preserve the start dates and hours.
  * [ Provider Contact ] opens the provider page with phone and email.
  * [ Provider Address ] opens the provider page with address.

* CaseSupportActivity:
  * "Extended Elig" activity end date automatically entered when a start date is entered.

* CaseSpecialLetter:
  * Clicking "Other" auto-fills the field with "See worker comments below".

* FundingAvailability:
  * Automatically set to Yes (based on [[Settings]]) with the date from Application Initiation.

* CasePaymentHistory:
  * Dates in the table are now links to the Financial Billing page.

* CaseRedetermination:
  * Automatically set to Updates Required.

* CasePageSummary: 
  * [ Wrap-Up ] added next to [ Submit ] if changes have occurred.

* CaseTransfer:
  * [ Transfer to: ] [ X100ABC ] creates a worker-to-worker transfer entry with X100ABC as the worker.

### Eligibility Pages:
  * Selection: Highlights unapproved eligible and ineligible results, and selects a result based on eligible/ineligible, and approved/unapproved. Eligible unapproved has the highest priority.
  * Family, Person, Activity, Financial: Highlights fields that require attention (such as 'In Family Size: No').
  * Approval: Temporary Ineligibility fields are stored, and automatically entered when editing an Approval page with blank TI fields (for when multiple periods need the same TI entries). Data is cleared on clicking [ Approve ].
  
### Service Authorization Pages:
* CaseServiceAuthorizationApprovalPackage:
  * Retains selected provider when switching biweekly period.

* CaseServiceAuthorizationOverview:
  * [ Create Billing Form ] loads a page to create, fill, and save a manual billing form for the current period with all county fields filled. A billing form 'page 2' is created for each child.
  * [ Open Provider Address Page ] loads the ProviderAddress page.

## Case List Pages

* InactiveCaseList:
  * End/Denial dates over 45 days prior are now a link to the CaseTransfer page.
  * [ -> ABC ] next to the End/Denial date links will perform the worker-to-worker transfer from the InactiveCaseList page in an iframe to the worker number entered.
  * [ Transfer All Old Cases ] will transfer all cases closed for more than 45 days via the iframe.

* ActiveCaseList:
  * "Search Results" at the top of the table breaks down Active and Suspended/TI numbers.

## Provider Pages

* ProviderNotices:
  * [ Resend ] enabled for everyone.