# CampusConnect — Smart Student Hub
## UI/UX Design Internship Capstone Project

**Project type:** Responsive web application prototype  
**Technology:** HTML5, CSS3, JavaScript, LocalStorage  
**Audience:** Students who need a simple way to organize academic work

## 1. Problem statement
Students often manage deadlines, coursework, and study resources across separate tools. This can make it difficult to see what needs attention next. CampusConnect explores a single, low-friction workspace for tracking assignments and planning study activity.

## 2. Project objective
Design and implement a clear, approachable student dashboard that helps users understand their workload, add and complete assignments, and review upcoming deadlines on desktop and mobile.

## 3. Target users
- Polytechnic, undergraduate, and other students
- Learners balancing multiple subjects and deadlines
- Students who prefer a simple dashboard over a complex project-management tool

## 4. Core user flow
Open dashboard → review upcoming work → add assignment → enter title, subject, due date, and priority → save → track status → mark complete.

## 5. Key screens
- Overview: workload summary, upcoming assignments, focus checklist, weekly progress
- My assignments: complete list with status filters
- Calendar: chronological deadline overview
- Study resources: resource categories and study tips
- Settings: theme preferences and demo reset

## 6. Design rationale
The interface uses a restrained violet accent, neutral surfaces, clear type hierarchy, compact cards, and consistent spacing. Primary actions are visually prominent. Status labels and icons support quick scanning. Responsive breakpoints adapt the sidebar and card grids to smaller screens. The UI avoids relying on color alone by pairing status colors with text labels.

## 7. Implementation
The project uses semantic HTML, CSS custom properties, and vanilla JavaScript. Assignment data is stored in browser LocalStorage. Event-driven interactions power navigation, filtering, task creation, completion, theme switching, and toast feedback. No build step or third-party API is required.

## 8. Validation checklist
- [ ] Dashboard loads in a modern browser
- [ ] Add an assignment with all required fields
- [ ] New assignment appears in list and calendar
- [ ] Complete and uncomplete an assignment
- [ ] Filter assignments by status
- [ ] Refresh page and confirm data persists
- [ ] Toggle dark appearance
- [ ] Test navigation at desktop and mobile widths
- [ ] Check keyboard focus and form labels

## 9. Limitations and future scope
This is a front-end prototype using demo content and browser-local storage. It does not provide multi-device sync, user authentication, server notifications, or a real academic calendar integration. Future work could include a backend, cloud sync, accessible calendar controls, reminder scheduling, and usability testing with student participants.

## 10. Conclusion
CampusConnect demonstrates a complete UI/UX workflow from problem framing and user flow through interface implementation and functional validation. It is intended as a demonstrable internship prototype and a foundation for further iteration.
