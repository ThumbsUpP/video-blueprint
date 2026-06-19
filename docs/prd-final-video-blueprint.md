# Final PRD - video-blueprint Prototype Core Loop

## Problem Statement

Solo Creators producing practical YouTube content often know what they want to show, but struggle to turn an idea into a complete shooting plan. They miss important shots, lose track of what has already been filmed, and enter editing with scattered Footage that is hard to organize.

video-blueprint should help a Creator move from "I have an idea for a video" to "I know exactly what to film and how to organize my Footage." The V1 prototype must prove that this workflow works on mobile before investing in editing features, publishing features, file upload, or advanced collaboration.

## Solution

Build the `Prototype Core Loop`: a mobile-first Expo app backed by a TypeScript API that lets a Creator create a Project, capture planning input through text or push-to-record voice dictation, generate an editable Production Plan with OpenAI, use that Production Plan as a Shooting Checklist, and attach manual Footage metadata.

The core domain hierarchy is:

```txt
Project
-> Moments
-> Scenes
-> Shots
-> Footage
```

The app does not edit video in V1. It prepares the Creator for editing by making the shooting plan and captured Footage organization explicit.

## User Stories

1. As a Creator, I want to view my Projects, so that I can continue planning or shooting an existing video.
2. As a Creator, I want to create a Project quickly, so that I can start from an idea without filling out a long form.
3. As a Creator, I want each Project to have a working title, so that I can recognize it later.
4. As a Creator, I want my Project to start in planning, so that the app matches my current workflow stage.
5. As a Creator, I want to type planning input, so that I can describe my video idea in my own words.
6. As a Creator, I want to record planning input by voice, so that I can capture ideas while moving or working hands-free.
7. As a Creator, I want recorded voice input transcribed automatically, so that spoken ideas become usable planning text.
8. As a Creator, I want to review and edit transcribed text, so that transcription mistakes do not pollute my Production Plan.
9. As a Creator, I want the app to keep my Planning Conversation, so that I can return to the context behind the Production Plan.
10. As a Creator, I want the assistant to understand my topic, desired outcome, target audience, constraints, known steps, and challenges, so that the generated Production Plan is grounded in the actual shoot.
11. As a Creator, I want to generate Moments from my Planning Conversation, so that the video has a clear narrative structure.
12. As a Creator, I want Moments to be distinct from Scenes, so that the story structure does not get confused with filming units.
13. As a Creator, I want each Moment to have a Narrative Objective, so that I know why it belongs in the video.
14. As a Creator, I want each Moment to contain Scenes, so that broad narrative events become concrete filming units.
15. As a Creator, I want each Scene to have a Narrative Objective, so that every filming unit has a purpose.
16. As a Creator, I want each Scene to contain Shots, so that I know what Footage to capture.
17. As a Creator, I want Shots to include Framing Suggestions, so that I can capture stronger Footage.
18. As a Creator, I want Shots to include Visual Elements, so that I know which details, actions, or results matter.
19. As a Creator, I want OpenAI output validated before it is saved, so that broken plans do not enter my Project.
20. As a Creator, I want generation errors to be retryable, so that one failed AI response does not block me.
21. As a Creator, I want to edit generated Moments, so that I can correct the narrative structure.
22. As a Creator, I want to edit generated Scenes, so that I can correct filming units.
23. As a Creator, I want to edit generated Shots, so that I can correct exactly what should be filmed.
24. As a Creator, I want to add Moments manually, so that I can include narrative events the AI missed.
25. As a Creator, I want to add Scenes manually, so that I can include filming units the AI missed.
26. As a Creator, I want to add Shots manually, so that I can include required Footage the AI missed.
27. As a Creator, I want to delete Moments, Scenes, and Shots, so that irrelevant plan items do not clutter the checklist.
28. As a Creator, I want deleted plan items hidden but not immediately destroyed, so that the prototype avoids accidental data loss.
29. As a Creator, I want to reorder Moments, so that the narrative order matches the video I intend to make.
30. As a Creator, I want to reorder Scenes within a Moment, so that filming units make sense.
31. As a Creator, I want to reorder Shots within a Scene, so that the checklist follows the shoot.
32. As a Creator, I want the app to preserve the strict Project, Moment, Scene, Shot hierarchy, so that the plan stays understandable.
33. As a Creator, I want to give Feedback on the whole Production Plan, so that I can shift the overall direction.
34. As a Creator, I want to give Feedback on a Moment, so that I can improve one narrative event without changing everything else.
35. As a Creator, I want to give Feedback on a Scene, so that I can improve one filming unit without changing unrelated work.
36. As a Creator, I want Partial Regeneration by default, so that the app does not unexpectedly rewrite my whole Project.
37. As a Creator, I want manually edited content preserved during regeneration, so that the AI does not erase my corrections.
38. As a Creator, I want Shot Status preserved during regeneration, so that planning changes do not reset shooting progress.
39. As a Creator, I want Footage attachments preserved during regeneration, so that captured Footage stays organized.
40. As a Creator, I want to explicitly request full regeneration only when I mean it, so that large changes stay intentional.
41. As a Creator, I want to switch a Project into shooting, so that the Production Plan becomes a practical Shooting Checklist.
42. As a Creator, I want to see Moments, Scenes, and Shots in order while shooting, so that I can follow the plan.
43. As a Creator, I want each Shot to start as `to shoot`, so that the checklist shows what remains.
44. As a Creator, I want to mark a Shot as `shot`, so that I know it has been captured.
45. As a Creator, I want to mark a Shot as `needs retake`, so that I can flag Footage that should be captured again.
46. As a Creator, I want to mark a Shot as `skipped`, so that I can intentionally ignore a Shot without it counting as Missing Footage.
47. As a Creator, I want to see Missing Footage, so that I know what still needs attention before editing.
48. As a Creator, I want to attach Footage metadata to a Shot, so that captured material is tied to the plan.
49. As a Creator, I want to attach Footage metadata to a Scene, so that broader captured material can still be organized.
50. As a Creator, I want to attach Footage metadata to a Moment, so that narrative-level Footage can still be tracked.
51. As a Creator, I want Footage metadata to include a label, capture date, duration, notes, and Footage Status, so that I can identify the material later.
52. As a Creator, I want to mark Footage as `good take`, so that I know it is likely useful.
53. As a Creator, I want to mark Footage as `backup take`, so that I know it is secondary but worth keeping.
54. As a Creator, I want to mark Footage as `unusable`, so that I know it should not be used later.
55. As a Creator, I want adding Footage to a Shot to optionally mark that Shot as `shot`, so that checklist progress stays efficient.
56. As a Creator, I want Footage attached to deleted plan items preserved but hidden, so that captured metadata is not silently destroyed.
57. As a Creator, I want to review the complete Project hierarchy before editing, so that I can see what I have captured and what is still missing.
58. As a Creator, I want to mark a Project as `ready_for_editing`, so that I can declare the planning and shooting organization complete.
59. As a Creator, I want no video editing tools in V1, so that the app stays focused on preparation rather than post-production.
60. As a Creator, I want retryable network errors, so that weak connectivity does not feel like data loss.
61. As a developer, I want shared domain schemas, so that the app and API validate the same contracts.
62. As a developer, I want normalized Production Plan storage, so that Moments, Scenes, Shots, and Footage can be edited independently.
63. As a developer, I want sparse integer positions for ordered children, so that reordering does not require unnecessary rewrites.
64. As a developer, I want field-level manual edit flags, so that Partial Regeneration can preserve user corrections precisely.
65. As a developer, I want the API to own OpenAI calls, so that secrets and AI validation stay server-side.
66. As a developer, I want the Expo app to call a REST API, so that the mobile client has a simple deployment boundary.
67. As a developer, I want a deployed API on the VPS, so that the mobile prototype can run against a real HTTPS backend.
68. As a developer, I want a real-device smoke test, so that the prototype is validated on the target platform, not only web.

