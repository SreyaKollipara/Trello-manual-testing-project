# Bugs Summary Report

## Overview
**Project:** Trello Board Creation Feature  
**Testing Cycle:** 1.0  
**Report Date:** January 10, 2026  
**Total Bugs Found:** 12  
**Open Bugs:** 5  
**Closed Bugs:** 7

## Bug Statistics
| Severity | Total | Open | Closed | % of Total |
|----------|-------|------|--------|------------|
| Critical | 2 | 1 | 1 | 16.7% |
| High | 4 | 2 | 2 | 33.3% |
| Medium | 4 | 2 | 2 | 33.3% |
| Low | 2 | 0 | 2 | 16.7% |
| **Total** | **12** | **5** | **7** | **100%** |

## Bug Status Distribution
| Status | Count | Percentage |
|--------|-------|------------|
| New | 2 | 16.7% |
| In Progress | 3 | 25.0% |
| Fixed | 4 | 33.3% |
| Closed | 3 | 25.0% |
| Reopened | 0 | 0% |

## Bug Trend
| Date | New Bugs | Closed Bugs | Open Bugs |
|------|----------|-------------|-----------|
| 2026-01-08 | 5 | 0 | 5 |
| 2026-01-09 | 4 | 3 | 6 |
| 2026-01-10 | 3 | 4 | 5 |

## Top 5 Critical/High Bugs
1. **BUG-001:** API rate limit too restrictive (5 requests/2min) - blocks power users
2. **BUG-003:** Board data loss on page refresh
3. **BUG-006:** Template application fails silently
4. **BUG-011:** Color contrast accessibility violation
5. **BUG-012:** Mobile touch target too small

## Bug Breakdown by Module
| Module | Critical | High | Medium | Low | Total |
|--------|----------|------|--------|-----|-------|
| Board Creation | 1 | 2 | 1 | 0 | 4 |
| Templates | 0 | 1 | 2 | 0 | 3 |
| UI/UX | 0 | 0 | 1 | 2 | 3 |
| Accessibility | 1 | 1 | 0 | 0 | 2 |

## Age of Open Bugs
| Bug ID | Days Open | Severity | Assigned To |
|--------|-----------|----------|-------------|
| BUG-001 | 3 | Critical | Dev Team |
| BUG-011 | 2 | Critical | UX Team |
| BUG-006 | 2 | High | Backend Dev |
| BUG-008 | 1 | Medium | Frontend Dev |
| BUG-010 | 1 | Medium | Frontend Dev |

## Bug Resolution Metrics
| Metric | Value |
|--------|-------|
| Average Time to Fix | 1.5 days |
| Average Time to Close | 2 days |
| Reopen Rate | 0% |
| Fix Validation Rate | 100% |

## Recommendations
1. **Immediate Action:** Fix BUG-001 (blocking issue)
2. **High Priority:** Address accessibility bugs (BUG-011)
3. **Sprint Planning:** Include remaining bugs in next sprint
4. **Process Improvement:** Add more negative test cases for edge scenarios

## Attachments
- [Detailed Bug Reports](./sample-bugs/)
- [Bug Dashboard Screenshot](./bug-dashboard.png)
- [Regression Test Results](./regression-results.md)