# V1 Functional Spec - video-blueprint

## Purpose

This spec turns the PRD into implementation-ready V1 behavior. It defines the minimum product flows, domain objects, and acceptance criteria needed before creating GitHub issues.

## V1 Scope

video-blueprint helps a Creator turn a video idea into a Production Plan, use that plan as a Shooting Checklist, and attach Footage so editing is easier later.

V1 includes:

* Project creation
* One Creator per Project
* Planning Conversation with text input
* Push-to-record voice dictation and automatic Transcript storage
* Moment, Scene, and Shot generation
* Global and local Feedback
* Manual editing of generated Moments, Scenes, and Shots
* Partial Regeneration
* Shooting Checklist
* Manual Footage metadata attachment
* Cloud storage for Project data and Footage metadata

V1 excludes:

* Video editing
* Uploaded video file storage
* Device video file picking
* Uploaded audio file transcription
* Stored voice recording playback
* Plan version history
* Plan rollback
* Offline mode
* Local-first synchronization
* YouTube publishing
* Thumbnail generation
* AI storyboard generation
* AI video generation
* Automatic best-take selection
* Desktop editing software synchronization

## Primary Flow

## Prototype Milestone

The first implementation milestone is `Prototype Core Loop`.

It proves that a Creator can:

* View a minimal Project list.
* Create a Project.
* Type or record planning input.
* Transcribe voice input.
* Generate a structured Production Plan with OpenAI.
* Edit the Production Plan manually.
* Use the Production Plan as a Shooting Checklist.
* Add manual Footage metadata.

This milestone excludes auth, video file upload, export, plan versioning, and publishing.

Prototype deployment assumptions:

* The repo uses pnpm workspaces and Turborepo.
* The API exposes REST JSON endpoints.
* Request and response contracts use shared Zod schemas.
* The API runs as a long-running Node service on the Creator's VPS.
* The API is deployed with Docker Compose.
* The database runs on Neon Postgres.
* The Expo app talks to the API over HTTPS.
* Prototype data operations require network access.
* Development can validate quickly on Expo web.
* The `Prototype Core Loop` milestone requires a real-device iOS or Android smoke test before completion.

### 0. View Project List

The Creator starts from a minimal Project list.

Acceptance criteria:

* The Creator can see existing Projects.
* Each listed Project shows its working title and Project Status.
* The Creator can create a new Project.
* The Creator can open an existing Project.
* Search, filters, archive, thumbnails, and folders are not required for V1.

### 1. Create Project

The Creator starts a new Project from a mobile-first interface.

The Project starts in a planning state and opens a Planning Conversation. The Creator can describe the video idea by typing or by recording an in-app voice note for transcription.

Acceptance criteria:

* A Creator can create a Project without completing a traditional multi-field form.
* A new Project has a title or working title.
* A new Project belongs to one Creator.
* A new Project stores its Planning Conversation.
* A Creator can continue a previously started Planning Conversation.
* Push-to-record voice dictation creates Transcript text that is stored with the Project.
* Network failures are shown with retryable error states.

### 2. Conduct Planning Conversation

The AI assistant gathers enough information to generate a useful Production Plan.

Minimum information to capture:

* Project topic
* Desired outcome
* Target audience
* Constraints
* Known project steps
* Potential challenges

Acceptance criteria:

* The assistant can ask follow-up questions.
* The Creator can answer with text or voice dictation.
* The assistant can generate a Production Plan only after enough planning information exists.
* The Transcript remains available after the Production Plan is generated.
* Voice dictation uses in-app recorded audio chunks.
* Uploaded audio files are not required for V1 transcription.
* The Creator can review and edit transcribed text before generating a Production Plan.
* Recorded audio chunks are discarded after successful transcription.

### 3. Generate Production Plan

The AI generates a Production Plan from the Planning Conversation.

The Production Plan hierarchy is:

Project
-> Moments
-> Scenes
-> Shots
-> Footage

Acceptance criteria:

* The generated plan contains ordered Moments.
* Each Moment has a Narrative Objective.
* Each Moment contains ordered Scenes.
* Each Scene has a Narrative Objective.
* Each Scene contains ordered Shots.
* Each Shot includes a Framing Suggestion or Visual Element when useful.
* Moments are narrative events, not Scenes.
* The API validates generated plan output before persistence.
* Invalid generated output is retried once with a repair prompt.
* Invalid output after the repair retry is not persisted.
* The app shows a retryable error when generation fails.
* The Creator can manually edit generated Moment, Scene, and Shot text.
* The Creator can manually add and delete Moments, Scenes, and Shots.
* The Creator can reorder Moments.
* The Creator can reorder Scenes within a Moment.
* The Creator can reorder Shots within a Scene.
* Manual edits do not require AI regeneration.
* A Shot cannot exist outside a Scene.
* A Scene cannot exist outside a Moment.
* A Shot cannot belong to multiple Scenes.

### 4. Give Feedback

The Creator can give Feedback globally or locally.

Global Feedback applies to the overall Production Plan.

Examples:

* Make the video shorter.
* Make it more educational.
* Add more face-camera segments.
* Reduce technical complexity.

Local Feedback applies to a specific Moment or Scene.

Examples:

* Remove a Moment.
* Merge two Moments.
* Reorder Moments.
* Modify a Scene.
* Simplify a Scene.
* Replace a Scene.

