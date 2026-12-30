# Low-level design exercises

Three Java design rounds, each built around a rule that a naive implementation can break. Spend 30 minutes per round. Start by writing a failing scenario and finish by explaining which object owns the rule.

## Round 1 · Parcel lockers

A campus courier deposits one parcel per locker. Lockers come in three sizes. Always choose the smallest available size that fits. Break ties by locker ID.

| Object | Responsibility |
| --- | --- |
| Parcel | Store an immutable parcel ID and required size |
| Locker | Reject invalid transitions between empty and occupied |
| AllocationPolicy | Pick a candidate from the available lockers |
| LockerService | Coordinate assignment and collection across lockers |

Sketch these operations in Java before implementing them.

```java
interface LockerService {
    Optional<String> deposit(Parcel parcel);
    Optional<Parcel> collect(String lockerId, String parcelId);
}
```

**Trace** — start with S1, M1 and M2. Deposit a medium parcel, then a small parcel. M1 and S1 should be occupied. Collecting the small parcel from M1 must fail without changing either locker.

<details>
<summary>Design review</summary>

Choosing a candidate and marking it occupied must happen as one operation relative to competing deposits. In a single-process prototype, protect that operation with one service lock. Check for a duplicate parcel ID before allocating a second locker. The policy can operate on immutable descriptions so it cannot mutate a locker behind the service's back.

</details>

## Round 2 · Workshop waiting list

A workshop has two seats and a FIFO waiting list. A student can hold one position. Cancellation promotes the oldest waiting student. Repeating a cancellation must never promote a second student.

| Event | Confirmed | Waiting |
| --- | --- | --- |
| Join A, B, C, D | A, B | C, D |
| Cancel B | A, C | D |
| Cancel B again | A, C | D |
| Cancel D | A, C | Empty |

**Design task** — model the state transitions and return a result that tells the caller whether anyone was promoted. Keep email delivery outside the queue logic.

<details>
<summary>Design review</summary>

Use a set for confirmed IDs and a LinkedHashSet for waiting IDs. A set rejects duplicate entries, and iteration order in the waiting set records arrival order. Promote only when removal from the confirmed set succeeds. Removing a waiting student leaves capacity unchanged.

Try adding a priority group for graduating students. Define how to preserve FIFO within a group and whether new arrivals can indefinitely delay existing students.

</details>

## Round 3 · Print pricing

A department covers up to ₹20 per order in printing costs. Binding costs ₹15 per copy and the subsidy excludes binding. A student prints two copies with ₹12 of total printing charges.

**Predict the invoice** — applying the subsidy to the whole bill produces ₹22. The contract requires ₹30 because only the ₹12 printing charge can be waived.

<details>
<summary>Design review</summary>

Separate the print charge from finishing fees. Compose a subsidized print policy inside a binding policy. Keep money in integer paise and clamp the print charge at zero. Return a breakdown so the receipt explains the discount.

| Test | Print cost | Copies bound | Expected payable |
| --- | ---: | ---: | ---: |
| Below subsidy | ₹12 | 2 | ₹30 |
| Exactly at limit | ₹20 | 0 | ₹0 |
| Above subsidy | ₹35 | 1 | ₹30 |

Extend the [Java print desk lab](https://github.com/akshaydamarla/oop-print-desk) with this rule.

</details>

## Self-review

- [ ] I can name the state that must stay valid after each public method.
- [ ] I tested a repeated request, a failed operation and a boundary value.
- [ ] A new allocation or pricing policy can be added without rewriting unrelated code.
- [ ] I can describe what changes when two threads call the service at once.
