# Cameron Kucic Rank Update

## Goal

Update Cameron Kucic's biography to reflect his promotion to Major.

## User-visible behavior

The biography identifies him as Major, rather than Captain, in Military Leadership and both Current Service paragraphs. The military-education name "Field Artillery Captain's Career Course" remains unchanged because it names a course, not Cameron's rank.

## Non-goals

- Do not alter other biography details, role descriptions, awards, or military course names.
- Do not change other agents' ranks or general site content.

## Acceptance criteria

- Given Cameron Kucic's Military Leadership biography paragraph, when the updated content is rendered, it identifies him as "Major Kucic".
- Given the first Current Service paragraph, when the updated content is rendered, it identifies him as "Major Kucic" and preserves the course name "Field Artillery Captain's Career Course".
- Given the second Current Service paragraph, when the updated content is rendered, it identifies him as "Major Kucic's".
- Given the content build, when `node scripts/build-content.js` runs, it completes successfully.

## Constraints

- Source content is in `src/content.js`; generated content must be produced by the documented build script if that is the repository convention.
- Limit edits to the three biographical rank references and this spec.

## Plan and rollback

1. Replace the three personal-rank references in `src/content.js`; leave the named course untouched. Verify exactly three relevant references read Major and run `node scripts/build-content.js`.
2. Review the diff, create a focused branch and PR.

Rollback: revert the rank-only content change (and remove this spec if reverting the whole change); no data migration or other behavior change is involved.

## Assumptions and open questions

- ASSUMPTION: The user's statement that the biography has three rank references refers to the two titles in Current Service plus the one in Military Leadership; the Captain's Career Course is a proper course name and must remain intact.
