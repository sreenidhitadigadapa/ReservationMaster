### 1. What changed from the spec, and why?

Our original specification described a restaurant waitlist using a single FIFO queue. During development, we made several changes to improve functionality, encapsulation, and reliability. We made `Node` a private nested class inside `ReservationQueue` to prevent other classes from accessing it directly. We also added `hashCode()` to maintain consistency with `equals()` and updated the view methods to handle invalid input and end-of-input without crashing. In Deliverable 4, we implemented case-insensitive cancellation, duplicate rejection, and a maximum party size of 20. Our biggest change was expanding the single waitlist into separate indoor and outdoor waitlists to support different seating preferences.

### 2. What does separation of concerns mean to you after this project?

Before this project, I understood separation of concerns as dividing a program into different classes based on their responsibilities. Now, I understand that it also involves controlling how those classes interact and depend on one another. The model manages data and business logic, the view handles user input and output, and the controller connects them. Each component should be able to perform its responsibilities without needing to understand the internal implementation of the other components.

### 3. Where did keeping the model and view apart pay off?

As the team member primarily responsible for the model, I was able to develop and test `Party`, `ReservationQueue`, and `ReservationModel` independently while my teammates worked on the view and controller. We could run `ModelDriver` and the model tests without needing the console interface. This separation was especially helpful when implementing the indoor and outdoor waitlists because the routing and cancellation logic remained inside the model. The view only needed to collect seating preferences and display the information returned through the controller.

### 4. What did adding your D4 feature reveal about your design, and what would you draw differently if you started over?

Adding separate indoor and outdoor waitlists showed that our queue implementation was reusable. We created two instances of `ReservationQueue` without changing the queue or its nested `Node` class. However, changing the model's method signatures affected the controller, view, `ModelDriver`, and existing tests. If I started over, I would use an `EnumMap<Section, ReservationQueue>` instead of two separate queue fields. I would also store each section's display label and input character in the `Section` enum. This would make adding another seating section, such as a patio, easier and reduce the number of changes required across the application.

### 5. Where did MVC feel like overhead, and how did you handle it?

MVC sometimes felt like overhead because even simple features required changes across multiple classes. For example, the maximum party size was validated in both `Party` and `ReservationView`, and adding seating preferences required updates to the model, view, and controller. We handled this by maintaining clear responsibilities for each component. The view provided immediate feedback to users, while the model enforced the actual business rules. Although this required additional code, it improved reliability and made each component easier to test independently.

### 6. How did your approach to using GenAI shift across all three projects?

Across the three projects, my approach to using GenAI became more intentional and focused. I moved toward providing specific requirements, existing code, and design constraints rather than relying on general solutions. In Reservation Master, we used Claude to assist with Javadoc comments, test cases, documentation, and implementing the section-related changes. I also used GenAI to help identify edge cases, such as duplicate reservations and party size boundaries. This project reinforced the importance of reviewing generated code, understanding how it interacts with existing components, and verifying its behavior through testing. I learned that GenAI is most useful as a tool for supporting development and problem-solving rather than replacing my own understanding of the code.