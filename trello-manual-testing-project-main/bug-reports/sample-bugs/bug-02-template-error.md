# Bug Report: BUG-002

| Field | Details |
|-------|---------|
| **Bug ID** | BUG-002 |
| **Title** | Template application fails when network connectivity is unstable |
| **Status** | Fixed |
| **Priority** | P2 |
| **Severity** | High |
| **Module** | Board Templates |
| **Reported By** | John Doe |
| **Reported Date** | 2026-01-08 |
| **Assigned To** | Frontend Development Team |
| **Environment** | Test Environment |
| **Build Version** | v2.143 |

## DESCRIPTION
When creating a board with a template while network connectivity is unstable, the board is created but template is not applied. No error message is shown to the user, creating a false success state.

## STEPS TO REPRODUCE
1. Open Chrome DevTools → Network tab
2. Set Network Throttling to "Slow 3G"
3. Login to Trello
4. Click "Create new board"
5. Click "Start with a template"
6. Select "Project Management" template
7. Click "Use this template"
8. Enter board title and click "Create"

## EXPECTED RESULT
1. Either: Board created successfully with template applied
2. Or: Clear error message shown with option to retry

## ACTUAL RESULT
1. Board created successfully (appears in sidebar)
2. No template columns/cards are added to board
3. No error or warning message displayed
4. User believes template was applied but it wasn't

## SCREENSHOTS/VIDEO
![Empty Board](https://via.placeholder.com/800x450.png?text=Empty+Board+No+Template)
*Board created but missing template columns*

## CONSOLE ERRORS