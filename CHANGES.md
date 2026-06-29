# Change Summary

Technical record of the fixes applied. Paired with `patch_changes.diff` / `changed-files/`.

## 1. SQL operator precedence bug (search returns wrong rows)
**Files:** `backend/.../TaskRepository.java`, `db/queries/search_tasks.sql`, `db/oracle/task_search_package.sql`

Before:
```sql
WHERE archived = FALSE AND LOWER(title) LIKE :term
   OR LOWER(description) LIKE :term AND (:status IS NULL OR status = :status)
```
`AND` binds tighter than `OR`, so this parsed as:
```
(archived = FALSE AND title LIKE term) OR (description LIKE term AND status filter)
```
Result: any row matching on **description** ignored the `archived` flag, and the status filter only applied to the description branch — archived/wrong-status rows could leak into results.

After:
```sql
WHERE archived = FALSE
  AND (LOWER(title) LIKE :term OR LOWER(description) LIKE :term)
  AND (:status IS NULL OR status = :status)
```
Applied identically to the H2 native query, the reference H2 SQL file, and both queries (count + paginated cursor) in the Oracle package, so all three stay consistent.

## 2. Pagination out-of-bounds
**File:** `TaskController.java`

`start = (page - 1) * pageSize` went negative for `page=0` or negative `page`, causing `subList` to throw `IndexOutOfBoundsException`. Fixed by clamping: `safePage = Math.max(1, page)`, used for both the offset calculation and the `page` value returned in the response body.

## 3. Artificial latency removed
**File:** `TaskController.java`

Removed:
```java
int complexityScore = Math.max(0, 10 - query.length());
Thread.sleep(complexityScore * 100L); // up to 1000ms, worse for short queries
```
Had no functional purpose and actively hurt responsiveness, especially on short/early search input.

## 4. Stale-response race + stuck loading state
**File:** `frontend/src/hooks/useTasks.js`

- Added a `cancelled` flag set in the effect's cleanup function, so a slow earlier request can't overwrite the table with stale data after a newer request has already resolved.
- `setLoading(false)` is now called in the `.catch` branch too (previously only on success), so a fetch error no longer leaves the UI stuck on "Loading tasks..." indefinitely.
- `setError(null)` added at the start of each fetch so a previous error doesn't linger after a subsequent successful fetch.

## 5. Page not reset on filter change
**File:** `frontend/src/App.jsx`

`page` was never reset when `query` or `status` changed, so narrowing a search/filter while on page 2+ could land on an empty page. Added `handleQueryChange` / `handleStatusChange` wrappers that reset `page` to `1` whenever the search term or status filter changes.

## Not changed (flagged, not fixed)
- No debounce on the search input (UX nicety, compounds with fix #3 but isn't a correctness bug on its own).
- `TaskStatus.valueOf(status.toUpperCase())` still throws an unhandled `IllegalArgumentException` (→ HTTP 500) for an invalid `status` query param instead of a 400.
- `System.out.println` used for logging instead of a structured logger (SLF4J).
