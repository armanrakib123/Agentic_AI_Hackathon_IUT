# Bug Report

## 1. Authentication : Duplicate Username Registration
- **Path:** `app/routers/auth.py`
- **Bug & Cause:** When a user tried to register with an already existing username within the same organization, the endpoint returned a JSON representation of the existing user with a `200 OK` instead of raising a `409 USERNAME_TAKEN` error. This violated the API contract and allowed an attacker to confirm if a username exists, bypassing the intended registration constraints.
- **Fix:** Replaced the return statement with `raise AppError(409, "USERNAME_TAKEN", "Username taken")` to comply with the business rules.

## 2. Token Security: Refresh Token Reuse
- **Path:** `app/routers/auth.py`, `app/auth.py`
- **Bug & Cause:** In `app/routers/auth.py`, the `POST /auth/refresh` endpoint generated a new pair of access and refresh tokens but failed to revoke the presented refresh token. Furthermore, in `app/auth.py`, `get_token_payload` checked if `payload.get("sub") in _revoked_tokens` to detect revocation, whereas `revoke_access_token` stored the `jti` token ID. Comparing a `sub` User ID against a list of `jti` strings silently failed, meaning tokens were never actually revoked.
- **Fix:** 
  - Updated `app/auth.py` to compare `payload.get("jti")` in `_revoked_tokens`.
  - Added `revoke_token` and `is_token_revoked` helper functions.
  - In `app/routers/auth.py`, called `revoke_token(data["jti"])` upon successful refresh, and explicitly checked `is_token_revoked` before accepting a refresh token, ensuring single-use.

## 3. Booking Logic : Double-Booking Back-to-Back
- **Path:** `app/routers/bookings.py`
- **Bug & Cause:** The `_has_conflict` helper function evaluated conflicts by checking if `existing.start_time <= end and start <= existing.end_time`. This inclusive evaluation wrongly flagged back-to-back bookings as conflicts, violating the business rule stating that back-to-back bookings are allowed.
- **Fix:** Changed the bounds check to strictly less than `<` for overlapping comparisons, matching the mathematical overlap definition `existing.start < new.end AND new.start < existing.end`.

## 4. Refund Calculation: Incorrect Notice Logic
- **Path:** `app/routers/bookings.py`
- **Bug & Cause:** The refund policy dictates 100% refund for $\ge$ 48 hours notice, 50% for $\ge$ 24 hours, and 0% for $< 24$ hours. The original logic converted notice into integer hours and used `notice_hours > 48`, meaning exactly 48 hours would fall to the 50% tier. Additionally, the fallback `else:` block incorrectly set the refund to 50% instead of 0%.
- **Fix:** Switched to evaluating directly against `timedelta(hours=48)` using `>=` and corrected the fallback `else:` block to `refund_percent = 0`.

## 5. Cache Invalidation Bug: Missing Usage Report Updates
- **Path:** `app/routers/bookings.py`
- **Bug & Cause:** Creating a booking successfully recorded the creation via `stats.record_create` and invalidated the availability cache, but completely missed invalidating the usage report cache `cache.invalidate_report`. Consequent calls to `GET /admin/usage-report` returned stale data lacking the newly created booking.
- **Fix:** Appended `cache.invalidate_report(user.org_id)` in the `create_booking` endpoint after successful persistence.

## 6. Pagination Bug: Incorrect List Bookings Ordering
- **Path:** `app/routers/bookings.py`
- **Bug & Cause:** `list_bookings` retrieved bookings sorted by `Booking.start_time.desc()` and used `offset(page * limit)`. The business rules require sorting ascending by `start_time` ties by `id` asc. Moreover, since page is 1-indexed, an offset of `page * limit` skipped the first page entirely and `limit(10)` ignored the user-provided `limit` variable.
- **Fix:** Modified the `.order_by` to use `Booking.start_time.asc()`, updated `.offset()` to use `(page - 1) * limit`, and changed `.limit(10)` to `.limit(limit)`.

## 7. Data Leak: Cross-Tenant Export Data Leak
- **Path:** `app/services/export.py`
- **Bug & Cause:** When an administrator requested an export with `include_all=True` and supplied a `room_id`, the function called `fetch_bookings_raw(db, room_id)`. `fetch_bookings_raw` executed a raw lookup that completely bypassed the `org_id` filtering constraint. An admin could supply a `room_id` belonging to another organization and dump all of their bookings, causing a severe multi-tenancy violation.
- **Fix:** Swapped `fetch_bookings_raw` with the secure `_fetch_scoped(db, org_id, None, room_id)` which inherently joins the `Room` table and enforces `Room.org_id == org_id`.

## 8. Concurrency: State & Database Race Conditions
- **Paths:** 
  - `app/routers/bookings.py`
  - `app/services/ratelimit.py` 
  - `app/services/reference.py` 
  - `app/services/stats.py`
- **Bug & Cause:** The FastAPI endpoints inherently handle requests concurrently via threads.
  - In `bookings.py`, `time.sleep` in `_pricing_warmup()` and `_quota_audit()` allowed concurrent requests to slip past the `_has_conflict` and `_check_quota` validations before the first write committed, permitting room double-booking and quota violations. Simultaneous calls to `cancel_booking` allowed double refunds.
  - In `ratelimit.py`, `reference.py`, and `stats.py`, concurrent reads/writes to module-level variables `_buckets`, `_counter`, `_stats` corrupted state due to non-atomic `get-modify-set` operations combined with artificial `time.sleep()` blocks.
- **Fix:** Introduced thread-safety using Python's `threading.Lock()` across all modules. 
  - Wrapped `ratelimit`, `reference`, and `stats` updates in `with _lock:` context managers.
  - Added a global `_booking_lock` in `app/routers/bookings.py` that wraps the critical database queries in `create_booking` and `cancel_booking`, ensuring read-modify-write sequences are strictly serialized across threads, satisfying correctness under concurrent load.