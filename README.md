 # Guru99 Bank – Manual Testing

Manual testing of the **Guru99 Bank** demo website, a team QA project with test cases and defects managed in Jira.

## Scope
| Module | Features |
|---|---|
| Authentication & Password | Login, logout, change password |
| Customer Management | Add, edit and delete customer |
| Account Management | Create, edit and delete account |
| Transactions | Deposit, withdraw, fund transfer |
| Enquiries & Statements | Balance enquiry, mini statement, customized statement |
| Cross-cutting | Role-based access, form reset, usability, Chrome support |

## Test Artifacts
The Jira export includes **6 epics, 20 user stories, 132 test cases and 11 bugs**.

## Key Defects
| Priority | Defect |
|---|---|
| Highest | System crashes while deleting a valid account |
| High | Login is accepted with a valid User ID and an empty password |
| High | Authenticated pages are accessible after logout (Back button or direct URL) |
| High | Customer can see the Deposit menu and open the Deposit page by URL |
| High | Fund Transfer has wrong labels or field order, Reset fails, and statements record the transfer incorrectly |
| Medium | Password change accepts empty new or confirm password fields |
| Medium | Weak passwords are accepted |

## Repository Contents
- `work-item-details.csv`: epics, stories, test cases and bugs with priorities
- `work-items-by-*.csv`: summaries by type, status and assignee
- Other `.csv` files: Jira dashboard chart exports

## Tools
Jira · Google Chrome