## Implementation Decisions

* Use a pnpm workspace with Turborepo.
* Build the mobile app with Expo and Expo Router.
* Build a separate TypeScript API package with Hono.
* Use REST JSON endpoints between the Expo app and API.
* Use shared Zod schemas for request contracts, response contracts, status enums, and AI output validation.
* Use Neon Postgres as the V1 database host.
* Use Drizzle for schema and migrations.
* Keep OpenAI calls inside the API package only.
* Implement OpenAI structured outputs on day one for initial Production Plan generation.
* Implement push-to-record voice dictation in the prototype.
* Send recorded audio chunks to the API for OpenAI transcription.
* Discard recorded planning audio after successful transcription.
* Store Transcript text and metadata, not raw planning audio.
* Use a placeholder Creator for V1, while storing `creatorId` on Projects so auth can be added later.
* Store Production Plans in normalized tables rather than a Project-level JSON blob.
* Use first-pass tables for Projects, planning messages, transcript entries, Moments, Scenes, Shots, Shot Visual Elements, and Footage.
* Use sparse integer `position` fields for ordered Moments, Scenes, Shots, and ordered Visual Elements.
* Soft-delete Moments, Scenes, and Shots.
* Preserve but hide Footage attached to soft-deleted plan items.
* Track field-level manual edit flags for regeneration-sensitive fields.
* Treat manual edits to Shot Visual Elements as full-list replacement in V1.
* Generate the initial Production Plan in one structured OpenAI call, then immediately persist it into normalized editable records.
* Retry invalid OpenAI output once with a repair prompt.
* Never persist invalid generated plans.
* Make Partial Regeneration the default Feedback behavior.
* Require explicit Creator intent for full Project regeneration.
* Preserve manual edits, Shot Status, and Footage attachments during Partial Regeneration by default.
* Keep Footage V1 as manual metadata only.
* Do not require video upload or device video file picking in V1.
* Run the API as a long-running Node service on the Creator's VPS with Docker Compose.
* Use Neon Postgres from the deployed API.
* Validate quickly on Expo web during development.
* Require a real-device iOS or Android smoke test before calling the Prototype Core Loop complete.

