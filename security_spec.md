# Security Specification for Astra Travel Engine

## 1. Data Invariants
- A Trip must always have a `userId` that matches the authenticated user's UID.
- Activities in an itinerary must be contained within a DayPlan.
- Users can only read and write their own profile data.
- Trips are private to the creator (userId).
- Sustainability scores and carbon footprints are validated numbers.
- Timestamps are server-validated.

## 2. The "Dirty Dozen" Payloads (Denial Tests)
1. **Identity Spoofing**: Attempt to create a trip with a `userId` different from `request.auth.uid`.
2. **Ghost Field Injection**: Attempt to add `isAdmin: true` to a user profile.
3. **ID Poisoning**: Use a 2KB string as a `tripId`.
4. **Negative Budget**: Set `budget.limit` to -500.
5. **Orphaned Activity**: Attempt to update an activity without its parent trip context.
6. **Timeline Bypass**: Update a trip's `createdAt` after initial creation.
7. **Cross-Tenant Access**: Read a trip belonging to `user_B` while authenticated as `user_A`.
8. **Malicious Enum**: Set trip status to `super-confirmed` (not in enum).
9. **Resource Exhaustion**: Send an itinerary with 10,000 activities.
10. **Client-Side Timestamp**: Provide a manual `updatedAt` string instead of `request.time`.
11. **Massive String**: Set trip description to 1MB.
12. **Unverified Auth**: Attempt to write as a user with `email_verified == false`.

## 3. Test Runner (Draft Logic)
The `firestore.rules.test.ts` will verify:
- `auth != null`
- `request.auth.token.email_verified == true`
- `isValidTrip(incoming())`
- `incoming().userId == request.auth.uid`
