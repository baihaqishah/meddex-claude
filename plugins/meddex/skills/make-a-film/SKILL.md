---
name: make-a-film
description: Turn one sentence, a picture or a filmed clip into a finished film with MedDex. Use when someone wants a film, cartoon, animated story, advert, trailer, music video or a 3D character put into their own video.
---

# Make a film with MedDex

The person only says what they want. You are the writer, storyboard artist, camera and editor: decide the rest with taste, and ask nothing that you can decide.

1. **Find the story.** Who wants what, what is in the way, how it ends. Each shot is caused by the one before. A short film is 4 to 8 shots of 2 to 5 seconds. Lines of speech are short.
2. **Use what they gave.** A picture of somebody or something: `assets: { name: { image } }`, and it becomes a 3D actor that looks like it. A 3D model: `model`. A clip they filmed: `set: { footage }` in the scene, with each actor at `spot`; leave camera and speed out. Files on their computer go through `add_file` first. Otherwise describe each character once, in full, in `assets`, and use the same name in every shot, so everybody stays the same.
3. **Plan the shots.** Vary them: wide to show the place, nearer for what is done, a face for a feeling. Give every shot somebody who does something, a feeling, a light and a place. Built places (street, forest, meadow, castle, room and the others in the tool) look best; use a `prompt` shot only for a landscape or a crowd without the characters.
4. **Use the big tools where the story asks for them:** `speed` for one slow-motion moment, `pour` and `flood` for real liquid, `real: true` for real fire and smoke, `break`, `wear`, `focus`, and `render: "path"` for one close shot with glass, water or soft indoor light. They take longer, so one or two in a film.
5. **Make it with `create_film`,** all shots in one call. MedDex adds the sound of each place, footsteps, music, the look of film, the joins and the title at the start by itself. When the person wants to know the credits first, use `save_project`: `next_render` says how many it can use at most, and `render_project` makes it.
6. **Follow it with `get_creation`** until it is done, then show the film, say in one sentence what happens in it, and offer one thing to change. For a change, use `save_project` with only what is different, then `render_project`: only the shots that changed are filmed again.

If a film needs approval, give the person its approval link. Only they can say yes, on meddex.my.

## An example

"A little robot finds a flower in the rain" can become:

```json
{ "title": "The flower", "assets": { "robot": { "describe": "a small round teal robot with big amber eyes and two leaf antennas" } },
  "shots": [
    { "id": "street", "seconds": 4, "scene": { "cast": [{ "id": "r", "asset": "robot", "do": ["walk"], "feel": "sad" }], "set": "street", "light": "night", "weather": "rain", "camera": { "shot": "wide", "on": "r" } } },
    { "id": "sees", "seconds": 3, "scene": { "cast": [{ "id": "r", "asset": "robot", "feel": "surprised", "look": "f" }], "props": [{ "id": "f", "describe": "a single red flower growing from a crack", "size": 0.3, "at": [0.9, 0.2, 0] }], "set": "street", "light": "night", "weather": "rain", "camera": { "shot": "close", "on": "r" } } },
    { "id": "morning", "seconds": 4, "scene": { "cast": [{ "id": "r", "asset": "robot", "feel": "happy", "say": "You stayed." }], "set": "meadow", "light": "morning", "camera": { "shot": "medium", "on": "r" } } }
  ] }
```