## Testing Decisions

The highest-value test seam is the Prototype Core Loop across the Expo app, API, OpenAI integration boundary, and database. Tests should verify observable behavior rather than implementation details.

Testing should cover:

* Shared Zod schemas for Project, Planning Conversation, Transcript Entry, Production Plan, status values, Feedback, and Footage metadata.
* Drizzle migrations and database constraints against a test database.
* API contract behavior for Project creation, Planning Conversation persistence, voice transcription, plan generation, manual edits, Feedback, Shooting Checklist updates, Footage metadata, and Project status transitions.
* OpenAI integration using contract-level tests or controlled fixtures around structured output validation and repair retry behavior.
* Expo UI flows for Project list, Project creation, text input, voice recording, generated plan display, manual editing, checklist use, Footage metadata, and ready-for-editing review.
* End-to-end smoke testing of the Prototype Core Loop on Expo web.
* Real-device iOS or Android smoke testing against the deployed API.

Good tests should assert user-visible behavior and persisted domain state: Project Status changes, generated hierarchy shape, preserved manual edits, preserved Shot Status, Missing Footage rules, and Footage visibility around soft-deleted plan items.

## Out of Scope

* Real authentication or multi-Creator collaboration.
* Uploaded video file storage.
* Device video file picking.
* Uploaded audio file transcription.
* Stored voice recording playback.
* Video editing.
* YouTube publishing.
* Thumbnail generation.
* AI storyboard generation.
* AI video generation.
* Automatic best-take selection.
* Desktop editing software synchronization.
* Offline mode.
* Local-first synchronization.
* Plan version history.
* Plan rollback.
* PDF export.
* Markdown export.

## Child Issues

1. #1 - Phase 1 - Set up the pnpm/Turbo monorepo foundation
2. #2 - Phase 2 - Add Drizzle schema and Neon database foundation
3. #3 - Phase 3 - Build Project list and Project creation
4. #4 - Phase 4 - Build text Planning Conversation
5. #5 - Phase 5 - Build push-to-record voice transcription
6. #6 - Phase 6 - Generate the initial Production Plan with OpenAI
7. #7 - Phase 7 - Edit the Production Plan manually
8. #8 - Phase 8 - Add Feedback and Partial Regeneration
9. #9 - Phase 9 - Build the Shooting Checklist
10. #10 - Phase 10 - Attach manual Footage metadata
11. #11 - Phase 11 - Add Ready For Editing review
12. #12 - Phase 12 - Package and deploy the API to the VPS
13. #13 - Phase 13 - Run Prototype Core Loop smoke test

## Further Notes

The domain glossary in `CONTEXT.md` is the source of truth for canonical product language. In particular, a Moment is a significant narrative event and is not a Scene. A Scene is a concrete filming unit within a Moment. A Shot is a specific piece of Footage the Creator should capture for a Scene.

The V1 milestone is intentionally narrow: prove that the preparation workflow works end to end on mobile before investing in editing, publishing, file upload, auth, or offline features.
