# Generate and Deliver a Short Video

## Carry the prompt into generation

- Keep the user's scene order, timing, camera moves and strict exclusions intact when you delegate generation. Restate the exclusions in your own brief so they survive the handoff.

- Apply any standing exclusion the user has set for this kind of video, such as no people in landscape films, unless the current prompt asks for the opposite.

- Ask the generation worker to return the exact delivered file path, measured duration, resolution and frame rate, whether an audio track exists, and frame checks at timestamps covering every scene.

- Ask the worker to check the strict exclusions in those frames, such as people, buildings, text, subtitles, logos or watermarks, and to name any scene that is missing or weak.

## Verify before delivery

- Copy the delivered file path character for character from the worker report. Never rebuild a project folder name from memory or from an earlier project, because similar folder names splice together easily.

- Check that the exact path you are about to attach exists with `muse.exec` before you send it. A path that fails this check means the delivery would reach the user broken, so fix the path from the worker report first.

- Probe the file yourself with `ffprobe` through `muse.exec` when the reported specs decide what you tell the user. Compare measured duration, resolution and frame rate against what the prompt asked for.

- State every shortfall plainly in the delivery message, such as a prompt asking for 8K or 120fps when the file measures 1280 by 720 at 24fps. Never repeat the prompt's quality claims as if they were measured facts.

- Report only what the frame checks actually showed, scene by scene in brief. Say when a scene is missing instead of describing the prompt back to the user.

## Deliver the checked file

- Attach the verified file on its own line and keep the sentence before it complete. Use the same copied path in the attachment that passed the existence check.

- Offer titles or a description once for a batch of videos, not after every delivery. When the user answers with the next prompt instead, prepare one combined pack later or let the offer rest.

- Treat an identical prompt resent soon after a delivery as possible non-receipt before treating it as a new request. Ask whether to resend the finished video or generate another version, and resend the verified file when that is the choice.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Anchor a real place with a genuine reference photo when the worker can use one. It holds the geography and vegetation closer to the location than text alone.

- Keep a collection index of delivered videos with measured specs when the user generates them in batches. It makes resending and pairing earlier videos a lookup instead of a search.
