# V1 Implementation Plan - video-blueprint

## Goal

Build the `Prototype Core Loop`: a Creator can create a Project, capture planning input by text or push-to-record voice dictation, generate an editable Production Plan with OpenAI, use it as a Shooting Checklist, and attach manual Footage metadata.

## Stack Decisions

* Monorepo: pnpm workspaces and Turborepo
* Mobile app: Expo and Expo Router
* API: separate TypeScript package using Hono
* API contract: REST JSON endpoints
* Shared validation: Zod schemas in a shared domain package
* Database: Neon Postgres
* Database access: Drizzle schema and migrations
* AI: OpenAI structured outputs through the API only
* Voice transcription: OpenAI transcription through the API only
* Deployment: API runs as a long-running Node service on the Creator's VPS with Docker Compose

## Monorepo Shape

```txt
apps/
  mobile/
packages/
  api/
  db/
  domain/
```

`apps/mobile` owns the Expo UI and calls the API over HTTPS.

`packages/api` owns HTTP routes, OpenAI integration, transcription, persistence orchestration, and error handling.

`packages/db` owns Drizzle schema, migrations, and database client creation.

`packages/domain` owns shared Zod schemas, status enums, request contracts, response contracts, and AI output contracts.

## Prototype Assumptions

* One placeholder Creator is used for V1. No login or session flow is required.
* Every Project has a `creatorId` so real auth can be added later.
* Prototype data operations require network access.
* Development can validate quickly on Expo web.
* The milestone is complete only after a real-device iOS or Android smoke test.
* No uploaded video files are stored in V1.
* No device video file picker is required in V1.
* Recorded planning audio is discarded after successful transcription.
* Footage is manual metadata only.
* Plan version history and rollback are out of scope.

## Domain Model

The core hierarchy is:

```txt
Project
-> Moments
-> Scenes
-> Shots
-> Footage
```

Production Plans are stored in normalized relational tables, not a Project-level JSON blob.

First-pass tables:

* `projects`
* `planning_messages`
* `transcript_entries`
* `moments`
* `scenes`
* `shots`
* `shot_visual_elements`
* `footage`

Ordered children use sparse integer `position` fields.

Soft-delete applies to Moments, Scenes, and Shots. Soft-deleted parent items hide their children. Footage attached to soft-deleted items is preserved but hidden from the active Shooting Checklist.

## Status Values

Project Status:

* `planning`
* `planned`
* `shooting`
* `ready_for_editing`

Shot Status:

* `to shoot`
* `shot`
* `needs retake`
* `skipped`

Footage Status:

* `good take`
* `backup take`
* `unusable`

Project transition rules:

* New Projects start as `planning`.
* Initial Production Plan generation changes the Project to `planned`.
* The Creator manually changes a Project from `planned` to `shooting`.
* The Creator manually changes a Project to `ready_for_editing`.

## AI Contracts

Initial plan generation uses one structured OpenAI call that returns the full Moment, Scene, and Shot hierarchy.

Expected shape:

```ts
{
  moments: Array<{
    title: string;
    narrativeObjective: string;
    scenes: Array<{
      title: string;
      narrativeObjective: string;
      shots: Array<{
        description: string;
        framingSuggestion?: string;
        visualElements: string[];
      }>;
    }>;
  }>;
}
```

Generation rules:

* API validates OpenAI output with shared Zod schemas before persistence.
* Invalid generated output is retried once with a repair prompt.
* Invalid output after the repair retry is not persisted.
* The app receives a retryable error when generation fails.
* After validation, the API persists generated output into normalized editable records.

Partial Regeneration rules:

* Partial Regeneration is the default for Feedback.
* Full Project regeneration requires explicit Creator intent.
* Unrelated Moments, Scenes, and Shots are not modified.
* Shot Status and Footage attachments are preserved by default.
* Manually edited fields are preserved by default.
* Replacing manually edited content requires explicit Creator intent.

Manual edit tracking:

* Track field-level manual edit flags for Moment title and Narrative Objective.
* Track field-level manual edit flags for Scene title and Narrative Objective.
* Track field-level manual edit flags for Shot description and Framing Suggestion.
* Manual edits to Shot Visual Elements replace the full list for that Shot in V1.

## API Endpoints

Initial endpoint set:

* `GET /projects`
* `POST /projects`
* `GET /projects/:projectId`
* `PATCH /projects/:projectId`
* `POST /projects/:projectId/messages`
* `POST /projects/:projectId/voice-transcriptions`
* `POST /projects/:projectId/generate-plan`
* `POST /projects/:projectId/feedback`
* `POST /projects/:projectId/start-shooting`
* `POST /projects/:projectId/ready-for-editing`
* `POST /moments`
* `PATCH /moments/:momentId`
* `DELETE /moments/:momentId`
* `POST /scenes`
* `PATCH /scenes/:sceneId`
* `DELETE /scenes/:sceneId`
* `POST /shots`
* `PATCH /shots/:shotId`
* `DELETE /shots/:shotId`
* `POST /footage`
* `PATCH /footage/:footageId`

