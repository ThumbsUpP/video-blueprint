# PRD v0.1 — video-blueprint

## Vision

video-blueprint is a mobile-first application that transforms a YouTube video idea into a structured shooting plan.

The goal is not to edit videos, but to help creators prepare their shoots, capture the right footage, and organize their media in a way that makes editing significantly easier.

The product primarily targets solo creators producing practical content such as:

* DIY
* Home improvement
* Renovation
* Woodworking
* Gardening
* Repairs
* Cooking
* Educational tutorials

---

# Problem Statement

Most beginner creators know what they want to show but struggle with:

* Structuring a video
* Identifying key moments
* Planning required shots
* Ensuring nothing important is missed
* Organizing footage after shooting

This often results in:

* Difficult editing sessions
* Missing footage
* Disorganized media libraries
* Significant time wasted during post-production

---

# Value Proposition

Transform:

> "I have an idea for a video."

Into:

> "I know exactly what to film and how to organize my footage."

---

# User Workflow

## Step 1 — Project Creation

The user creates a new project.

Instead of filling out a traditional form, they interact with an AI assistant specialized in video production planning.

The assistant conducts a dynamic conversation to understand:

* The project topic
* The desired outcome
* The target audience
* Constraints
* Known project steps
* Potential challenges

The objective is to extract enough information to build a structured production plan.

### Supported Inputs

* Text
* Voice dictation

Voice dictation is a mandatory V1 feature.

All conversations are automatically transcribed and stored.

---

## Step 2 — Moment Generation

Based on the conversation, the AI generates a list of Moments.

A Moment represents a significant narrative event in the video.

Example:

* Introducing the problem
* Initial state
* Preparation
* Cutting materials
* Assembly
* Unexpected challenge
* Final result
* Lessons learned

Moments are not scenes.

They represent the high-level narrative structure of the video.

---

## Step 3 — Shooting Plan Generation

Using the generated Moments, the AI creates:

* Scenes
* Shots
* Narrative objectives
* Framing suggestions
* Visual elements to capture

Example:

Moment:
"Assembly"

Generated scenes:

* Preparing components
* Main assembly process
* Final verification

Each scene contains a list of recommended shots.

---

## Step 4 — Feedback Loop

The system must support feedback at every level.

### Global Feedback

Examples:

* Make the video shorter
* Make it more educational
* Add more face-camera segments
* Reduce technical complexity

### Moment-Level Feedback

Examples:

* Remove
* Merge
* Reorder

### Scene-Level Feedback

Examples:

* Modify
* Simplify
* Replace

All modifications should trigger partial regeneration.

The system should never regenerate the entire project unless explicitly requested.

---

## Step 5 — Shooting Mode

The application becomes a shooting checklist.

Users can view:

* Moments
* Scenes
* Shots
* Missing footage

Each shot can have a status:

* To shoot
* Shot
* Needs retake
* Skipped

---

## Step 6 — Footage Management

Users can attach footage to:

* A Moment
* A Scene
* A Shot

Each media asset contains:

* Identifier
* Capture date
* Duration
* Notes
* Status

Examples:

* Good take
* Backup take
* Unusable

---

## Step 7 — Editing Preparation

Version 1 does not perform video editing.

However, the system must maintain a structure that is compatible with future editing workflows:

Project
→ Moments
→ Scenes
→ Shots
→ Footage

This hierarchy becomes the core domain model of the application.

---

# V1 Features

## Must Have

* Project creation
* Conversational AI assistant
* Voice dictation
* Automatic transcription
* Moment generation
* Scene generation
* Shot generation
* Global feedback
* Local feedback
* Shooting checklist
* Footage attachment
* Cloud storage

## Nice to Have

* Partial offline mode
* Plan versioning
* PDF export
* Markdown export

---

# Out of Scope (V1)

* Video editing
* YouTube publishing
* Thumbnail generation
* AI storyboard generation
* AI video generation
* Automatic best-take selection
* Desktop editing software synchronization

---

# Product Assumptions

1. Creators struggle more with planning a shoot than with recording footage.

2. A narrative structure based on Moments is more intuitive than starting directly with scenes.

3. Conversational AI produces better project plans than static forms.

4. Voice dictation significantly increases project creation speed.

5. Organizing footage before editing reduces post-production effort.

---

# Long-Term Vision

Future versions may include:

* Integration with mobile editing applications
* Timeline export
* Scene synchronization with editing software
* AI-assisted editing workflows
* Missing-shot detection
* Assisted rough-cut generation

The long-term objective is to become the production layer that sits between the initial idea and the editing process.
