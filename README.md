# Jatayu and Ravana

A 2D anime storyboard and image generation kit for the Ramayana episode about Jatayu’s attempt to rescue Sita Ma.

[Read the episode](context/JATAYU-STORY.md) · [Browse the locked designs](2D%20Anime/Locked%20Designs/README.md) · [Check continuity](2D%20Anime/Production/03_Continuity/Continuity.md)

![Jatayu and Ravana](2D%20Anime/Style%20study/Jatayu%20and%20Ravana.png)

## Generate the storyboard

1. Read the story and continuity notes. Follow [storyboard.json](storyboard.json) in array order for the 344 timed shots and 12 provisional opening shots. Preserve the P118 inserts and the interrupted credits.
2. Look up each shot ID in [prompts.json](prompts.json). Start with KF01 and use subsequent keyframes for movement. Reference filenames point to the locked designs, the style study or earlier frames to generate during this run. Finished frames are intentionally excluded.
3. Attach the actual relevant reference images to each generation request. Locked sheets control identity, anatomy, costumes and locations. Use the style study for ink and cel shading. Follow continuity for injuries, screen direction and lighting.
4. Distribute independent scenes across as many concurrent workers as available. Start with one frame per shot. When a prompt depends on a previous image, generate that prerequisite first or use the locked references and shot description to establish it. Keep independent work running during review.
5. Save one clean 2:1 frame per PNG under outputs/ using the prompt key as its filename. Check faces, props, injuries and staging against adjacent frames. Assemble contact sheets in story order. Add lettering and credits in the edit.

The source materials are read-only during generation. Keep new images, progress records and revisions under outputs/.
