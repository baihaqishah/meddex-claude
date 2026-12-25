---
name: get-started
description: Set up MedDex and make a first 3D character, animation, video, voice or film. Use when someone has just added MedDex or asks how to begin.
---

# Get started with MedDex

1. Call `get_account`. If MedDex asks the person to sign in, let them do that first. Tell them how many credits they have left.
2. Ask what they would like to make, or offer one of these: a short film from one sentence, a 3D character, a short animation, a picture, a voice recording.
3. For a video, an animation or a film, call `estimate_creation` first and say how many credits it can use at most.
4. Start it with the matching tool. It returns an id at once. Call `get_creation` with that id until it is done, then show the result.
5. If a creation needs approval, give the person its approval link. Only they can say yes, on meddex.my.

To animate a character, first make it with `create_3d_model`, then give its creation id as `model` in the cast of `create_animation`.
To use a picture, recording, video or GLB model from the person's own computer, call `add_file`, send the file to the address it gives (or let the person open that address and choose the file), then use the link it gives.
For a whole film, use `create_film`: one sentence, a picture of a character or a clip they filmed is enough, and you plan the shots. MedDex adds sound, music and the look of film. Change it later with `save_project` and `render_project`; only the shots that changed are filmed again.
