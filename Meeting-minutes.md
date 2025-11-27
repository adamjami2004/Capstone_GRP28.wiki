# Meeting Minutes – Fall 2024 (Semester 2)

## Meeting Minutes – Friday, September 6, 2024
**Meeting Manager:** Tachfine  
**Platform:** Microsoft Teams  
**Attendees:** All

### Discussion Summary
- Reviewed full summer rebuild.  
- Set priorities for Fall semester.  
- Discussed timeline and what should be demonstrated first.

### Decisions Made
- Feed is the first feature to finalize.  
- Calendar development starts immediately afterward.

### Action Items
- Adam: Finish feed UI.  
- Tachfine: Start calendar structure.  
- Abdelaziz: Create Firestore collections for posts/events.

---

## Meeting Minutes – Friday, September 20, 2024
**Meeting Manager:** Adam  
**Platform:** Teams

### Discussion Summary
- Feed functional; liking needs small corrections.  
- Calendar rendering mostly done.  
- Resources page design locked in.

### Client Feedback
Showed the progress to Residence Life staff. They asked for PDF support in Resources.

### Decisions Made
- Add PDF upload/download.

### Action Items
- Abdelaziz: Integrate Firebase Storage.  
- Tachfine: Build resource details page.  
- Adam: Fix liking logic.

---

## Meeting Minutes – Friday, October 4, 2024
**Meeting Manager:** Abdelaziz  
**Platform:** WhatsApp Call

### Discussion Summary
- Resource upload working correctly.  
- Profile backend complete.  
- Room reservation UI started.

### Decisions Made
- Priority goes to completing reservations before availability checker.

### Action Items
- Adam: Reservation system screens.  
- Tachfine: Availability logic.  
- Abdelaziz: Profile edit backend.

---

## Meeting Minutes – Friday, October 18, 2024
**Meeting Manager:** Tachfine  
**Platform:** Teams

### Discussion Summary
- Duty shifts implemented with sample data.  
- Time-off requests almost complete.  
- Availability checker showing initial statuses.

### Client Feedback
Residence Life suggested clearer labeling for CA-only features.

### Decisions Made
- Improve UI labels and color coding.

### Action Items
- Adam: UI polish and labels.  
- Abdelaziz: Time-off data validation.  
- Tachfine: Improve availability UI.

---

## Meeting Minutes – Friday, November 1, 2024
**Meeting Manager:** Adam  
**Platform:** Teams

### Discussion Summary
- Reservation and availability modules finished.  
- Feed and calendar stable.  
- Found several bugs during testing.

### Decisions Made
- Conduct a full QA cycle.

### Action Items
- All: Test, log bugs, fix issues.

---

## Meeting Minutes – Saturday, November 16, 2024
**Meeting Manager:** Abdelaziz  
**Platform:** Teams

### Discussion Summary
- Completed QA and fixed ~15 bugs.  
- Resources PDFs load faster after caching fix.  
- Time-off request UI polished.

### Client Feedback
Presented updated version to Residence Life team. Small text and formatting suggestions received.

### Decisions Made
- Final polish before wrapping up for the semester.

### Action Items
- Adam & Tachfine: UI cleanup.  
- Abdelaziz: Firestore cleanup.

---

# (Original Semester 1 Meeting Minutes)



**Meeting Minutes – Thursday, January 23, 2025**

Attendees: Tachfine Bihya, Adam Jami, Abdelaziz
Platform: Microsoft Teams
Discussion Summary:

    Reviewed early feedback from CA survey responses.

    Decided to finalize tech stack: React Native + Firebase.

    Discussed backend structure and database schema (user profiles, task list, resources).

Decisions Made:

    Firebase will handle auth and real-time data.

    Begin backend setup over the weekend.

Action Items:

    Abdelaziz: Set up Firebase backend and authentication.

    Adam: Start basic UI skeleton (login, dashboard).

    Tachfine: Organize survey feedback into feature priority list.

**Meeting Minutes – Thursday, January 30, 2025**

Attendees: All
Platform: WhatsApp voice call
Discussion Summary:

    Backend integration started; login and registration working with Firebase.

    Discussed UI layout based on wireframes.

    Started initial planning of main feed functionality.

Decisions Made:

    Use dummy data to begin designing feed structure.

    Begin Jira task board setup.

Action Items:

    Adam: Work on UI for feed.

    Tachfine: Setup Jira tasks and assign responsibilities.

    Abdelaziz: Begin integrating to-do list with Firebase.

**Meeting Minutes – Thursday, February 6, 2025**

Attendees: All
Platform: Microsoft Teams
Discussion Summary:

    Feed UI coming along, minor bugs in rendering posts.

    To-do list CRUD operations functional.

    Need to implement profile page soon.

Decisions Made:

    Move profile page development earlier in timeline.

    Each member should test each other's modules.

Action Items:

    Tachfine: Start profile page and avatar selection mockup.

    Abdelaziz: Write unit tests for to-do list.

    Adam: Debug feed image rendering.

**Meeting Minutes – Thursday, February 13, 2025**

Attendees: All
Platform: Teams
Discussion Summary:

    Profile page functional with editable info.

    Began adding routing and basic navigation across pages.

    CA feedback features discussed again (resource links, reminders).

Decisions Made:

    Include a resources tab linking to uOttawa housing tools.

    Add a "reminder" system using push notifications later.

Action Items:

    Abdelaziz: Add Firebase storage integration for profile avatars.

    Adam: Design resource tab UI.

    Tachfine: Research push notification services compatible with React Native.

**Meeting Minutes – Thursday, February 27, 2025**

Attendees: All
Platform: Teams
Discussion Summary:

    Mid-point development check-in.

    Feed content now synced with Firebase; profile avatars display correctly.

    Decided to start internal QA next week.

Decisions Made:

    Finalize any remaining page skeletons before QA.

    Start thinking about demo presentation layout.

Action Items:

    All: Review each other’s code.

    Tachfine: Create checklist for internal QA.

    Adam & Abdelaziz: Begin bug log for tracking.

**Meeting Minutes – Thursday, March 6, 2025**

Attendees: All
Platform: WhatsApp
Discussion Summary:

    QA started — found issues with task completion sync and UI padding inconsistencies.

    Feedback system mockup discussed.

Decisions Made:

    Skip feedback system for now — focus on polishing existing core features.

    Fix all known bugs before demo.

Action Items:

    Abdelaziz: Debug task list completion.

    Adam: Fix UI layout for main feed.

    Tachfine: Begin drafting slides for demo.

**Meeting Minutes – Thursday, March 13, 2025**

Attendees: All
Platform: Teams
Discussion Summary:

    UI mostly finalized.

    Focus now is bug fixing, testing, and demo preparation.

    Decided to add a splash screen for aesthetics.

Decisions Made:

    Keep app light and responsive — no unnecessary features added last minute.

    Finalize slides by next Tuesday.

Action Items:

    Adam: Add splash screen.

    Tachfine: Finalize slides.

    Abdelaziz: Conduct final full app run-through and log bugs.

**Meeting Minutes – Thursday, March 27, 2025**

Attendees: All
Platform: Teams
Discussion Summary:

    Ran live demo rehearsal.

    App running smoothly — minor visual adjustments suggested.

    Prepared talking points for professor and TA.

Decisions Made:

    No more feature changes.

    Submit codebase to GitHub and final documentation.

Action Items:

    All: Submit deliverables by Friday.

    Abdelaziz: Push final commit and create README.

    Tachfine & Adam: Polish demo narration.