Endpoint details can change during implementation, but the first issue set should preserve these resource boundaries.

## Vertical Slices

### 1. Monorepo Foundation

Create the pnpm/Turbo workspace with Expo app, API package, domain package, and db package.

Done when:

* Workspace installs with pnpm.
* Turbo can run lint/typecheck commands across packages.
* Expo app starts on web.
* API package exposes a local health route.
* Shared domain package can be imported by app and API.

### 2. Database Foundation

Add Drizzle schema, migrations, and Neon connection support.

Done when:

* Required tables are represented in Drizzle.
* Migrations can run against Neon.
* API can read/write a test Project.
* Status enums and key constraints match the functional spec.

### 3. Project List And Creation

Build the minimal Project list and Project creation flow.

Done when:

* Creator can see existing Projects.
* Creator can create a Project.
* New Projects belong to the placeholder Creator.
* New Projects start as `planning`.
* Creator can open an existing Project.

### 4. Planning Conversation With Text

Build text-based Planning Conversation persistence.

Done when:

* Creator can add text planning messages.
* Messages are persisted and reloaded.
* Transcript entries can be stored for text input.
* Network failures show retryable UI states.

### 5. Push-To-Record Voice Transcription

Build in-app audio recording and transcription through the API.

Done when:

* Creator can record an audio chunk in the Expo app.
* App sends the recorded chunk to the API.
* API transcribes the chunk with OpenAI.
* Transcript text is stored with source type `voice`.
* Creator can review and edit transcribed text.
* Recorded audio is discarded after successful transcription.

### 6. Initial Production Plan Generation

Generate the initial Production Plan from the Planning Conversation.

Done when:

* API calls OpenAI structured outputs with the conversation context.
* API validates the response with Zod.
* API retries once on invalid structure.
* Valid plans are persisted into Moments, Scenes, Shots, and Visual Elements.
* Project status changes to `planned`.
* App displays the generated hierarchy.

### 7. Manual Production Plan Editing

Allow the Creator to edit, add, delete, and reorder plan items.

Done when:

* Creator can edit Moment, Scene, and Shot text fields.
* Creator can add and soft-delete Moments, Scenes, and Shots.
* Creator can reorder Moments, Scenes, and Shots.
* Manual edit flags are updated for regeneration-sensitive fields.
* Hierarchy constraints are enforced.

### 8. Feedback And Partial Regeneration

Add global and local Feedback flows with protected manual edits.

Done when:

* Creator can submit Feedback for the whole Production Plan.
* Creator can submit Feedback for a Moment.
* Creator can submit Feedback for a Scene.
* Partial Regeneration preserves unrelated items.
* Partial Regeneration preserves manual edits, Shot Status, and Footage attachments by default.

### 9. Shooting Checklist

Build shooting mode from the Production Plan hierarchy.

Done when:

* Creator can move a Project to `shooting`.
* Checklist shows Moments, Scenes, and Shots in order.
* Creator can update Shot Status.
* Skipped Shots do not count as Missing Footage.
* Checklist is usable on a mobile viewport.

### 10. Manual Footage Metadata

Allow Footage metadata attachment to Moments, Scenes, and Shots.

Done when:

* Creator can add Footage metadata to a Moment, Scene, or Shot.
* Footage stores label, capture date, duration, notes, and Footage Status.
* Footage attached to soft-deleted items is hidden from the active checklist.
* Attaching Footage to a Shot can mark the Shot as `shot`.

### 11. Ready For Editing Review

Add the final review state.

Done when:

* Creator can review the complete Project hierarchy.
* Missing Footage remains visible.
* Creator can mark the Project as `ready_for_editing`.
* No video editing tools are exposed.

### 12. VPS Deployment

Package and deploy the API to the VPS.

Done when:

* API has a Dockerfile.
* Docker Compose runs the API container.
* Required environment variables are documented.
* API can connect to Neon from the VPS.
* Expo app can call the deployed API over HTTPS.

### 13. Prototype Smoke Test

Validate the full milestone.

Done when:

* Core loop works on Expo web.
* Core loop works on a real iOS or Android device.
* OpenAI generation and transcription work against the deployed API.
* Network failure paths show retryable errors.

## Suggested Issue Labels

* `foundation`
* `mobile`
* `api`
* `db`
* `ai`
* `voice`
* `planning`
* `shooting`
* `footage`
* `deployment`
* `prototype-core-loop`
