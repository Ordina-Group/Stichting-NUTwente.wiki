# GitHub project board

The current project board is split into 6 states:



   **1. Backlog**

When potential ideas are brought forth they are placed here. These ideas will contain a general idea of what the change should be but wont contain specific tasks to do nor wil it contain a DoD.

   **2. Being refined**

When an idea is being processed for a potential sprint item they will be moved here. During refinement these items will be asigned task and a DoD.

   **3. Ready**

After an item has gone through refinement and has been assigned a DoD it will be moved here. these items are the ones that have a concrete way to test if they have been completed and can be picked up in a sprint.

   **4. In Progress**

When an item has been picked up by a contributor it is moved here and assigned to a contributor. This way we know who is currently working on what issue.

   **5. Awaiting Peer Review**

After the issue has gone through development it is placed here. This means that the contributor who is working on the issue feels like they have solved said issue and are ready for a peer/code review. If an item has passed the review and the necessary checks within GitHub itself then it will be moved to the next state, if not they will be moved back to the previous one.

   **6. In production**

All items here are currently in de live version of the application and have gone through the production process.

# Issue Priority

There currently are 1 types of priority:

1. **Prio 1**
Items need to be fixed immediately!
2. **Prio 2** 
Items should be picked up in the next sprint.
3. **Prio 3**
Items are items with normal priority.
4. **Prio 4**
Items are 'could haves', these are the ones that are useful but not necessary
5. **Prio 5**
Items are waiting until the backlog is empty enough. It is not a problem if they wait infinitely.

# Branch Naming conventions

When making a new branch the syntax used should be:
(Type of change)/(Name of branch)/(issue number) for example Feature/AddingAutomatedEmail/#511
The types of changes used are:
- **Feature**         For when new features are added.
- **Enhancement**     For when and older functionality should be cleaned up
- **Bug**             For when a known bug is being addressed
- **Fix**             For when a small fix had to be pushed through as soon as possible