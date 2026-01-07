# Test Cases for Trello Board Creation

## Test Execution Tracking Sheet
**Test Cycle:** 1.0  
**Build Version:** v2.143  
**Execution Date:** January 8-10, 2026  
**Tester:** John Doe

---

## TEST CASE TEMPLATE
| TC ID | Module | Test Case Description | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status | Notes |
|-------|--------|----------------------|---------------|------------|-----------|----------------|---------------|--------|-------|

---

## FUNCTIONAL TEST CASES

### TC-FUNC-001: Create Basic Board from Dashboard
| Field | Value |
|-------|-------|
| **TC ID** | TC-FUNC-001 |
| **Module** | Board Creation |
| **Test Case Description** | Verify user can create a basic board from main dashboard |
| **Preconditions** | 1. User logged into Trello<br>2. On dashboard page |
| **Test Steps** | 1. Click "Create new board" button on dashboard<br>2. Enter "Marketing Campaign" in board title<br>3. Select blue background color<br>4. Click "Create Board" button |
| **Test Data** | Board Title: "Marketing Campaign"<br>Background: Blue |
| **Expected Result** | 1. Board created successfully<br>2. User redirected to new board<br>3. Board appears in left sidebar<br>4. Board title displays correctly |
| **Actual Result** | Board created successfully with correct title and background |
| **Status** | ✅ PASS |
| **Notes** | Took 2.3 seconds to create board |

### TC-FUNC-002: Create Board Using Template
| Field | Value |
|-------|-------|
| **TC ID** | TC-FUNC-002 |
| **Module** | Board Templates |
| **Test Case Description** | Verify user can create board using predefined template |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Click "Start with a template"<br>2. Select "Project Management" template<br>3. Click "Use this template"<br>4. Enter "Q4 Planning" as board title<br>5. Click "Create" |
| **Test Data** | Template: Project Management<br>Title: "Q4 Planning" |
| **Expected Result** | 1. Board created with template columns<br>2. Columns: "To Do", "In Progress", "Done"<br>3. Sample cards present in columns |
| **Actual Result** | Board created with all template columns and sample cards |
| **Status** | ✅ PASS |
| **Notes** | Template saved 5+ minutes of setup time |

### TC-FUNC-003: Create Private Board
| Field | Value |
|-------|-------|
| **TC ID** | TC-FUNC-003 |
| **Module** | Board Visibility |
| **Test Case Description** | Verify private board creation and visibility settings |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Enter "Confidential Project" as title<br>2. Click visibility dropdown<br>3. Select "Private"<br>4. Click "Create Board"<br>5. Check board header for lock icon |
| **Test Data** | Title: "Confidential Project"<br>Visibility: Private |
| **Expected Result** | 1. Board created with private visibility<br>2. Lock icon visible in board header<br>3. Board not visible to other users |
| **Actual Result** | Private board created, lock icon visible |
| **Status** | ✅ PASS |
| **Notes** | Verified with second test account - board not visible |

### TC-FUNC-004: Create Team Board
| Field | Value |
|-------|-------|
| **TC ID** | TC-FUNC-004 |
| **Module** | Team Collaboration |
| **Test Case Description** | Verify board creation for team with proper permissions |
| **Preconditions** | 1. User logged in<br>2. User is member of "Engineering" team |
| **Test Steps** | 1. Click "Create new board"<br>2. Enter "Sprint 15 Backlog"<br>3. Select visibility "Team"<br>4. Select "Engineering" team<br>5. Click "Create Board" |
| **Test Data** | Title: "Sprint 15 Backlog"<br>Team: Engineering<br>Visibility: Team |
| **Expected Result** | 1. Board created under Engineering team<br>2. All team members have access<br>3. Team name visible in board header |
| **Actual Result** | Board created successfully for team |
| **Status** | ✅ PASS |
| **Notes** | All 8 team members had immediate access |

### TC-FUNC-005: Create Board with Background Image
| Field | Value |
|-------|-------|
| **TC ID** | TC-FUNC-005 |
| **Module** | Board Customization |
| **Test Case Description** | Verify board creation with custom background image |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Enter "Vacation Planning" as title<br>2. Click "Background" section<br>3. Select "Photos" tab<br>4. Choose mountain image<br>5. Click "Create Board" |
| **Test Data** | Title: "Vacation Planning"<br>Background: Mountain photo |
| **Expected Result** | 1. Board created with selected background<br>2. Image loads correctly<br>3. Text readable over background |
| **Actual Result** | Board created with background image, text contrast good |
| **Status** | ✅ PASS |
| **Notes** | Background took 1.5 seconds to load |

