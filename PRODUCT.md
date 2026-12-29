# Go Dubbing — Product Brief

## Product

Go Dubbing is a website where friends gather in persistent rooms, record dialogue for prepared, permitted video clips, and watch the group’s completed dub together. Clips can come from different genres and countries and are recorded in their original language.

## People and rooms

- A person needs an account with a profile name and avatar.
- A room is private and persistent, with up to six participants in this version.
- Any participant can invite another user through an existing friend connection or by user ID.
- A person can request to join by Room ID. The leader approves the request.
- Anyone in the room can invite people, but new people can join only between Games.
- Between Games, participants can leave and the leader can add or kick participants. The leader can end the room.
- If the leader leaves, they can choose a successor. If they leave without choosing, the longest-serving participant becomes leader.
- Blocking a user prevents direct invitations and Room ID join requests between those two users in either direction. It does not remove someone already in a room.

## Clip catalog

- The catalog contains clips the service has permission to use. Catalog managers prepare clips with Characters and Dialogue Lines before they are available to groups.
- Each clip is labeled with its original language, speaking Character count, and estimated recording time. The service does not translate or adapt dialogue.
- A clip is available to a group only when the group size is no greater than the clip’s number of speaking Characters.
- A Character is assigned wholly to one participant. No Character’s lines are split among multiple participants.
- A participant can play multiple Characters. Assignments balance estimated dialogue workload first, then Character count. For example, with four participants and six Characters, two participants receive two Characters each and the other two receive one each.
- Identifiable spoken or sung words over music count as a Character. Instrumental music and sound effects remain in the clip.
- The catalog has no age or content notices in this version.

## Game flow

### 1. Select and prepare

The leader selects a clip while the group is together in the room. Everyone goes to the Ready Screen, where they can preview the original clip together and see each participant’s ready status. Preview playback is synchronized and controlled by the leader. The leader can start only when everyone is ready.

### 2. Assign and record

Starting the Game locks the room roster through the group watch: people cannot join, voluntarily leave, or be kicked. The system assigns Characters after the leader starts. Everyone sees their assigned Character or Characters for a 10-second countdown, then goes to their own private Recording Screen.

Participants record their Dialogue Lines in order. They can listen to the reference, retry a line, and review or replace takes before marking recording complete. The latest take is kept. Once marked complete, a participant cannot reopen recording; they can interact with other finished participants and wait.

While recording, a participant can see the other participants’ progress but cannot see or listen to their recordings. Live voice chat is disabled on the Recording Screen. Voice chat is available on the Ready Screen, in the Waiting Room, and in the Meeting Room. Participants can mute themselves.

Participants who finish recording go to the shared Waiting Room. They can talk with other finished participants while the remaining participants record.

### 3. Disconnects and incomplete recording

A disconnected participant has 60 seconds to reconnect. Their role and saved takes are retained. If they do not return within that window, they are marked incomplete and the Game can proceed. Their missing Dialogue Lines use the original audio by default; before playback, the leader can choose silence instead. Any takes they completed are kept in the mix.

### 4. Watch together

When all participants have finished or been marked incomplete, everyone goes to the Meeting Room and the completed dub plays automatically in sync. The leader can replay the video; other participants cannot control playback. Voice chat remains available during the watch.

A Speaker Note appears in a corner of the video to identify the speaking participant. It shows only that participant’s avatar followed by their name.

After playback, the group returns to the persistent room. The leader can replay the completed dub or select another clip for a new Game. The completed dub is available only if the video has played through to the end at least once, and remains available until the leader returns the group to the lobby. Individual takes are deleted at that point. There is no download in this version.

## Canceling a Game

The leader can cancel an active Game. Everyone returns to the persistent room, and recordings from the canceled Game are discarded.

## Domain language

See [GLOSSARY.md](./GLOSSARY.md) for the project’s canonical terms.
