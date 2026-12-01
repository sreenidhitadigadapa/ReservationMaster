# Reservation Master

A console waitlist for a restaurant with separate indoor and outdoor lines, each built on a singly linked FIFO queue. Hosts can add, view, seat, and cancel parties.

## How to Compile and Run

### In Eclipse

Import the `ReservationMaster` folder as an existing project and put `student.jar` on the build path (it is only needed for the tests).

- **Program:** Run `main.ReservationController` as a Java Application.
- **Model only (no view):** Run `main.ModelDriver` as a Java Application.
- **Tests:** Right-click the `tests` package and choose **Run As → JUnit Test**. All 79 tests pass.

### From a Terminal

Navigate to the `ReservationMaster` folder.

Compile the program:

```bash
javac -d bin src/main/*.java
```

Run the program:

```bash
java -cp bin main.ReservationController
```

Run the model independently:

```bash
java -cp bin main.ModelDriver
```

To compile the program and test classes from a terminal, add `student.jar` to the classpath:

```bash
javac -d bin -cp student.jar src/main/*.java src/tests/*.java
```

To execute the complete test suite, use Eclipse's JUnit Test runner as described above.

## How the View Connects to the Model

Every user action goes through `ReservationController`, which calls `ReservationModel` and then passes the result to `ReservationView`.

The view keeps no copy of model state. Its only fields are the `Scanner` and the output stream. Each display is built from data the controller just fetched from the model, such as a fresh `Party[]` from `getWaitlist`, so what the host sees always matches the model's current state.

## Input Validation

The program survives the bad input named in our scope:

- A non-number or out-of-range menu choice.
- A blank name or a name containing digits or symbols.
- A party size that is not a number, is zero or negative, or is above 20.
- A section answer other than I, O, or E.
- An answer of E when choosing a line to seat from.

In each case, the program re-prompts and shows an example of valid input.

## Final Attribution

| File | Who | How |
|---|---|---|
| `Party.java` | Sreenidhi | Reviewed / revised / tested |
| `Section.java` | Tyler | Reviewed / revised / tested |
| `ReservationQueue.java` | Sreenidhi | Reviewed / revised / tested |
| `ReservationModel.java` | Sreenidhi | Reviewed / revised / tested |
| `ModelDriver.java` | Sreenidhi | Wrote / reviewed |
| `ReservationView.java` | Tyler | Reviewed / revised / tested |
| `ReservationController.java` | Jas | Wrote / reviewed |
| `PartyTest.java` | Sreenidhi | Wrote / reviewed |
| `ReservationQueueTest.java` | Sreenidhi | GenAI draft; reviewed / revised |
| `ReservationModelTest.java` | Sreenidhi | Wrote / reviewed |
| `ReservationViewTest.java` | Tyler | GenAI draft; reviewed / revised |
| `ReservationControllerTest.java` | Jas | Wrote / reviewed / revised |

## GenAI Note

### Deliverable 3

We used Claude to assist with:

- `ReservationView`
- `ReservationViewTest`
- `ReservationQueueTest`
- The controller's Javadoc comments
- The README

### Deliverable 4

We used Claude to assist with:

- The `Section` enum.
- Section logic in `ReservationModel`, `ReservationView`, `ReservationController`, and `ModelDriver`.
- New section-related tests.
- Updates to existing tests.
- Javadoc comments.
- The README.

### Deliverable 5

We used Claude to assist with:

- Organizing and drafting the final presentation.
- Summarizing testing, validation, and stretch goal progress.
- Drafting individual reflections.
- Reviewing and improving the README.

## Individual Writeups

Individual reflections for Deliverable 5 are located in the [`writeups/`](writeups/) folder.