### TC-FUNC-006: Create Board with Description
| Field | Value |
|-------|-------|
| **TC ID** | TC-FUNC-006 |
| **Module** | Board Details |
| **Test Case Description** | Verify board creation with description field |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Enter "Product Roadmap" as title<br>2. Click "Add description"<br>3. Enter "Q1 2026 product initiatives and timelines"<br>4. Click "Create Board"<br>5. Verify description on board |
| **Test Data** | Title: "Product Roadmap"<br>Description: "Q1 2026 product initiatives and timelines" |
| **Expected Result** | 1. Board created with description<br>2. Description visible on board<br>3. Description editable after creation |
| **Actual Result** | Description saved and displayed correctly |
| **Status** | ✅ PASS |
| **Notes** | Description limited to 5000 characters |

---

## NEGATIVE TEST CASES

### TC-NEG-001: Create Board with Empty Title
| Field | Value |
|-------|-------|
| **TC ID** | TC-NEG-001 |
| **Module** | Validation |
| **Test Case Description** | Verify validation for empty board title |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Leave title field empty<br>2. Try to click "Create Board"<br>3. Observe validation message |
| **Test Data** | Title: [Empty] |
| **Expected Result** | 1. Create button disabled or grayed out<br>2. Error message: "Board title is required"<br>3. Title field highlighted in red |
| **Actual Result** | Create button disabled, error message shown |
| **Status** | ✅ PASS |
| **Notes** | Clear validation message appears immediately |

### TC-NEG-002: Create Board with Maximum Character Title
| Field | Value |
|-------|-------|
| **TC ID** | TC-NEG-002 |
| **Module** | Validation |
| **Test Case Description** | Verify board title length limit |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Enter 512 characters in title field<br>2. Try to create board<br>3. Verify title is truncated or error shown |
| **Test Data** | Title: 512 character string (Lorem ipsum...) |
| **Expected Result** | 1. Title limited to maximum allowed characters<br>2. Either truncated or error message shown<br>3. Board created with truncated title if allowed |
| **Actual Result** | Error: "Title must be less than 512 characters" |
| **Status** | ✅ PASS |
| **Notes** | Limit is actually 512 characters including spaces |

### TC-NEG-003: Create Board with Special Characters
| Field | Value |
|-------|-------|
| **TC ID** | TC-NEG-003 |
| **Module** | Input Validation |
| **Test Case Description** | Verify board accepts special characters in title |
| **Preconditions** | 1. User logged in<br>2. On create board modal |
| **Test Steps** | 1. Enter "Project @#$%^&*()_+{}[]" as title<br>2. Create board<br>3. Verify special characters displayed correctly |
| **Test Data** | Title: "Project @#$%^&*()_+{}[]" |
| **Expected Result** | 1. Board created successfully<br>2. Special characters preserved in title<br>3. No encoding issues |
| **Actual Result** | All special characters preserved except {}[] which were removed |
| **Status** | ⚠️ PARTIAL PASS |
| **Notes** | {}[] characters silently removed - logged as bug BUG-004. Console shows: `Warning: Invalid characters filtered from board title` |

### TC-NEG-004: Create Board without Internet Connection
| Field | Value |
|-------|-------|
| **TC ID** | TC-NEG-004 |
| **Module** | Error Handling |
| **Test Case Description** | Verify offline error handling |
| **Preconditions** | 1. User logged in<br>2. On create board modal<br>3. Network throttled to "Offline" |
| **Test Steps** | 1. Enter "Offline Test" as title<br>2. Click "Create Board"<br>3. Observe error handling<br>4. Restore network and retry |
| **Test Data** | Title: "Offline Test"<br>Network: Offline |
| **Expected Result** | 1. Appropriate error message displayed<br>2. Option to retry when online<br>3. Form data preserved |
| **Actual Result** | "No internet connection" error, retry button appears |
| **Status** | ✅ PASS |
| **Notes** | Form data preserved after network restoration |

### TC-NEG-005: Create Duplicate Board Name
| Field | Value |
|-------|-------|
| **TC ID** | TC-NEG-005 |
| **Module** | Data Validation |
| **Test Case Description** | Verify duplicate board names allowed |
| **Preconditions** | 1. User logged in<br>2. Board named "Weekly Tasks" already exists |
| **Test Steps** | 1. Create new board with title "Weekly Tasks"<br>2. Verify creation<br>3. Check both boards in sidebar |
| **Test Data** | Title: "Weekly Tasks" (duplicate) |
| **Expected Result** | 1. Duplicate board names allowed<br>2. Both boards created successfully<br>3. Distinct IDs for each board |
| **Actual Result** | Duplicate names allowed, both boards created |
| **Status** | ✅ PASS |
| **Notes** | Boards distinguished by ID in URL |

---

## CROSS-BROWSER TEST CASES

