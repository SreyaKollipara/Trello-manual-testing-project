# Exploratory Testing Charter

## Overview
This document defines the approach, scope, and guidelines for exploratory testing of the Trello board creation feature.

## Mission
Discover usability issues, edge cases, and unexpected behaviors in the board creation feature through time-boxed, focused exploration.

## Testing Focus Areas
### 1. Usability & User Experience
- Intuitiveness of the creation flow
- Clarity of instructions and labels
- Visual design consistency
- Feedback mechanisms

### 2. Accessibility
- Keyboard navigation
- Screen reader compatibility
- Color contrast
- Focus management

### 3. Edge Cases & Boundary Conditions
- Extreme data inputs
- Unusual user behaviors
- Environmental variations
- Error recovery

### 4. Integration & Data Flow
- API interactions
- Data persistence
- State management
- Synchronization

## Session Structure
### Session Duration: 60-90 minutes
1. **Planning (5 mins):** Review charter, set focus
2. **Execution (70-80 mins):** Explore, document findings
3. **Debrief (5 mins):** Summarize, prioritize findings

### Documentation Requirements:
- Session notes with timestamp
- Screenshots/video for bugs
- Console/network logs
- Test ideas for future

## Tools & Setup
### Required:
- Chrome DevTools
- Screen recording software
- BrowserStack access
- Test accounts (free tier)

### Optional:
- Accessibility testing tools (axe, WAVE)
- Network throttling tools
- Mobile devices (real)

## Success Criteria
A successful exploratory session should:
1. Identify at least 2-3 new issues not in scripted tests
2. Generate ideas for 5+ new test cases
3. Provide insights into user experience
4. Validate or challenge existing assumptions

## Risk Areas to Explore
### High Risk:
- Data loss scenarios
- Accessibility violations
- Critical functionality failures

### Medium Risk:
- Usability pain points
- Performance under load
- Cross-browser inconsistencies

### Low Risk:
- Cosmetic issues
- Minor annoyances
- Enhancement opportunities

## Reporting Template
Each session should produce:
1. **Session Summary:** What was tested, key findings
2. **Bugs Found:** List with severity assessment
3. **Observations:** Usability, performance, etc.
4. **Recommendations:** For development and testing
5. **Test Ideas:** For future test cases

## Charter Variations
### Charter 1: First-Time User Experience
**Focus:** New user trying to create first board  
**Time:** 60 minutes  
**Goals:** Identify onboarding pain points

### Charter 2: Power User Workflow
**Focus:** Creating multiple boards rapidly  
**Time:** 90 minutes  
**Goals:** Efficiency, shortcuts, bulk operations

### Charter 3: Accessibility Deep Dive
**Focus:** WCAG 2.1 AA compliance  
**Time:** 90 minutes  
**Goals:** Full accessibility assessment

### Charter 4: Mobile Experience
**Focus:** Mobile browser and responsive design  
**Time:** 60 minutes  
**Goals:** Mobile usability issues

## Rules of Engagement
1. **Time-box:** Strict 90-minute sessions
2. **Documentation:** Continuous note-taking
3. **Bug Reporting:** Immediate logging of critical issues
4. **Scope:** Stay within charter focus
5. **Collaboration:** Pair testing encouraged

## Metrics to Track
- Session duration
- Areas covered
- Bugs found (by severity)
- Test ideas generated
- Follow-up actions identified

## Review Process
1. Session notes reviewed by QA lead
2. Bugs triaged within 24 hours
3. Findings shared in team meeting
4. Test cases updated based on insights

---
**Charter Version:** 1.0  
**Effective Date:** January 5, 2026  
**Owner:** QA Team