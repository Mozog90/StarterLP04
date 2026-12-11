# AD361 LP04 – Black-Box Testing, Part 2

## Step 1: Conditions and Actions

### Conditions

1. The check-in date is before the checkout date.
2. The reservation is between 1 and 31 nights.
3. There are between 1 and 12 guests.
4. All requested nights are available.
5. The reservation has more than five guests.

### Actions

1. Create a reservation in the Pending state.
2. Calculate the price using $200 per night and a $50 cleaning fee.
3. Add $25 per night for each guest over five.
4. Raise a `ValueError` for invalid reservation information.
5. Raise an `UnavailableError` when a requested night is unavailable.

## Step 2: Decision Table

| Conditions and Actions       | R1  | R2  | R3  | R4  | R5  | R6  |
| ---------------------------- | :-: | :-: | :-: | :-: | :-: | :-: |
| Dates valid                  |  T  |  T  |  F  |  T  |  T  |  T  |
| Nights valid                 |  T  |  T  |  -  |  F  |  T  |  T  |
| Guests valid                 |  T  |  T  |  -  |  -  |  F  |  T  |
| All nights available         |  T  |  T  |  -  |  -  |  -  |  F  |
| More than five guests        |  F  |  T  |  -  |  -  |  -  |  -  |
| **Create reservation**       |  X  |  X  |     |     |     |     |
| **Calculate standard price** |  X  |  X  |     |     |     |     |
| **Add extra guest fee**      |     |  X  |     |     |     |     |
| **Raise ValueError**         |     |     |  X  |  X  |  X  |     |
| **Raise UnavailableError**   |     |     |     |     |     |  X  |

T = True, F = False, - = Doesn't matter, X = Expected action.

## Step 3: Decision Table Test Cases

### TC01 – Valid Reservation Without Extra Guest Fee

- **Rule:** R1
- **Check-in:** January 10, 2027
- **Checkout:** January 13, 2027
- **Nights:** 3
- **Guests:** 3
- **Availability:** All nights available
- **Conditions:** Valid dates, nights, guests, and availability; no extra guest fee.
- **Expected Action:** Create reservation in Pending state.
- **Expected Price:** $650 (3 × $200 + $50 cleaning fee).

### TC02 – Valid Reservation With Extra Guest Fee

- **Rule:** R2
- **Check-in:** January 10, 2027
- **Checkout:** January 13, 2027
- **Nights:** 3
- **Guests:** 7
- **Availability:** All nights available
- **Conditions:** All reservation information is valid; two guests exceed the five-guest threshold.
- **Expected Action:** Create reservation and apply extra guest fee.
- **Expected Price:** $800 ($600 lodging + $50 cleaning + $150 extra guests).

### TC03 – Invalid Dates

- **Rule:** R3
- **Check-in:** January 13, 2027
- **Checkout:** January 10, 2027
- **Guests:** 3
- **Availability:** Available
- **Conditions:** Check-in is after checkout.
- **Expected Action:** Reject reservation.
- **Expected Exception:** `ValueError`.

### TC04 – Reservation Exceeds Maximum Nights

- **Rule:** R4
- **Check-in:** January 1, 2027
- **Checkout:** February 2, 2027
- **Nights:** 32
- **Guests:** 3
- **Availability:** All nights available
- **Conditions:** Valid date order and guest count, but stay exceeds 31 nights.
- **Expected Action:** Reject reservation.
- **Expected Exception:** `ValueError`.

### TC05 – Too Many Guests

- **Rule:** R5
- **Check-in:** January 10, 2027
- **Checkout:** January 13, 2027
- **Nights:** 3
- **Guests:** 13
- **Availability:** All nights available
- **Conditions:** Dates and nights are valid, but guest count exceeds 12.
- **Expected Action:** Reject reservation.
- **Expected Exception:** `ValueError`.

### TC06 – Requested Night Unavailable

- **Rule:** R6
- **Check-in:** January 10, 2027
- **Checkout:** January 13, 2027
- **Nights:** 3
- **Guests:** 3
- **Availability:** January 11 is unavailable.
- **Conditions:** Dates, nights, and guests are valid, but not every requested night is available.
- **Expected Action:** Reject reservation.
- **Expected Exception:** `UnavailableError`.

## Step 4: Reservation States and Events

### Reservation States

