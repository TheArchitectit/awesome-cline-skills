---
name: kling-ai-media
description: AI video, image, multi-shot storyboard, character Element, and motion-controlled clip generation via the official Kling AI remote MCP server (https://kling.ai/mcp/plugin). This skill should be used when Cline needs to plan prompts, verify credit balances, obtain explicit user confirmation before paid media submissions, generate images or videos, or poll asynchronous generation tasks.
---

# Kling AI Media Generation

This skill guides Cline through visual prompt engineering, multi-shot storyboard planning, reusable character/product Element management, and safe execution of asynchronous image and video generation through the official Kling AI Global remote MCP server (`https://kling.ai/mcp/plugin`).

## When to Use This Skill

- Generating short-form product videos, UI hero animations, social clips, or cinematic B-roll from text prompts (`text_to_video`)
- Animating static UI mockups, product photos, or start/end keyframes into smooth video clips (`image_to_video`, `omni_ref_video`)
- Creating marketing stills, thumbnails, concept art, or reference frames (`text_to_image`, `image_to_image`)
- Maintaining character, mascot, or product visual consistency across multiple shots using reusable Elements (`element_create`, `element_list`, `element_get`)
- Transferring reference camera or body motion onto a target subject (`motion_library_list`, `motion_control`)
- Polling asynchronous `generationId` jobs and retrieving final downloadable asset URLs (`query_tasks`)

## Prerequisites

Configure the official Kling AI Global Streamable HTTP MCP server in Cline's MCP settings (`https://kling.ai/mcp/plugin`). Authentication uses standard OAuth 2.1 with Dynamic Client Registration and `S256` PKCE—no static API keys need to be stored in project files.

## Instructions

### Step 1: Initial Assessment & Free Discovery

1. Clarify the desired output modality (image vs. video), aspect ratio (`16:9`, `9:16`, `1:1`), target duration (`5s` or `10s`), and visual style.
2. Call read-only discovery tools first (0 credits consumed):
   - `who_am_i` and `query_membership_and_credits` to inspect supported model parameters and available credit balance.
   - `element_list` or `motion_library_list` if the user wants recurring subject consistency or motion transfer.
   - `file_upload` if local reference images or keyframes must be staged prior to generation.

### Step 2: Explicit Pre-Submission Confirmation (Credit Gate)

Before invoking any of the 7 credit-consuming submission tools (`text_to_image`, `image_to_image`, `text_to_video`, `image_to_video`, `omni_ref_video`, `motion_control`, `element_create`), present a concise parameter summary to the user and wait for confirmation:
- Selected tool and model version
- Structured prompt (subject, camera movement, lighting, composition)
- Aspect ratio, resolution/mode, and duration
- Current credit balance from `query_membership_and_credits`

Never auto-retry a paid submission tool on transient timeout without checking `query_tasks` first.

### Step 3: Asynchronous Submission & Task Polling

1. Invoke the approved generation tool once and record the returned `generationId`.
2. Poll `query_tasks` with that `generationId` (typically every 10–15 seconds for images and 15–30 seconds for videos) until task status reaches `succeed` or `failed`.
3. Extract the completed `works[].url` media links and present them clearly to the user.

## Best Practices

- **Structure video prompts clearly**: Specify `[Subject & appearance] + [Action] + [Environment & lighting] + [Camera movement, e.g., slow dolly-in, orbital pan, locked tripod]`.
- **Generate reference stills first for complex scenes**: Approve a fast `text_to_image` frame before committing video credits with `image_to_video`.
- **Reuse Elements for multi-shot continuity**: Register recurring characters or products once via `element_create` and reference them across shots.

## Common Pitfalls

- **Duplicate credit spend on retries**: Always query `query_tasks` before re-submitting if a network request times out after submission.
- **Conflicting camera directives**: Avoid combining contradictory camera motions (such as simultaneous zoom-out and macro close-up tracking) in a single 5-second shot.
- **Missing aspect ratio alignment**: When using `image_to_video`, match the target video aspect ratio to the input reference image dimensions to avoid unintended cropping.

## Examples

### Example 1: Product Hero Video from a Static Mockup

**Input**: "Turn `./assets/bottle-studio.png` into a 5-second 16:9 hero video with a slow dolly-in and warm rim lighting."

**Output**:
1. Cline calls `query_membership_and_credits` and `file_upload` for `./assets/bottle-studio.png`.
2. Cline presents the proposed `image_to_video` parameters (`16:9`, `5s`, prompt: `"Glass skincare bottle on dark slate surface, warm golden rim light sweeping across frosted glass, slow steady camera dolly-in, shallow depth of field"`) for user approval.
3. After confirmation, Cline calls `image_to_video`, polls `query_tasks` with the returned `generationId`, and returns the rendered MP4 URL.

### Example 2: Multi-Shot Storyboard with Consistent Mascot

**Input**: "Create a 2-shot vertical reel featuring our robot mascot opening a laptop and waving at the camera."

**Output**:
1. Cline checks `element_list` for an existing mascot Element (or proposes `text_to_image` + `element_create` first).
2. Cline drafts two sequential `9:16` shot prompts referencing the mascot Element, confirms parameters with the user, submits via `omni_ref_video`, and polls `query_tasks` until both clips succeed.

## Cline Workflow Notes

1. **Install location**: Copy this skill directory to `.cline/skills/kling-ai-media/` (project-level) or `~/.cline/skills/kling-ai-media/` (global), or reference upstream skills at https://github.com/klingai-tech/skills.
2. **Activation**: Cline suggests this skill when prompts mention AI video generation, image-to-video animation, storyboards, motion control, or Kling AI MCP tools.
3. **Progressive loading**: Only YAML frontmatter loads initially; full workflow instructions activate via `use_skill` when needed.
