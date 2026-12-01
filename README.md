# Reservation Master

A console waitlist for a restaurant with separate indoor and outdoor lines, each built on a singly linked FIFO queue. Hosts can add, view, seat, and cancel parties.

## How to compile and run

**In Eclipse:** import the `ReservationMaster` folder as an existing project, and put `student.jar` on the build path (it's only needed for the tests).
- **Program:** run `main.ReservationController`.
- **Model only (no view):** run `main.ModelDriver`.
- **Tests:** right-click the `tests` package and choose Run As → JUnit Test. All 79 tests pass.

**From a terminal** (in the `ReservationMaster` folder):

```
javac -d bin src/main/*.java
java -cp bin main.ReservationController
```

To compile and run a test class from a terminal, add `student.jar` to the classpath:

```
javac -d bin -cp student.jar src/main/*.java src/tests/*.java
```

**How the view connects to the model:** every user action goes through `ReservationController`, which calls `ReservationModel` and then passes the result to `ReservationView`. The view keeps no copy of model state. Its only fields are the `Scanner` and the output stream. Each display is built from data the controller just fetched from the model, such as a fresh `Party[]` from `getWaitlist`, so what the host sees always matches the model's current state.

The program survives the bad input named in our scope:
- a non-number or out-of-range menu choice;
- a blank name, or a name with digits or symbols;
- a party size that is not a number, or is zero, negative, or above 20;
- a section answer other than I, O, or E (or E when choosing a line to seat from).

In each case it re-prompts and shows an example of valid input.


## Attribution

| File | Who | How |
|---|---|---|
| `Party.java` | Sreenidhi | reviewed / revised / tested |
| `Section.java` | Tyler | reviewed / revised / tested |
| `ReservationQueue.java` | Sreenidhi | reviewed / revised / tested |
| `ReservationModel.java` | Sreenidhi | reviewed / revised / tested |
| `ModelDriver.java` | Sreenidhi | wrote / reviewed |
| `ReservationView.java` | Tyler | reviewed / revised / tested |
| `ReservationController.java` | Jas | Wrote / reviewed |
| `PartyTest.java` | Sreenidhi | wrote / reviewed |
| `ReservationQueueTest.java` | Sreenidhi | GenAI draft; reviewed / revised |
| `ReservationModelTest.java` | Sreenidhi | Wrote / reviewed |
| `ReservationViewTest.java` | Tyler | GenAI draft; reviewed / revised |
| `ReservationControllerTest.java` | Jas | wrote / reviewed / revised |

### GenAI note

We used Claude for these files and parts:
- **For Deliverable 3:**
  - `ReservationView`;
  - `ReservationViewTest`;
  - `ReservationQueueTest`;
  - the controller's Javadoc;
  - the README
- **For Deliverable 4:**
  - the 'Section' enum;
  - section logic in 'ReservationModel', 'ReservationView', 'ReservationController', and 'ModelDriver';
  - new section-related tests;
  - updates to existing tests;
  - Javadoc comments;
  - the README
- **For Deliverable 5:**
  - organizing and drafting the final presentation
  - summarizing testing, validation, and stretch goal progress
  - drafting individual reflections
  - the README

### Individual Writeups
Individual reflections for Deliverable 5 are located in the writeups/ folder.
