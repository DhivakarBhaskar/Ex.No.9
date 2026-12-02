# Ex.No.9 — Exploring AI Prompting Techniques for Video Generation

> **Experiment:** Compare how simple, detailed, and refined prompts affect the quality, coherence, motion, and visual style of AI-generated videos.

## Aim

To explore text-to-video prompting techniques and understand how prompt structure influences the quality, consistency, motion, and style of generated videos. The experiment compares a basic prompt with progressively detailed prompts using the same scene.

## Objectives

- Understand the difference between simple and detailed video prompts.
- Identify the subject, setting, action, camera movement, lighting, and visual style before writing a prompt.
- Generate or plan video outputs using a text-to-video model.
- Compare prompt versions using consistent evaluation criteria.
- Learn how iterative refinement improves control over generated video.

## Tools

Choose one available text-to-video tool for the experiment. Examples include:

| Tool | Use |
|---|---|
| [OpenAI Sora](https://sora.com/) | Generate video clips from text prompts |
| [Runway](https://runwayml.com/) | Text-to-video and video editing workflows |
| [Pika](https://pika.art/) | Create and modify short AI videos |
| [Kling AI](https://klingai.com/) | Text-to-video and image-to-video generation |

*Availability, features, free credits, and output limits may vary by tool and account. DALL·E and Midjourney are primarily image-generation tools, so use a dedicated video model for this experiment.*

## Experiment Scenario

A small red fox walks through a green forest during early morning. Sunlight passes through the trees, leaves move gently in the breeze, and the camera follows the fox.

Using one consistent scene makes it easier to compare how adding prompt details changes the generated result.

## Procedure

1. **Understand the scene:** Identify the main subject, environment, action, colors, lighting, mood, camera angle, and visual style.
2. **Write a basic prompt:** Describe only the main subject and action.
3. **Add visual details:** Specify the environment, colors, textures, weather, and lighting.
4. **Describe motion:** Explain how the subject and background should move.
5. **Add camera instructions:** Specify the camera angle, framing, and movement.
6. **Specify the style:** Choose a consistent look, such as cinematic realism or animation.
7. **Generate the clips:** Use the same video-generation model and, where possible, the same duration and aspect ratio for each prompt.
8. **Compare the results:** Evaluate subject accuracy, motion, consistency, visual quality, and prompt adherence.
9. **Refine the prompt:** Correct the most noticeable issue and generate another version.

## Prompt Development

### 1. Basic Prompt

```text
A red fox walking through a green forest.
```

**Purpose:** Establishes the subject, action, and setting with minimal instructions.

**What to examine:** Does the video show a fox? Is it walking? Does the scene look like a forest? Are the subject and action clear?

### 2. Detailed Prompt

```text
A realistic red fox with rich orange-red fur and a bushy tail walks slowly along a narrow trail in a dense green forest during early morning. Tall trees surround the path, soft golden sunlight filters through the leaves, and small plants cover the forest floor. The scene has natural colors, detailed fur, gentle shadows, and a peaceful atmosphere. Use cinematic realism and a medium-wide camera shot.
```

**Purpose:** Adds appearance, environment, lighting, textures, mood, and framing.

**What to examine:** Does the fox look more detailed? Are the forest and lighting more coherent? Does the composition match the instructions?

### 3. Motion-Focused Prompt

```text
A realistic red fox walks naturally from left to right along a forest trail. Its four legs move in a coordinated walking cycle, its bushy tail sways gently, and its ears make small natural movements. Leaves and thin branches move slightly in a soft breeze. The camera smoothly tracks the fox at walking speed, keeping the animal in focus. Maintain consistent anatomy, fur color, body proportions, and direction of movement throughout the clip.
```

**Purpose:** Gives the model explicit instructions about subject movement, background motion, and temporal consistency.

**What to examine:** Is the walking cycle natural? Does the fox maintain the same appearance? Does the camera movement remain smooth?

### 4. Final Refined Prompt

```text
Create a short cinematic wildlife video of one realistic red fox walking calmly along a narrow, leaf-covered trail in a dense green forest at sunrise. The fox has natural orange-red fur, a white chest, dark lower legs, pointed ears, and a full bushy tail. Show the fox moving from left to right with a believable four-legged walking cycle; its paws make natural contact with the ground and its tail sways subtly. Golden morning sunlight filters through tall trees, creating soft volumetric rays and gentle shadows. Ferns and small plants line the trail, while a light breeze moves the leaves in the background. Use a smooth low-angle tracking shot, medium-wide framing, realistic wildlife-documentary cinematography, natural colors, detailed textures, and consistent subject anatomy. Keep the fox as the single clear focal subject. Avoid sudden cuts, flickering, duplicated animals, distorted legs, changing fur colors, unnatural motion, and unstable camera movement.
```

**Purpose:** Combines subject identity, environment, action, motion, camera direction, lighting, style, continuity, and constraints into one structured prompt.

**What to examine:** Does the result preserve the fox's appearance and movement? Are the camera, lighting, and background consistent from beginning to end?

## Prompt Structure

A useful video prompt can be organized using this sequence:

| Element | What to describe | Example |
|---|---|---|
| Subject | Main character or object | A red fox |
| Appearance | Shape, color, texture, features | Orange-red fur and bushy tail |
| Setting | Location and background | Dense green forest |
| Action | What happens | Walks along a trail |
| Motion | How the subject moves | Natural four-legged walking |
| Camera | Shot type and movement | Low-angle tracking shot |
| Lighting | Light source and quality | Golden morning sunlight |
| Style | Overall visual treatment | Realistic wildlife documentary |
| Continuity | What must remain consistent | Same fox and fur color |
| Constraints | Unwanted results to avoid | No distorted legs or flicker |

## Comparison: Simple vs. Detailed Prompting

| Evaluation factor | Basic prompt | Detailed/refined prompt |
|---|---|---|
| Subject identification | Names the fox | Describes its appearance and features |
| Environment | Mentions a forest | Describes trees, trail, plants, and atmosphere |
| Motion control | Says the fox is walking | Describes gait, tail movement, and background motion |
| Camera control | Not specified | Specifies framing and tracking movement |
| Lighting | Not specified | Specifies sunrise and filtered sunlight |
| Style | Left to the model | Specifies realistic wildlife cinematography |
| Consistency | Few constraints | Includes continuity instructions |
| Creative control | Broad and flexible | More specific and directed |

**Important:** These are prompt-design expectations, not measured results. Actual output quality depends on the selected model, settings, generation seed, and available controls. Record observations after generating the clips.

## Result Observation Sheet

Use the same model and comparable settings for each version. Record what actually appears in the generated clips.

| Test | Prompt version | What to record |
|---|---|---|
| 1 | Basic | Subject accuracy, scene interpretation, unexpected details |
| 2 | Detailed | Appearance, background, lighting, and composition |
| 3 | Motion-focused | Walking movement, tail motion, and camera tracking |
| 4 | Final refined | Overall consistency, realism, and prompt adherence |

### Comparison Checklist

- [ ] The fox is recognizable and remains the main subject.
- [ ] The forest environment is visually coherent.
- [ ] The fox's walking movement looks natural.
- [ ] The fox maintains consistent appearance throughout the clip.
- [ ] Camera movement is smooth and stable.
- [ ] Lighting and colors match the prompt.
- [ ] No major visual distortions or unwanted objects appear.

## Comparison Report Template

Complete this section after generating the four clips.

| Version | Strengths observed | Issues observed | Improvement for next version |
|---|---|---|---|
| Basic | Record actual strengths | Record actual issues | Add missing visual details |
| Detailed | Record actual strengths | Record actual issues | Improve motion instructions |
| Motion-focused | Record actual strengths | Record actual issues | Improve camera or continuity |
| Final refined | Record actual strengths | Record actual issues | Note any remaining limitations |

### Media Evidence

For a complete practical submission, attach:
- The original reference video used for analysis, if one was provided.
- The generated clip for each prompt version.
- Screenshots showing the prompts entered in the selected tool.
- A short comparison report based on the actual outputs.

No generated video is claimed in this README. Add the real output clips or links after generating and reviewing them.

## Best Practices for Video Prompting

1. Keep the subject and main action clear.
2. Describe one main action at a time.
3. Use specific motion words such as *walks slowly*, *turns its head*, or *camera tracks smoothly*.
4. Describe camera movement separately from subject movement.
5. Maintain consistent subject details across prompt revisions.
6. Avoid contradictory instructions.
7. Change one or two prompt elements at a time when testing improvements.
8. Compare outputs using the same evaluation criteria and similar generation settings.

## Applications

- Film and animation pre-visualization
- Advertising and promotional video creation
- Educational video production
- Wildlife and nature storytelling
- Product demonstrations
- Social media content creation

## Conclusion

This experiment demonstrates that prompt structure plays an important role in text-to-video generation. A basic prompt communicates the central idea, while a detailed prompt gives the model more guidance about appearance, environment, lighting, camera movement, and style. Motion-focused instructions can further improve control over how subjects and scenes behave over time. However, adding more words does not automatically guarantee a better result. Clear, consistent, and relevant instructions—combined with iterative testing—help produce videos that more closely match the intended scene.

---

**Experiment status:** Prompt examples and comparison framework prepared. Generated-video evidence and observations should be added after running the prompts in a video-generation model.
