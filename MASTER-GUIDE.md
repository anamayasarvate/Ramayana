# Jatayu and Ravana • Five-chat production guide

## Launch

Open five separate Codex cloud chats on **anamayasarvate/Ramayana**, main commit `55bf8ee01c5af7ef53a4c4fabe312b9eba8cf873`. Attach this same guide to each, then paste one matching launch line below. If a checkout opens empty, read the pinned tree from origin/main using git archive into a fresh temporary directory. Verify the source revision before generating.

Each chat requests one lead plus six concurrent workers. Five chats could use 35 agents total if capacity permits. Shared usage and image limits still apply. If fewer slots are available, queue the same assignments. Each lead controls only its own run.

| Chat | Assignment | Inclusive range | Shots | PNG keys |
|---|---|---|---:|---:|
| 1 | Cold open, opening montage and first clash | P001–P082 | 94 | 133 |
| 2 | Fight aboard the Vimana, including P118A–F | P083–P144 | 68 | 109 |
| 3 | Escalation and ambush | P145–P205 | 61 | 117 |
| 4 | Last flight and mutual strike | P206–P267 | 62 | 127 |
| 5 | Regeneration, witness and interrupted credits | P268–P338 | 71 | 108 |
| **Total** | | | **356** | **594** |

Use storyboard.json array order throughout. Chat 1 includes OP001–OP012 between P044 and P045. The 594 keys comprise 356 first frames, 121 additional movement frames and 117 revision variants. Keep all filenames including suffixes. Select one approved version per movement frame for playback.

## Paste one line per chat

> Run Chat 1 (P001–P082) under the attached master guide. Act as lead and spawn six parallel workers for W1–W6. Generate and review all 133 assigned PNGs, deliver handoffs early and package this section. Report blocked keys and actual worker count.

> Run Chat 2 (P083–P144) under the attached master guide. Act as lead and spawn six parallel workers for W1–W6. Generate and review all 109 assigned PNGs, deliver handoffs early and package this section. Report blocked keys and actual worker count.

> Run Chat 3 (P145–P205) under the attached master guide. Act as lead and spawn six parallel workers for W1–W6. Generate and review all 117 assigned PNGs, deliver handoffs early and package this section. Report blocked keys and actual worker count.

> Run Chat 4 (P206–P267) under the attached master guide. Act as lead and spawn six parallel workers for W1–W6. Generate and review all 127 assigned PNGs, deliver handoffs early and package this section. Report blocked keys and actual worker count.

> Run Chat 5 (P268–P338) under the attached master guide. Act as lead and spawn six parallel workers for W1–W6. Generate and review all 108 assigned PNGs, deliver handoffs early and package this section. Report blocked keys and actual worker count.

## Worker ownership

Ranges include both endpoints and every intervening storyboard entry. Each worker owns every prompt key for its shots. The lead schedules dependencies, reviews seams and assembles deliverables.

| Chat | W1 | W2 | W3 | W4 | W5 | W6 |
|---|---|---|---|---|---|---|
| 1 | P001–P014 | P015–P031 | P032–OP007 | OP008–P055 | P056–P070 | P071–P082 |
| 2 | P083–P093 | P094–P107 | P108–P118A | P118B–P123 | P124–P133 | P134–P144 |
| 3 | P145–P154 | P155–P163 | P164–P173 | P174–P184 | P185–P194 | P195–P205 |
| 4 | P206–P214 | P215–P225 | P226–P235 | P236–P246 | P247–P258 | P259–P267 |
| 5 | P268–P276 | P277–P289 | P290–P299 | P300–P311 | P312–P324 | P325–P338 |

## Cross-chat handoffs

Cloud chats may have isolated filesystems. Each lead should export the approved PNGs below as soon as ready. Download them from the producer and attach them in the receiving chat with their original names. Store incoming copies in `outputs/chat-N/incoming/`. Keep working on independent frames while waiting. Chat 5 should deliver the pure black P322 plate first. Chat 4 should send P234 and P235 first-frame references before waiting for the later replay.

| Producer | Send this file | Receiver | Required by |
|---|---|---|---|
| Chat 4 | `P234_KF01.png` | Chat 5 | `P300_KF01` |
| Chat 4 | `P235_KF01.png` | Chat 5 | `P301_KF01` |
| Chat 4 | `P235_KF01_v02.png` | Chat 5 | `P301_KF01_v02` |
| Chat 4 | `P235_KF01.png` | Chat 5 | `P302_KF02` |
| Chat 5 | `P272_KF01.png` | Chat 4 | `P246_KF01_v02` |
| Chat 5 | `P302_KF02.png` | Chat 4 | `P235_KF02` |
| Chat 5 | `P322_KF01.png` | Chat 1 | `P005_KF01` |
| Chat 5 | `P322_KF01.png` | Chat 3 | `P190_KF01` |

## Shared production rules

1. Read README.md, context/JATAYU-STORY.md, 2D Anime/Locked Designs/README.md and 2D Anime/Production/03_Continuity/Continuity.md. Keep sources read-only. Use storyboard.json for timing and staging and prompts.json for exact keys and attachments.
2. Before rendering, resolve references by filename. Attach actual locked sheets for identity, anatomy, clothing and geography, and the Jatayu and Ravana style study for fine ink and matte cel shadows. Use clean full-bleed 2:1 PNGs with unmarked foreheads. Add lettering and credits in the edit.
3. Prioritize KF01 across shots, then motion and variants. Follow reference dependencies even when they point forward. Inside a chat, request the file from its owning worker. For a cycle, establish a provisional frame from locked art and shot notes, then recheck against the completed reference. Flag unresolved dependencies. Reuse unchanged approved plates where specified.
4. Save only owned images in `outputs/chat-N/frames/<exact_prompt_key>.png`. Keep separate worker logs under `outputs/chat-N/logs/`. On resume, verify existing approved files and skip them. Preserve rejected attempts separately. Only the owner revises a shot. Resend changed handoffs and flag affected downstream keys.
5. Review each worker boundary and send the last approved shot of each section to the next chat for comparison. Check Sita’s bells and blindfold, Ravana’s voices, deck damage, wing loss, sword direction and lighting. Match P300–301 to P234–235 exactly, hold P302, preserve the P319–320 freeze and resume the throw at P332.

## Delivery and control

Each lead returns a section ZIP containing frames, a storyboard-order contact sheet and a manifest recording key, shot, worker, status, selected version, references and outstanding fixes. Exclude incoming copies from counts. Report approved, pending and blocked totals after each worker batch.

To check progress, send **“List active workers, approved keys and missing handoffs.”** To stop all five runs, send **“Interrupt all workers now, stop new generations and report saved progress”** in each chat. In-flight requests may finish.

After all five exports arrive, provide them to Chat 5 and send **“Assemble the master storyboard from the five exports. Check exact key coverage against prompts.json, report duplicates or gaps, and create the ordered contact sheets.”** Verify 594 unique source keys and 356 shot entries. Keep the 12 opening shots provisional and preserve all 344 timed shots at 24 fps, including the interrupted credits. Route corrections to the original owner.
