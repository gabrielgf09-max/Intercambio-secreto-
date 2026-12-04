# Firestore Security Specification

## 1. Data Invariants
1. A `Room` can only be created by an authenticated, email-verified user whose `uid` matches `organizerUid`, with initial `status == 'open'`, `participantCount == 0`, valid `code` matching the document ID, and server timestamps (`createdAt == request.time`, `updatedAt == request.time`).
2. `Room.participantCount` is an integer bounded strictly between `0` and `20`. Joining a room increments `participantCount` by `1` atomically with creating `/participants/{request.auth.uid}` and is denied once `participantCount >= 20`.
3. Leaving a room decrements `participantCount` by `1` atomically with deleting `/participants/{request.auth.uid}` while `status == 'open'`.
4. Once a `Room` transitions to `status == 'drawn'`, it is terminally locked against further updates.
5. A `RoomParticipant` cannot exist without an existing parent `Room` whose `status == 'open'`, `participantCount < 20`, and matching `organizerUid`.
6. Only the authenticated user matching `participantUid` may create or update their own `RoomParticipant` profile, and only while the parent room is `'open'`.
7. `RoomAssignment` documents can only be created by the parent room's organizer in the exact atomic batch that transitions the parent room from `'open'` to `'drawn'` (`getAfter` status `'drawn'` and `updatedAt == request.time`, using a single `getAfter` lookup per assignment so batches of up to 20 participants stay within Firestore's 20-lookup batch cap), and `giverUid` can never equal `recipientUid`.
8. Only the authenticated user matching `giverUid` may read their own `RoomAssignment` document; neither other participants nor the organizer can read someone else's assignment.
9. List queries on `/rooms`, `/participants`, and `/assignments` never invoke `get()`/`exists()` and enforce `resource.data` ownership/membership directly.
10. Only the email-verified organizer of a `Room` may delete the room; deleting `participants` of a `'drawn'` room or deleting `assignments` is permitted solely for the organizer after the parent `Room` has been deleted (`!exists`), allowing chunked cleanup without hitting batch lookup caps.

## 2. The "Dirty Dozen" Attack Payloads
1. Unauthenticated room creation (`request.auth == null`).
2. Creating a room spoofing another user's `organizerUid` or initial `participantCount != 0`.
3. Creating a room directly in terminal `status: 'drawn'`.
4. Creating a room with a shadow/ghost field (`isAdmin: true`).
5. Creating a room with forged client timestamp (`createdAt != request.time`).
6. Updating a room after `status` has reached `'drawn'`.
7. Registering a 21st participant when `participantCount == 20` or registering in a missing/drawn room.
8. Incrementing `participantCount` without atomically creating `/participants/{request.auth.uid}`, or impersonating another `participantUid`.
9. Spoofing `organizerUid` inside a `RoomParticipant` document (mismatched with parent `Room`).
10. Creating a self-assignment (`giverUid == recipientUid`) in `/assignments/{giverUid}`.
11. Creating an assignment outside an atomic draw batch (parent room remains `'open'` or `updatedAt != request.time`).
12. Reading another user's private `RoomAssignment` document or scraping `/rooms` via unfiltered `list`.
