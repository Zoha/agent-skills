# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Explain the Logic Change (logic-)

**Impact:** CRITICAL
**Description:** Every change is stated as what the system does today and what it does instead, in terms of behavior rather than code. The reader should be able to picture the old flow and the new flow without opening a file.

## 2. Orient the Reader (reader-)

**Impact:** HIGH
**Description:** The explanation opens with the current problem in plain steps, before any proposed changes, and every component is named by what it does so the reader never has to hold a mental map of internal names.

## 3. Shape the Explanation (shape-)

**Impact:** HIGH
**Description:** Branching failure cases are shown as an old-vs-new table, and the explanation closes with the net effect on the user, the order of work, and what to watch.

## 4. Respect the Boundary (scope-)

**Impact:** MEDIUM
**Description:** Ideas that no longer fit are flagged in one line each, and implementation details stay out unless the reader asks for them - with the deeper version offered at the end instead of forced upfront.