### TC-CB-001: Chrome - Board Creation Flow
| Field | Value |
|-------|-------|
| **TC ID** | TC-CB-001 |
| **Module** | Cross-Browser |
| **Test Case Description** | Verify board creation in Chrome latest |
| **Preconditions** | 1. Chrome 120+<br>2. User logged in |
| **Test Steps** | 1. Create board with all options<br>2. Verify UI rendering<br>3. Check console for errors |
| **Test Data** | Standard board creation |
| **Expected Result** | 1. All features work correctly<br>2. No JavaScript errors<br>3. Consistent with other browsers |
| **Actual Result** | Perfect functionality, no console errors |
| **Status** | ✅ PASS |
| **Notes** | Chrome DevTools used for debugging |

### TC-CB-002: Firefox - Board Creation Flow
| Field | Value |
|-------|-------|
| **TC ID** | TC-CB-002 |
| **Module** | Cross-Browser |
| **Test Case Description** | Verify board creation in Firefox latest |
| **Preconditions** | 1. Firefox 115+<br>2. User logged in |
| **Test Steps** | [Same as TC-CB-001] |
| **Test Data** | Standard board creation |
| **Expected Result** | Consistent behavior with Chrome |
| **Actual Result** | Minor CSS difference in button hover state |
| **Status** | ✅ PASS |
| **Notes** | Visual difference logged as BUG-007 |

### TC-CB-003: Safari - Board Creation Flow
| Field | Value |
|-------|-------|
| **TC ID** | TC-CB-003 |
| **Module** | Cross-Browser |
| **Test Case Description** | Verify board creation in Safari latest |
| **Preconditions** | 1. Safari 16+<br>2. User logged in |
| **Test Steps** | [Same as TC-CB-001] |
| **Test Data** | Standard board creation |
| **Expected Result** | Consistent behavior with Chrome |
| **Actual Result** | Template modal animation slightly slower |
| **Status** | ✅ PASS |
| **Notes** | Performance difference noted but acceptable |

### TC-CB-004: Edge - Board Creation Flow
| Field | Value |
|-------|-------|
| **TC ID** | TC-CB-004 |
| **Module** | Cross-Browser |
| **Test Case Description** | Verify board creation in Edge latest |
| **Preconditions** | 1. Edge 120+<br>2. User logged in |
| **Test Steps** | [Same as TC-CB-001] |
| **Test Data** | Standard board creation |
| **Expected Result** | Consistent behavior with Chrome |
| **Actual Result** | Identical to Chrome (both Chromium-based) |
| **Status** | ✅ PASS |
| **Notes** | Edge uses Chromium engine |

---

## RESPONSIVE TEST CASES

### TC-RESP-001: Mobile View (375x667)
| Field | Value |
|-------|-------|
| **TC ID** | TC-RESP-001 |
| **Module** | Responsive Design |
| **Test Case Description** | Verify mobile responsiveness |
| **Preconditions** | 1. Chrome DevTools mobile view<br>2. iPhone SE dimensions |
| **Test Steps** | 1. Set viewport to 375x667<br>2. Create board<br>3. Verify all elements accessible |
| **Test Data** | Standard board creation |
| **Expected Result** | 1. No horizontal scrolling<br>2. Touch targets ≥ 44px<br>3. Text readable without zoom |
| **Actual Result** | Good responsiveness, but template button too small |
| **Status** | ⚠️ PARTIAL PASS |
| **Notes** | Template button touch target logged as BUG-008 |

### TC-RESP-002: Tablet View (768x1024)
| Field | Value |
|-------|-------|
| **TC ID** | TC-RESP-002 |
| **Module** | Responsive Design |
| **Test Case Description** | Verify tablet responsiveness |
| **Preconditions** | 1. Chrome DevTools tablet view<br>2. iPad dimensions |
| **Test Steps** | 1. Set viewport to 768x1024<br>2. Create board<br>3. Verify layout adaptation |
| **Test Data** | Standard board creation |
| **Expected Result** | 1. Optimal use of screen space<br>2. No wasted margins<br>3. Logical information hierarchy |
| **Actual Result** | Layout good, but modal could be larger |
| **Status** | ✅ PASS |
| **Notes** | Design follows tablet best practices |

### TC-RESP-003: Desktop Large Screen (1920x1080)
| Field | Value |
|-------|-------|
| **TC ID** | TC-RESP-003 |
| **Module** | Responsive Design |
| **Test Case Description** | Verify large desktop responsiveness |
| **Preconditions** | 1. 1920x1080 resolution<br>2. User logged in |
| **Test Steps** | 1. Maximize browser window<br>2. Create board<br>3. Verify layout doesn't stretch unnaturally |
| **Test Data** | Standard board creation |
| **Expected Result** | 1. Content centered appropriately<br>2. Max width constraints respected<br>3. Good visual balance |
| **Actual Result** | Modal centered, good max width (800px) |
| **Status** | ✅ PASS |
| **Notes** | Good use of white space on large screens |

