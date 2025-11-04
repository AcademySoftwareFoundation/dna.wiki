> Note: *While there are many ways to take notes in the M&E world, there are a few steps that have surfaced after being iterated on by many larger companies in the industry. This document hopes to start there, with what is mostly established as the important elements of the note-taking process, independent of what applications are used.*

## Universal Step 1: Organizing by Context
Notes need to be attached to a context. What is the note on? a recent version? is it for the whole shot, and applied to all versions? The industry standard is to utilize relationships between versions, tasks, shots, sequences and so on. These relationships allow context for a note to be readily retrieved. Tracking and storing these relationships is what makes production tracking software so useful.

<img width="800" alt="shot_03" src="https://github.com/user-attachments/assets/62a239c8-6886-4113-8545-22da60f487d5" />

## Universal Step 2: Review Preparation
To start a review, Coordinators typically prepare media in a playlist that they can load into a review platform for media playback. Once a review platform is chosen, one important thing is to make sure the history of the work (earlier versions, notes) are also accessible for comparison. Many proprietary platforms do this natively.

## Universal Step 3: Media Playback
Reviewing media means playing back media, and often a way to view that playback collaboratively. Many approach this with a presenter - viewer setup, like a video conference with screen sharing. Open-RV has a Live Review feature that allows users to select a version and have that be the version everyone else sees as well. 

## Universal Step 4: Taking and Saving Notes and Annotations
The core of any review session is capturing feedback in a way that's actionable and traceable. Notes in VFX workflows typically fall into several categories: frame-specific notes, overall version feedback, and general task direction. In addition to notes, many review platforms support multiple annotation types including text overlays, drawn shapes, arrows, and freehand sketching directly on the video timeline.

## Universal Step 5: Distributing Notes
Whether via email or through direct API integration with a production tracking tool, notes need to find their way to the relevant parties. Can think of this as a git-push to remote, where notes are shared for continuing tracking and collaboration. This is also where you'll see applications with options to generate exported files like CSVs or PDFs.

<img width="3380" alt="diagram_00" src="https://github.com/user-attachments/assets/430fbbdc-7a83-4cae-a536-87f41545cedb" />

## New Additional Step 1: AI Transcription

## New Additional Step 2: LLM Summary and Note Recommendation

<img width="4264" alt="diagram_01" src="https://github.com/user-attachments/assets/7f02c1d7-f921-4f35-929a-c1600284a246" />

## Full Integration with Production Tracking Application

<img width="4264" alt="full_integration_01" src="https://github.com/user-attachments/assets/466ab2fd-8b00-4257-ba45-8bdc81b4c269" />

---

## User Story and Flow:

**Name:** Example
**Role:** Production Coordinator
**Studio:** Example
**Context:** Visual Effects for Film and Media
**Macro Goal:** To maintain and communicate an accurate and up-to-date record of work done and to be done on media projects.
**Workflow Goal:** To capture and distill important information discussed in dailies meetings to create actionable next steps for artists and team members while supporting the macro goal.

### User-flow Using Open RV, Base OS, and Libre Office Calc

| Step | User Action | Tools Used | Pain Point | Outcome |
|---|---|---|---|---|
| Preparing a Review | Make and wrangle a list of versions for review. | OS Default File Manager, OpenRV | Adding versions one by one takes a long time. | Versions available in review software, but adding is slow. |
| Selecting Review Media | Choose the active version being discussed and or played. | OS Default File Manager, OpenRV | Syncing with other reviewers requires they also have RV installed. | RV review session is synced. |
| Taking Review Notes | Make notes based on key points and next steps mentioned in the session. | Libre Office Calc | Separate application, requires some manual setup e.g column headers, table formatting. | Notes taken based on discussion. |
| Making On-Media Annotations | Add context to notes by drawing or otherwise annotating directly on media. | Open RV, OS Screenshot, Libre Office Calc | Need to screenshot with limited context e.g frame number. Manually pair with notes. Hard to import elsewhere. | Annotations collected in Libre Office, paired with notes.  |
| Committing Notes | Save notes once typed. | Libre Office Calc | Separate application, requires some manual setup. Notes not available to other users without shared filesystem access / cloud. | Notes saved available on filesystem. |
| Pushing / Exporting Notes | Export CSV from Libre Office Calc | Libre Office Calc | Images need to be exported separately.  | CSV and images available for import or email sending.  |


### User-flow Using Flow PTR Web App

| Step | User Action | Tools Used | Pain Point | Outcome |
|---|---|---|---|---|
| Preparing a Review | Make and wrangle a list of versions for review. | Media App, Shots Page, Custom Grid Page. | Adding versions one by one takes time, sometimes you may want to reference media that isn’t in SG.  | Versions available in review software, but adding is slow and reference material has to be shared separately  |
| Selecting Review Media | Choose the active version being discussed and or played. | Creative Review, Overlay Player, Screening Room along with Communication tool of choice (Clearview, Zoom, Teams, ect.) |  | Users can select versions to review and be in sync, but requires separate video conferencing tools to communicate.  |
| Taking Review Notes | Make notes based on key points and next steps mentioned in the session. | Creative Review, Screening Room, Sheets/Excel, Communication tool (Zoom, Teams, ect) | Depending on the individual separate application can be used, manual copying of notes, lost feedback | Notes taken based on discussion  |
| Making On-Media Annotations | Add context to notes by drawing or otherwise annotating directly on media. | Creative Review, Overlay player, Screening Room, or communication tool used (Clearview, Zoom, Teams, ect.) | Annotations can get lost, and have to be manually tracked to the version/note if taken in a different software other than SG.  | Annotations can be saved as a note for review within the review session |
| Committing Notes | Save notes once typed. | Creative Review, Overlay Player, Screening Room, Sheets/Excel, Communication tools (Clearview, Zoom, Teams, ect.) | Manual copying of notes to be submitted if used outside of SG.  | Notes are saved to SG  |
| Pushing / Exporting Notes | Export CSV from Libre Office Calc | SG |  | CSV and images available for export or email sending. |
