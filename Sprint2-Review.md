## Sprint Review Summary

### Sprint Goal
- The goal of this sprint was to enhance the interactivity and functionality of the EduKATE picture block programming system. Our main objectives were to optimize drag-and-drop behavior, refine snapping logic, improve UI consistency, and implement the foundational features of the Repeat Block, delivering a smoother, more intuitive, and engaging user experience.

### Items Completed ("Done")
The following items were completed and met our Definition of Done:

- Optimized drag interaction: Improved responsiveness, resolved key bugs in block appearance during drag, and polished magnetic snapping logic.
- Refined snapping and connection logic: Rewrote the `tryConnect()` mechanism and added dynamic alignment to ensure clean and logical block chaining.
- Repeat Block implementation: Developed resizable containers, connection notches, and partial logic for repetition control and block embedding.
- UI/UX polish: Added glow effects for block states, implemented click sound feedback, modernized spacing and visuals, and improved progress indicator styling.
- Code structure improvements: Each subgroup contributed to modular feature branches, ensuring isolated development and clean merges.

### Demonstration
The team presented as each small group:

- Smooth drag-and-drop interactions with snapping alignment.
- Basic use of the Repeat Block with dynamic resizing and embedded block handling.
- Visual and audio feedback features like glowing blocks and click sounds.

Team members also answered questions from tutors and clients regarding the process of implementation and future roadmap.


### Stakeholder Feedback
- **Tutor** suggested that we should strengthen communication and collaboration with the client.
- **Client** provided the following feedback:
  - They are satisfied with the current separated functional modules.
  - They look forward to the integration of all features into a complete version.
  - They expect the Repeat Block to be more functional, as it is currently just a shape model.
  - They suggested a clearer distinction between the *virtual* and *physical* modules.

### Product Backlog Update
Based on the feedback, we have added the following items to the Product Backlog:

- **Merge all branches**: Integrate all separated branches into the main branch so that the full set of functionalities is available in a unified version.
- **Enhance the Repeat Block**: Enable the block to accept numeric input, allowing the user to set the repeat times and execute the block sequence accordingly.
- **Differentiate virtual and physical modules**:
  - *Virtual Module*: Clicking **Virtual Start** triggers the virtual dog to navigate the maze on the UI (**implemented**).
  - *Physical Module*: Clicking **Physical Start** sends the connected block actions to the backend, which will later be used to control a physical robot dog (**in progress**).

### Next Steps
- **This week**: Complete the task of merging all development branches.
- **During Sprint 3**:
  - Finalize the Repeat Block logic with runtime repeat execution.
  - Implement the backend connection for the Physical Start feature to prepare for integration with the physical robot dog.