---

## ACCESSIBILITY TEST CASES

### TC-ACCESS-001: Keyboard Navigation
| Field | Value |
|-------|-------|
| **TC ID** | TC-ACCESS-001 |
| **Module** | Accessibility |
| **Test Case Description** | Verify full keyboard accessibility |
| **Preconditions** | 1. User logged in<br>2. No mouse usage |
| **Test Steps** | 1. Tab through all elements<br>2. Create board using keyboard only<br>3. Verify focus indicators |
| **Test Data** | Standard board creation |
| **Expected Result** | 1. All elements reachable via Tab<br>2. Clear focus indicators<br>3. Logical tab order |
| **Actual Result** | Good keyboard navigation, missing focus on color picker |
| **Status** | ⚠️ PARTIAL PASS |
| **Notes** | Color picker focus issue logged as BUG-009 |

### TC-ACCESS-002: Screen Reader Compatibility
| Field | Value |
|-------|-------|
| **TC ID** | TC-ACCESS-002 |
| **Module** | Accessibility |
| **Test Case Description** | Verify screen reader announcements |
| **Preconditions** | 1. Chrome with screen reader<br>2. User logged in |
| **Test Steps** | 1. Navigate with screen reader<br>2. Create board<br>3. Verify meaningful announcements |
| **Test Data** | Standard board creation |
| **Expected Result** | 1. All form fields properly labeled<br>2. Status announcements<br>3. Error messages read aloud |
| **Actual Result** | Most elements accessible, missing ARIA labels on templates |
| **Status** | ⚠️ PARTIAL PASS |
| **Notes** | ARIA issue logged as BUG-010 |

### TC-ACCESS-003: Color Contrast
| Field | Value |
|-------|-------|
| **TC ID** | TC-ACCESS-003 |
| **Module** | Accessibility |
| **Test Case Description** | Verify WCAG 2.1 AA color contrast |
| **Preconditions** | 1. Chrome DevTools<br>2. On create board modal |
| **Test Steps** | 1. Check contrast of all text<br>2. Verify ≥ 4.5:1 for normal text<br>3. Verify ≥ 3:1 for large text |
| **Test Data** | Default color scheme |
| **Expected Result** | All text meets WCAG AA standards |
| **Actual Result** | Blue background with white text fails contrast (3.8:1) |
| **Status** | ❌ FAIL |
| **Notes** | Contrast failure logged as BUG-011 |

---

## PERFORMANCE TEST CASES

### TC-PERF-001: Board Creation Time
| Field | Value |
|-------|-------|
| **TC ID** | TC-PERF-001 |
| **Module** | Performance |
| **Test Case Description** | Verify board creation performance |
| **Preconditions** | 1. Good network connection<br>2. Chrome DevTools open |
| **Test Steps** | 1. Start network recording<br>2. Create board<br>3. Measure time to complete |
| **Test Data** | Standard board creation |
| **Expected Result** | Board creation completes in < 3 seconds |
| **Actual Result** | Average creation time: 2.1 seconds |
| **Status** | ✅ PASS |
| **Notes** | Performance within acceptable limits |

### TC-PERF-002: Template Loading Time
| Field | Value |
|-------|-------|
| **TC ID** | TC-PERF-002 |
| **Module** | Performance |
| **Test Case Description** | Verify template modal performance |
| **Preconditions** | 1. On create board modal |
| **Test Steps** | 1. Click "Start with template"<br>2. Measure modal load time<br>3. Measure template image loads |
| **Test Data** | Template modal |
| **Expected Result** | Modal opens in < 1 second<br>Images load in < 2 seconds |
| **Actual Result** | Modal: 0.8s, Images: 1.5s average |
| **Status** | ✅ PASS |
| **Notes** | Good performance with lazy loading |

---

## SUMMARY
| Category | Total | Pass | Fail | Partial Pass | Pass Rate |
|----------|-------|------|------|--------------|-----------|
| Functional | 6 | 6 | 0 | 0 | 100% |
| Negative | 5 | 4 | 0 | 1 | 90% |
| Cross-Browser | 4 | 4 | 0 | 0 | 100% |
| Responsive | 3 | 2 | 0 | 1 | 83% |
| Accessibility | 3 | 0 | 1 | 2 | 33% |
| Performance | 2 | 2 | 0 | 0 | 100% |
| **TOTAL** | **23** | **18** | **1** | **4** | **92%** |

**Note:** Two additional exploratory test cases added during execution (TC-EXP-001, TC-EXP-002)