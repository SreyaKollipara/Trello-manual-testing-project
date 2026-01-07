# Exploratory Testing Session 1

## Session Information
| Field | Details |
|-------|---------|
| **Session ID** | EXP-001 |
| **Feature** | Board Creation |
| **Tester** | John Doe |
| **Date** | January 9, 2026 |
| **Duration** | 90 minutes |
| **Charter** | Explore edge cases and usability aspects of board creation |

## Charter
"Explore the board creation feature to identify usability issues, edge cases, and unexpected behaviors that might not be covered in scripted test cases."

## Tools Used
- Chrome DevTools
- BrowserStack
- Postman (for API verification)
- Screen recording software

## Test Notes

### 1. Keyboard Navigation Exploration
**Time:** 10:00-10:15  
**Focus:** Keyboard-only usage  
**Findings:**
- Tab order is logical (Title → Background → Visibility → Create)
- Color picker not keyboard accessible (BUG identified)
- No keyboard shortcut to open create modal
- Escape key closes modal (good)

### 2. Network Conditions
**Time:** 10:15-10:30  
**Focus:** Unstable network behavior  
**Findings:**
- Offline: Shows good error message with retry
- Slow 3G: Template application fails silently (BUG-002)
- Page refresh during creation: Loses form data (expected)

### 3. Browser Console Interactions
**Time:** 10:30-10:45  
**Focus:** JavaScript errors and warnings  
**Findings:**
- No console errors during normal flow
- Warning: "Image elements do not have [alt] attributes" for template thumbnails
- API calls well-structured with proper error handling

### 4. Data Boundary Testing
**Time:** 10:45-11:00  
**Focus:** Extreme data inputs  
**Findings:**
- Max characters: 512 exactly (truncates at 513)
- Emoji support: ✅ Works well (👍)
- SQL injection attempts: Sanitized properly
- XSS attempts: Blocked by React

### 5. State Transition Testing
**Time:** 11:00-11:15  
**Focus:** Interrupting creation flow  
**Findings:**
- Click outside modal: Closes, loses data (usability concern)
- Browser back button: Works, warns about unsaved changes
- Multiple modals: Can't open two create modals (good)
- Switch tabs during creation: Data preserved

### 6. Visual Consistency
**Time:** 11:15-11:30  
**Focus:** UI across different states  
**Findings:**
- Loading states: Good spinner animation
- Error states: Consistent red color scheme
- Success states: Smooth transition to new board
- Focus states: Inconsistent across browsers

## Bugs Discovered
1. **EXP-BUG-001:** Color picker not keyboard accessible
2. **EXP-BUG-002:** Template images missing alt text
3. **EXP-BUG-003:** Click outside modal loses data without warning
4. **EXP-BUG-004:** Firefox focus ring different from Chrome

## Usability Observations
### Positive:
- Flow is intuitive for new users
- Templates save significant time
- Visual feedback is clear and timely
- Error messages are helpful

### Negative:
- No "Save as Draft" option
- Can't preview template before applying
- No bulk board creation
- Limited background customization options

## Performance Observations
- Initial modal load: < 1s
- Template images lazy load: Good
- Background color change: Instant
- API response times: 200-400ms average

## Accessibility Findings
### Good:
- Semantic HTML structure
- ARIA labels on form fields
- Screen reader announcements work

### Needs Improvement:
- Color contrast on blue background
- Missing alt text on images
- Keyboard navigation gaps
- Focus indicators inconsistent

## Edge Cases Tested
1. **Very long board title:** Handled well with truncation
2. **Special characters:** Most work, some filtered
3. **Duplicate names:** Allowed (design decision)
4. **Multiple rapid creations:** Rate limited (BUG-001)
5. **Different time zones:** Timestamps correct
6. **Cleared cookies:** Redirects to login (expected)

## Recommendations
1. **High Priority:**
   - Add warning before losing unsaved data
   - Fix keyboard navigation for color picker
   - Add alt text to template images

2. **Medium Priority:**
   - Preview template before applying
   - Save draft functionality
   - Consistent focus indicators across browsers

3. **Low Priority:**
   - More background customization options
   - Bulk board creation for admins
   - Template ratings/reviews

## Session Metrics
- **Time spent:** 90 minutes
- **Areas covered:** 8 different aspects
- **Bugs found:** 4 (2 High, 2 Medium)
- **Usability issues:** 6
- **Test ideas generated:** 12 for future test cases

## Follow-up Actions
1. Log formal bugs for high priority issues
2. Share usability findings with UX team
3. Update test cases based on discoveries
4. Schedule follow-up session for accessibility

## Attachments
- [Screen recording](./session-01-recording.mp4)
- [Console logs](./console-logs.txt)
- [Network traces](./network-traces.har)

---
**Session Completed:** 11:30 AM EST  
**Next Session:** January 10, 2026 - Focus on mobile experience