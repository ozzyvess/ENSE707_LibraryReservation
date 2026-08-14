# Requirements Traceability Matrix

| Requirement ID | Requirement Summary | Acceptance Criteria | Test Case | Status |
|---|---|---|---|---|
| REQ-LIB-01 | Reserve only available book | AC-01 | ReserveBook_AvailableBookAndValidMember_ReturnsSuccess; ReserveBook_AvailableBook_MarksBookAsReserved | Passed |
| REQ-LIB-02 | Reject empty member ID | AC-02 | Member_EmptyMemberId_ThrowsException | Passed |
| REQ-LIB-03 | Reject already reserved book | AC-03 | ReserveBook_AlreadyReservedBook_ReturnsFailure | Passed |
| REQ-LIB-04 | Return clear success or failure message | AC-04 | ReserveBook_NullBook_ReturnsClearFailureMessage; ReserveBook_NullMember_ReturnsClearFailureMessage | Passed |

Traceability helps the team check whether each requirement has test evidence. It also supports change management because if a requirement changes, the related test cases can be identified, reviewed, and updated.

## Managing Requirement Change

**New requirement:** REQ-LIB-05: A member cannot reserve more than one book at the same time.

**Which class may need to change?**
`ReservationService` would need to change the most, since it's responsible for deciding whether a reservation is allowed. It would need a way to check how many books a given member currently has reserved before allowing a new reservation. This might also require a small change to `Member` or a new tracking mechanism (e.g. a list of active reservations per member), since currently `Member` has no knowledge of what it has reserved.

**Which test cases need to be added?**
- A test confirming a member with zero current reservations can successfully reserve a book (already covered by existing tests)
- A test confirming a member who already has one active reservation is rejected when trying to reserve a second book
- A test confirming the rejection message clearly explains why the reservation failed (e.g. "You already have an active reservation")
- A test confirming that once a member's existing reservation is returned/cancelled (if that feature existed), they can reserve again

**What should be added to the RTM?**
A new row for REQ-LIB-05, linked to a new acceptance criterion (e.g. AC-05: "Given a member with an existing active reservation, when they attempt to reserve another book, then the reservation fails") and the new test case names covering this rule, once implemented.

