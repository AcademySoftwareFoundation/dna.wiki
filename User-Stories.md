# Functional Requirements - Production Coordinator

As a Production Coordinator, I want to write and publish accurate notes following the studio formatting standards for the shot versions reviewed so that artists can understand the comments (Supervisors give during the review session).

## 1.0 [Import / create playlist for review]
As a Production Coordinator, I can create a playlist of all needed versions for the review session so that they can be reviewed.

Acceptance Criteria:
* Have a playlist of all versions of shot / asset needed for review session in the correct order.
* Be able to open the playlist in any software required.

 
## 2.0 [Import new shots called out by Supervisor]
As a Production Coordinator, I can add any versions called out by the Supervisor into the playlist so that they can be reviewed or referenced. 

Acceptance Criteria:
* Can locate and add the version to the playlist.
* Can write notes for the new version.
 

## 3.0 [Sync between version in review and version notes are added to]
As a Production Coordinator, I keep track of which version is being reviewed and which version I am adding notes to in order to ensure the notes are addressed to the correct version and artist.

Acceptance Criteria:
* The same version is being reviewed and annotated.
* Switch / sync between versions as the review progresses.


## 4.0 [Write accurate notes]
As a Production Coordinator, I write accurate notes as quickly as possible to keep up with the notes given verbally and visually by the Supervisor so that the notes are accurate enough for me to do as little editing as possible before sending them. 
 
Acceptance Criteria:
* Add a note to the correct version.
* Reference correct version, artist, supervisor in the note. 
* Clearly and quantifiably explain what supervisor wants changed in the version.
* Reference frames to which the notes apply.
* Use appropriate department syntax, colloquialisms, and jargon. 
* Allow multiple users to type notes for the same shot version asynchronously.


## 5.0 [Clean up notes]
As a Production Coordinator, I clean up my notes so that the artist reading them can understand the directions given by the Supervisor. 

Acceptance Criteria:
* Ensure references to other versions / shots / reference materials are correct.
* Cut fluff / fat - make notes concise.
* Verify spelling is correct.


## 6.0 [Format and add links / tags / action items]
As a Production Coordinator, I format my notes according to studio standards so that all relevant information is clearly passed along to all relevant parties. 
 
Acceptance Criteria:
* Highlight department colours.
* Validate tags or #hashtags for accuracy.
* Link artists / supervisors to relevant notes.
* Format to studio standards.
* Add action items.
 

## 7.0 [Distribute notes to artists / production / client]
As a Production Coordinator, I distribute the notes to all stakeholders so that everyone has a written record of the notes the Supervisor gave during the review session. 

Acceptance Criteria:
* Publish notes in shotgrid.
* Email notes.
* Notify artists that notes are available via app / email / messenger.


# Individual Interviews Summaries

## Perrine Schaler - Production Coordinator - Advertising agency; ex-MPC.

### Review Tools & Workflow
- **ShotGrid Review**: Linked to playlists, but text formatting can be problematic
- **RV Integration**: Preferred for ease of use
  - Playlists are created in ShotGrid but opened in RV for review at VFX studios
- **Alternative Tools**: Smaller studios may use manual methods (Excel) or lack ShotGrid access

### Studio Setup
- Portable PC setup in Paris studio allows transitions between laptop in review room and stationary workstation

### Communication & Notifications
- Internal messaging system notifies artists of updates
- Production usage: 100%
- Artist adoption: ~50% (some reluctance) therefore need to contact artists individually

### Dailies Sessions
- Typically conducted in-room with all participants present
- Remote sessions: Conducted via screenshare
- Recording practices:
  - Google Meets sessions are recorded
  - In-person sessions often aren't recorded: this means either a laptop or notepad is used to record notes
  - Notes are sometimes lost/erased in Shotgrid

### Data & Export
- Notes generally not exported
- Other production data is exported as needed
- ShotGrid assigns notes to specific tasks and subjects

### Pain Points
- **Note-taking speed**: Supervisors speak quickly, requiring rapid transcription
- **Accuracy**: Critical to capture exactly what supervisors say
- **Clarity**: Ensuring notes accurately reflect supervisor intent
- **AI limitations**: Automated note-takers often produce unclear or nonsensical results



## Melanie McDaniel - Production Manager - Baked Studio

### Review Process
- **ShotGrid**: Primary tool for shot notes
- **Client Annotations**: Received directly from clients
- **Note Entry Methods**:
  - Direct entry into ShotGrid
  - Google Spreadsheets (preferred for client sessions due to simultaneous multi-user editing)
  - Client submits notes to studio via email

