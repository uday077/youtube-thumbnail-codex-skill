# YouTube Thumbnail Design Skill for Codex

Create YouTube thumbnail prompts, turn a rough sketch into an AI art brief, or review an existing thumbnail for mobile readability. The skill supports reference-led design, sketch-to-thumbnail composition, and AI artwork with manually placed text.

## Use in Codex

Clone this repository and open its root in Codex, or copy the [youtube-thumbnail skill folder](.agents/skills/youtube-thumbnail) into your project's .agents/skills directory. Start a fresh session and invoke the skill by name.

> $youtube-thumbnail Meri Hindi video mein balcony ki mirchi par pehla fruit aaya hai. Title hai “60 din baad pehli mirchi”. Mere paas plant ki photo hai. Mobile ke liye thumbnail brief aur ek alternate crop do.

## Worked example

For this brief, crop around the first chilli, with the gardener's fingertip beside it for scale. Keep enough of the stem to show it is growing on the plant. The title supplies elapsed time, so the image can show the payoff without a day counter. For a second version, widen the crop to include the pot. Compare whether the close crop makes the tiny fruit easier to recognize when both previews are 160 pixels wide.

## Pick a starting point

| What you have | What to ask for |
| --- | --- |
| A reference and your own assets | Translate the visual hierarchy into a new composition and provide a regional edit prompt. |
| A sketch | Preserve the subject positions, relative scale and interactions in a generation prompt. |
| A rendered image | Review the crop and specify exact type, contrast and placement for the final edit. |

## Design study

The three production methods were informed by Ritu Solanki’s video *3 FREE AI Methods to Make High CTR Thumbnails (Copy Me)*. Useful checkpoints in the source video include 05:59–06:00 for text contrast, 07:11–08:41 for reference editing, 08:59–09:35 for sketch interpretation, and 10:09–10:23 for manual finishing.
