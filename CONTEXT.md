# video-blueprint

video-blueprint helps creators turn a video idea into a structured shooting plan and organize the footage captured against that plan.

## Language

**Project**:
The top-level container for a creator's video idea, planning conversation, production plan, shooting progress, and attached footage.
_Avoid_: Video, job, workspace

**Creator**:
The person preparing and shooting the video, primarily a solo practical-content creator.
_Avoid_: User, filmmaker, customer

**Planning Conversation**:
The guided exchange between the Creator and the AI assistant used to understand the video idea, audience, constraints, known steps, and expected challenges.
_Avoid_: Form, interview, chat

**Transcript**:
The stored text record of a Planning Conversation or voice dictation.
_Avoid_: Recording, chat log, notes

**Production Plan**:
The structured plan generated from a Planning Conversation, organized as Moments, Scenes, and Shots.
_Avoid_: Script, storyboard, edit plan

**Moment**:
A significant narrative event in the video. A Moment describes what matters in the story and is not the same thing as a Scene.
_Avoid_: Scene, chapter, step

**Scene**:
A concrete filming unit within a Moment that groups related Shots around a specific part of the shoot.
_Avoid_: Moment, sequence, section

**Shot**:
A specific piece of footage the Creator should capture for a Scene.
_Avoid_: Clip, take, asset

**Narrative Objective**:
The purpose a Moment, Scene, or Shot serves in helping the audience understand the story or instruction.
_Avoid_: Goal, task, requirement

**Framing Suggestion**:
Guidance for how a Shot should be visually composed.
_Avoid_: Camera setting, storyboard frame

**Visual Element**:
A subject, detail, action, or result that should be captured on camera.
_Avoid_: Prop, asset, b-roll

**Feedback**:
Creator guidance that changes the Production Plan globally or at a specific Moment or Scene.
_Avoid_: Comment, edit, revision

**Partial Regeneration**:
An update to only the affected part of the Production Plan after Feedback.
_Avoid_: Full regeneration, rebuild, reset

**Shooting Checklist**:
The shooting-mode view of the Production Plan, focused on Shot progress and missing footage.
_Avoid_: Task list, todo list, shot list

**Shot Status**:
The current capture state of a Shot: to shoot, shot, needs retake, or skipped.
_Avoid_: Task status, progress

**Footage**:
A media asset captured by the Creator and attached to a Moment, Scene, or Shot.
_Avoid_: Media, clip, file

**Footage Status**:
The usability assessment of captured Footage, such as good take, backup take, or unusable.
_Avoid_: Shot status, rating, label

**Missing Footage**:
Footage that is still needed for the Production Plan to be ready for editing preparation.
_Avoid_: Missing shot, gap, incomplete task

**Editing Preparation**:
The final planning outcome where captured Footage is organized against the Project hierarchy for easier editing later.
_Avoid_: Video editing, post-production, export