### Tools & Preferences
- **RV**: Not currently used (previously used for ShotGrid ingestion)

### Pain Points
- Bulk attaching notes to shots in ShotGrid
- Shot identification could be easier in RV
- Need simpler workflow for uploading and attaching written client notes to ShotGrid



## Andrea Rosado - Production Coordinator - Baked Studio

### Review Workflow
1. Prepare playlist in ShotGrid
2. Client reviews playlist (typically client-hosted via Evercast or similar platform)
3. Shots delivered via Massive or shared through submission sheets (Google Sheets via email)
4. Manual note-taking during review
5. Transfer notes to ShotGrid and assign to artists
6. Update Google contact sheets
7. Generate contact sheets directly from ShotGrid

### Session Details
- **Duration**: 30 minutes to 1 hour
- **Platforms**: Google Meet, Zoom, phone, and online review platforms

### Pain Points
- Time-consuming process of preparing notes for ShotGrid upload
- AI note-taking tools unsuitable due to overly verbose, long-format output (not concise enough for production needs)



## Lisa Briggs - Production Manager - Dreamworks

### Process
- **Tags**: Added manually
- **Color Coding**: Highlights organized by department
- **Google Sheets**: Used to share current shot information with artists during review

### Technical Challenges
- **Validation Issues**: Requires exact match for tags and department names (e.g., "anim" vs "animation")
  - **Potential Fix**: Implement dropdown validation to present users with standardised options
- Intimate or confidential meetings are not always recorded, so Production Coordinators can't review recording to verify information

### Time Investment
- **Pre-meeting**: 30min to 1 hour
- **Meeting**: 1+ hours
- **Post-meeting**: 1 hour
- **Total**: 3 hours per review session for long complex reviews

### Tools
- ShotGrid
- Email for note distribution
- Custom GUI: Internal tool for taking notes on assets without versions (e.g., massets), automatically links notes to asset through ShotGrid
- Modelers will screen share Maya for reviews
- Some shows using SyncSketch



## Yi Shen - Production Trainer | Shaina Wiarda - Production Coordinator - Sony Picture Imageworks

### Process
- **Tags**: Added manually (department, director)
- **Cross-department Notes**: Must be manually sent to other departments after review
- **Artist Coordination**: Manually call artists/departments into meeting via chat

### Technical Challenges
- **Concurrent Editing**: Only one person can take notes at a time (risk of deletion with multiple editors)
- **JTS Integration**: Issues creating notes for shots without a JTS number (internal shot version tracking system)
  - **Workaround**: Use placeholder "-1" instead of actual tracking number (e.g., 21345)
- **Terminology Differences**: Notebox uses "action item", ShotGrid uses "tag"

### Tools
- ShotGrid
- Notebox

## Ideas for Improvement

### Features Wanted
- **Asynchronous Notes**: Allow multiple users to contribute notes without conflicts
- **Metadata Integration**: Supply metadata with transcript to automatically track which shot is being reviewed
- **Data Validation**: Standardize tags and department names with dropdown options

### Strategic Considerations
- ShotGrid review functionality is already robust
- Focus on creating tools that complement rather than duplicate existing ShotGrid features



## Jasmin Reed - Production Supervisor - WDAS

### Process - Storyboard and script reviews
- **Notes**: verbatim notes taken manually in Word Doc or Google Doc. 
- **Distribution**: Shared via internal drive or Google Drive, and emailed out
- **Media**: printed out scripts, whiteboard and projected storyboards on screen.
- Shared via internal drive or Google Drive, and emailed out
- Uses initials for people eg Tom Kinder = TK
- Story Artists connect their machine / laptop to show work
- Only or pitching the boards: sketches and boards + voice can be recorded for tempo 

### Process - Visual dev, Character assets, Environment assets
- Don’t use Shotgrid for notes
- Use Word / Google Doc
- **Distribution**: shared via internal drive or Google Drive, and emailed out

### Process - Layout to Comp
- Use Shotgrid, OpenRV
- Same workflow as other studios using SG and RV

### Process - Editorial
- **Software**: Avid, has a type of timeline in it
- Action point notes for sketch / image / script
- All sessions in editors' room
- **Distribution**: shared via internal drive or Google Drive, and emailed out


### Security
- Meetings not recorded for security reasons
- A software to securely transcribe meetings has never been pitched
- Production has asked for recordings/transcription of the long (6hrs) storyboard meetings due to verbatim requirement
