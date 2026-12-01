### Individual Reflection - Tyler Santiago

### 1. What did we build, and what changed from the spec?
We built the MVP from our scope: add a party, view the next party, seat, cancel, count, and a console menu. For D4 we split the single waitlist in our D2 spec into indoor and outdoor lines. We dropped reservation types and table availability, because scheduled times don't fit a FIFO line and table matching is a separate system. A maximum party size of 20 has been set as well as case-insensitive equalsReservationModelTest.

### 2. What does "separation of concerns" mean to me now?
I previously thought it meant that the view prints, the model stores, and to keep them in different files. Now I think of it as every rule has one owner, and each class has one reason to change.

### 3. Where did keeping the model and view apart pay off?
Mostly in D4. A second line was just a second instance of the same queue, and cancelling across both lines was one expression. Because the controller turns null and false into messages, the view never needed to know how the model reports "empty" or "not found."

### 4. What did D4 reveal, and what would I draw differently?
It showed that the list of sections was spelled out by hand in too many places. The Section enum also had to cross the model/view line, so adding a patio would mean editing the view too. If I started over, I would store the queues in an EnumMap<Section, ReservationQueue>, put each section's label and input letter on the enum itself, and keep the size limit in a single Party.MAX_SIZE constant.

### 5. Where did MVC feel like overhead?
Some controller methods, like viewPartyCount, are mostly pass-throughs: ask the model, hand the result to the view. Validating input twice (the view re-prompts, the model throws) also felt redundant at first. We also skipped an observer pattern, as the spec argued: in a single-threaded console app, the controller always knows when the model changed.

### 6. What did I learn about using GenAI?
For the D1 scope we used none. In the D2 spec we used it as a checker, to catch inconsistencies between sections and brainstorm normal and bad-input test cases. By D3 and D4, we were confident in how to make the project so genAI was used solely for reviewing and revising. What it let us do that we couldn't have done in the time we had was cover input edge cases thoroughly.
