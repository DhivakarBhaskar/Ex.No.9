# Ex.No.9 – Exploration of Prompting Techniques for AI Video Generation

**Experiment date:** 02-12-2026  
**Selected scenario:** Cyberpunk City Street at Night

## Aim
To explore different prompting techniques for AI video generation and understand how simple, detailed, motion-focused, and structured prompts can affect video quality, coherence, movement, and visual style.

## Learning objectives
- Compare simple and detailed prompt structures.
- Describe scene content as well as subject, environment, and camera movement.
- Examine temporal consistency and visual style.
- Improve a prompt through controlled iteration.

## Tools and references
Use one text-to-video or image-to-video model available to you, such as OpenAI Sora or Runway. Record the exact model and version actually used.

**Important correction:** DALL·E is an image-generation model, not a text-to-video model. Stable Diffusion is primarily an image-generation model; video generation requires a compatible video workflow or extension.

- [OpenAI – Sora prompting guide](https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide)
- [Runway – Text-to-video prompting guide](https://help.runwayml.com/hc/en-us/articles/42460036199443-Text-to-Video-Prompting-Guide)
- [Runway – Image-to-video prompting guide](https://help.runwayml.com/hc/en-us/articles/48324313115155-Image-to-Video-Prompting-Guide)

## Selected scenario: City street at night
A futuristic city street after rainfall, with wet reflective roads, neon shop signs, tall buildings, pedestrians, and moving vehicles.

| Element | Intended visual description |
|---|---|
| Setting | Futuristic city street at night |
| Weather | Recent rain; light rain may continue |
| Colors | Cyan, magenta, violet, dark blue |
| Road | Wet asphalt with neon reflections |
| Buildings | Tall buildings with illuminated signs |
| People | Pedestrians with umbrellas |
| Vehicles | Traffic moving through the street |
| Lighting | Neon signs, reflections, atmospheric haze |
| Style | Cinematic cyberpunk science fiction |

## Prompt experiments

### 1. Simple prompt
**Technique:** Short, general description.

```text
A futuristic city street at night after rain, with neon lights and people walking.
```

**Tests:** How the model interprets a scene when it has substantial creative freedom.

### 2. Detailed descriptive prompt
**Technique:** Add objects, colors, lighting, textures, environment, and style.

```text
A cinematic cyberpunk city street at night after heavy rain. Tall buildings with glowing cyan, magenta, and violet signs line both sides of the road. The wet black asphalt reflects the neon lights. Pedestrians walk along crowded sidewalks under umbrellas while cars pass through the street. Atmospheric mist softens the distant buildings. High-contrast cinematic lighting, realistic textures, and a dark science-fiction mood.
```

**Tests:** Whether more visual detail improves scene specificity, color control, and style consistency.

### 3. Motion-focused prompt
**Technique:** Describe what moves, how it moves, and how the camera behaves.

```text
A continuous cinematic street-level tracking shot moves slowly forward along a rain-wet cyberpunk city street at night. Pedestrians walk naturally under umbrellas, cars drive past from left to right, and rainwater ripples in shallow road puddles. Neon signs flicker gently and their cyan, magenta, and violet reflections shimmer across the wet asphalt. Keep the camera movement smooth and the scene continuous.
```

**Tests:** Whether explicit subject, environmental, and camera motion produce more coherent movement.

### 4. Structured cinematic prompt
**Technique:** Organize instructions into camera, subject action, environment, lighting, and style.

```text
CAMERA: One continuous, slow forward tracking shot at street level; wide cinematic framing.

SUBJECT ACTION: Pedestrians walk along the sidewalks holding umbrellas. Cars move steadily through the road without sudden changes in direction.

ENVIRONMENT: A dense futuristic city street at night, with tall buildings, shopfronts, and illuminated holographic advertisements. Rain falls lightly and puddles cover the asphalt.

LIGHTING AND COLOR: Cyan, magenta, and violet neon signs create reflections on the wet road. Dark blue shadows and soft atmospheric haze add depth.

STYLE AND CONTINUITY: Realistic cyberpunk science-fiction film aesthetic. Maintain consistent building shapes, road layout, lighting, and pedestrian appearance throughout the shot. Smooth natural motion; no abrupt scene changes.
```

**Tests:** Whether an organized prompt makes the result easier to control and evaluate.

## Prompting techniques at a glance

| Technique | What changes | Main evaluation focus |
|---|---|---|
| Simple | Main subject and setting only | Scene interpretation |
| Detailed | Colors, objects, lighting, textures, style | Visual specificity |
| Motion-focused | Subject, environment, and camera movement | Motion coherence |
| Structured | Camera, action, setting, lighting, continuity | Control and consistency |
| Iterative | One targeted change after reviewing an output | Improvement between trials |

## External reference footage
The following is an externally sourced cyberpunk-style video reference. It is **not** a video generated by the four prompts in this experiment and must not be submitted as four separate prompt outputs.

- [Neon city street at night reflecting in wet pavement – Vecteezy](https://www.vecteezy.com/video/74599159-neon-city-street-at-night-reflecting-in-wet-pavement-after-rain-with-glowing-signs-and-streetlights-creating-a-cyberpunk-atmosphere) — listed as AI-generated; free download with attribution required. Check the current license and attribution instructions on the source page before reuse.

Other reference material already present in the repository:
- [Original reference video](https://github.com/user-attachments/assets/a87b9cab-0345-4d29-a77b-3ab7973172bf)
- [Previously linked generated video](https://github.com/user-attachments/assets/c03f7b75-14c7-4ac3-9ddb-b88575fbd681)

The existing generated-video link has not been verified as the output of any particular prompt trial.

## Procedure
1. Choose one video-generation model and one mode: text-to-video or image-to-video. Do not mix modes in the same comparison.
2. Keep duration, aspect ratio, resolution, and seed consistent where possible.
3. Generate and save a separate video for each of the four prompts.
4. Watch every clip from beginning to end.
5. Check whether people, vehicles, rain, lighting, and background remain coherent.
6. Identify one weakness and change only the relevant prompt instruction for the next iteration.
7. Record actual observations and output links in the project report or lab record.

## Comparison criteria
Use the same criteria for every clip. Do not assign scores until you have watched the actual outputs.

| Criterion | What to inspect |
|---|---|
| Visual quality | Sharpness, detail, lighting, textures, visible artifacts |
| Prompt relevance | Whether requested objects and setting appear |
| Motion coherence | Whether people, vehicles, rain, and camera move naturally |
| Temporal consistency | Whether objects and scene details remain stable across frames |
| Style consistency | Whether the cyberpunk look and palette remain consistent |
| Overall result | How closely the clip matches the intended scene |

## Conclusion
Simple prompts give a video model more creative freedom, while detailed prompts provide more visual direction. Motion-focused prompts describe subject, environmental, and camera movement. Structured prompts organize those instructions for easier refinement. The best prompt is not necessarily the longest; clear, achievable instructions and controlled iteration matter. Base the final conclusion on the videos actually generated and the observations recorded.

## Submission checklist
- [x] Aim and learning objectives
- [x] One consistent scenario
- [x] Simple, detailed, motion-focused, and structured prompts
- [x] External reference footage clearly labelled as reference
- [ ] Generate and save an output for each prompt technique
- [ ] Record exact model/version and settings
- [ ] Complete evaluation with real observations
- [ ] Write final findings based on the actual outputs