Acceptance criteria:

* Feedback can be submitted against the whole Production Plan.
* Feedback can be submitted against a Moment.
* Feedback can be submitted against a Scene.
* Feedback triggers Partial Regeneration by default.
* Full Project regeneration only happens when the Creator explicitly requests it.
* Partial Regeneration does not modify unrelated Moments, Scenes, or Shots.
* Partial Regeneration preserves manually edited fields by default.
* Partial Regeneration preserves Shot Status and Footage attachments by default.
* Manually edited content is replaced only when the Creator explicitly asks to regenerate or replace that item.

### 5. Use Shooting Checklist

The Creator switches the Project into shooting mode and uses the Production Plan as a Shooting Checklist.

Acceptance criteria:

* The Creator can view Moments, Scenes, and Shots in hierarchy order.
* The Creator can see Missing Footage.
* Each Shot starts with the `to shoot` Shot Status.
* The Creator can change Shot Status to `shot`, `needs retake`, or `skipped`.
* Skipped Shots do not count as Missing Footage.
* The Shooting Checklist remains usable on a mobile viewport.

### 6. Attach Footage

The Creator can attach manual Footage metadata to a Moment, Scene, or Shot.

Acceptance criteria:

* Footage can be attached to a Moment.
* Footage can be attached to a Scene.
* Footage can be attached to a Shot.
* Footage stores identifier, capture date, duration, notes, and Footage Status.
* Footage Status supports `good take`, `backup take`, and `unusable`.
* Attaching Footage to a Shot can support marking the Shot as `shot`.
* V1 stores Footage metadata and does not require uploaded video file storage.
* V1 does not require selecting video files from the device.

### 7. Prepare For Editing

V1 does not edit video. It keeps the Project hierarchy organized so a Creator can enter editing with less ambiguity.

Acceptance criteria:

* The Creator can review the complete Project hierarchy.
* Footage remains attached to the relevant Moment, Scene, or Shot.
* Missing Footage remains visible before editing starts.
* The app does not expose editing tools in V1.

## Domain Objects

The database stores the Production Plan in normalized relational tables rather than one Project-level JSON blob.

Initial Production Plan generation uses one structured OpenAI call that returns the full Moment, Scene, and Shot hierarchy. The API validates the response, then immediately persists the hierarchy into normalized editable records.

First-pass tables:

* `projects`
* `planning_messages`
* `transcript_entries`
* `moments`
* `scenes`
* `shots`
* `shot_visual_elements`
* `footage`

Regeneration-sensitive fields track manual edits with field-level flags:

* Moment title
* Moment Narrative Objective
* Scene title
* Scene Narrative Objective
* Shot description
* Shot Framing Suggestion

Manual edits to Shot Visual Elements replace the full list for that Shot during V1.

Ordered children use sparse integer `position` fields. This applies to Moments within a Project, Scenes within a Moment, Shots within a Scene, and ordered Visual Elements within a Shot.

Deleted Moments, Scenes, and Shots are soft-deleted in V1. Soft-deleted parent items hide their children. V1 does not require a restore UI.

Footage attached to soft-deleted Moments, Scenes, or Shots is preserved but hidden from the active Shooting Checklist. V1 does not require a Footage reassignment flow.

### Project

Required fields:

* Identifier
* Creator identifier
* Working title
* Created date
* Updated date
* Generated date
* Last regenerated date
* Last manually edited date
* Planning state
* Planning Conversation
* Production Plan

### Planning Conversation

Required fields:

* Identifier
* Project identifier
* Messages
* Transcript entries

### Transcript Entry

Required fields:

* Identifier
* Project identifier
* Source input type: text or voice
* Text
* Created date

### Moment

Required fields:

* Identifier
* Project identifier
* Order
* Title
* Narrative Objective
* Scenes

### Scene

Required fields:

* Identifier
* Moment identifier
* Order
* Title
* Narrative Objective
* Shots

### Shot

Required fields:

* Identifier
* Scene identifier
* Order
* Description
* Shot Status
* Framing Suggestion
* Visual Elements
* Attached Footage

### Footage

Required fields:

* Identifier
* Attachment target: Moment, Scene, or Shot
* Label
* Capture date
* Duration
* Notes
* Footage Status

## Status Values

### Project Status

Allowed values:

* `planning`
* `planned`
* `shooting`
* `ready_for_editing`

Transition rules:

* A new Project starts as `planning`.
* Initial Production Plan generation changes the Project to `planned`.
* The Creator manually changes a Project from `planned` to `shooting`.
* The Creator manually changes a Project to `ready_for_editing`.

### Shot Status

Allowed values:

* `to shoot`
* `shot`
* `needs retake`
* `skipped`

### Footage Status

Allowed values:

* `good take`
* `backup take`
* `unusable`

## Open Questions

Resolved for V1:

* Project data supports one Creator per Project.
* Cloud storage covers Project data and Footage metadata, not uploaded video files.
* Footage is created as manual metadata and does not require device file picking.
* The Creator can manually edit generated Moments, Scenes, and Shots outside the Feedback flow.
* Skipped Shots do not count as Missing Footage.
* Voice dictation uses in-app push-to-record audio chunks.
* Recorded audio chunks are sent to the API for transcription.
* Recorded audio chunks are discarded after successful transcription.
* Uploaded audio file transcription is out of scope for V1.