1. **Pending** – The reservation has been created but payment hasn't been completed.
2. **Confirmed** – Payment was successful, and the reservation is confirmed.
3. **Checked In** – The guest has checked in on the scheduled date.
4. **Completed** – The guest has checked out, and the reservation is finished.
5. **Cancelled** – The reservation was cancelled or payment failed.

### Events

1. Payment succeeds.
2. Payment fails.
3. Guest cancels the reservation.
4. Guest checks in.
5. Guest checks out.

## Step 5: State Transition Table

| Current State | Event                            | Expected State | Expected Result             | Type    |
| ------------- | -------------------------------- | -------------- | --------------------------- | ------- |
| Pending       | Payment succeeds                 | Confirmed      | Reservation is confirmed    | Valid   |
| Pending       | Payment fails                    | Cancelled      | Reservation is cancelled    | Valid   |
| Pending       | Guest cancels                    | Cancelled      | Reservation is cancelled    | Valid   |
| Confirmed     | Guest cancels                    | Cancelled      | Reservation is cancelled    | Valid   |
| Confirmed     | Guest checks in on check-in date | Checked In     | Guest is checked in         | Valid   |
| Checked In    | Guest checks out after checkout  | Completed      | Reservation is completed    | Valid   |
| Pending       | Guest attempts to check in       | Pending        | InvalidStateError is raised | Invalid |
| Cancelled     | Payment succeeds                 | Cancelled      | InvalidStateError is raised | Invalid |
| Completed     | Guest attempts to cancel         | Completed      | InvalidStateError is raised | Invalid |

The table includes six valid transitions and three invalid transitions.

Invalid transitions should raise an `InvalidStateError` without changing the reservation's current state.

## Step 6: State Transition Test Cases

| Test ID | Starting State | Event                                                                              | Expected State | Expected Result                                  | Type           |
| ------- | -------------- | ---------------------------------------------------------------------------------- | -------------- | ------------------------------------------------ | -------------- |
| ST01    | Pending        | Payment succeeds                                                                   | Confirmed      | Reservation becomes confirmed                    | Valid          |
| ST02    | Pending        | Payment fails                                                                      | Cancelled      | Reservation is cancelled                         | Valid          |
| ST03    | Pending        | Guest cancels                                                                      | Cancelled      | Reservation is cancelled                         | Valid          |
| ST04    | Confirmed      | Guest cancels                                                                      | Cancelled      | Reservation is cancelled                         | Valid          |
| ST05    | Confirmed      | Guest checks in on check-in date                                                   | Checked In     | Guest successfully checks in                     | Valid          |
| ST06    | Checked In     | Guest checks out after checkout                                                    | Completed      | Reservation is completed                         | Valid          |
| ST07    | Pending        | Guest attempts to check in                                                         | Pending        | InvalidStateError is raised                      | Invalid        |
| ST08    | Cancelled      | Payment succeeds                                                                   | Cancelled      | InvalidStateError is raised                      | Invalid        |
| ST09    | Completed      | Guest attempts to cancel                                                           | Completed      | InvalidStateError is raised                      | Invalid        |
| ST10    | Pending        | Payment succeeds, guest checks in on check-in date, then checks out after checkout | Completed      | Full reservation sequence completes successfully | Valid sequence |
| ST11    | Pending        | Payment succeeds, then guest cancels                                               | Cancelled      | Confirmed reservation is successfully cancelled  | Valid sequence |

### ST10 – Complete Reservation Sequence

1. Create a valid reservation in the Pending state.
2. Complete payment successfully. Expected state: Confirmed.
3. Check in on the reservation's check-in date. Expected state: Checked In.
4. Check out after the checkout date. Expected state: Completed.

**Expected Result:** The reservation successfully moves through every step and ends in the Completed state.

### ST11 – Cancellation Sequence

1. Create a valid reservation in the Pending state.
2. Complete payment successfully. Expected state: Confirmed.
3. Cancel the reservation. Expected state: Cancelled.

**Expected Result:** The reservation ends in the Cancelled state and cannot change states afterward.

### State Transition Testing Summary

I created 11 state transition test cases covering the six valid transitions, three invalid transitions, one complete reservation sequence, and one cancellation sequence.

The tests check that reservations move between states correctly and that invalid transitions raise an error instead of changing the reservation's state.

Since the application code wasn't provided, these are designed test cases based on the requirements rather than executed tests.
