# AI Dance Video Prompts

Copy-paste prompts for turning **one photo into a short dance video** with any image-to-video model (Kling, Wan, Seedance, LTX, Veo and similar). Each prompt is written to keep the person's face and outfit stable, which is the most common problem with AI dance clips.

Maintained by the team behind [Angry Dance](https://angrydance.com/?utm_source=github&utm_medium=referral&utm_campaign=dance_prompts), a browser tool that ships many of these moves as one-tap effects. The prompts work anywhere; you do not need our site to use them.

- [The structure](#the-structure)
- [Meme moves](#meme-moves)
- [Classic dance styles](#classic-dance-styles)
- [Pets and kids](#pets-and-kids)
- [Seasonal](#seasonal)
- [What to avoid](#what-to-avoid)
- [Photo checklist](#photo-checklist)

## The structure

Image-to-video models already see your photo, so spend the words on **motion**, not on describing the person:

```
The person in the photo [move name]: [action 1], [action 2], [action 3], on the beat with [energy].
Keep the exact face, hair, outfit and background unchanged.
Static camera, full body in frame, vertical 9:16.
```

1. **Name concrete body actions.** "Dances" is vague; "steps side to side, rolls the shoulders, claps twice" can be animated.
2. **Ask to keep the face and outfit.** It reduces identity drift.
3. **Lock the camera.** Camera moves plus body moves is where faces melt.
4. **2 or 3 actions per 5 seconds.** More turns into a blur.

## Meme moves

| Move | Prompt |
| --- | --- |
| Angry dance | The person in the photo glares at the camera and does an angry dance: points forward sharply, shrugs, stomps left and right on the beat, keeping a furious face the whole time. Keep the exact face, outfit and background unchanged. Static camera, vertical 9:16. |
| Tsundere stomp | The person crosses their arms, turns their head away with a "hmph", then stomps one foot twice and glances back at the camera, annoyed but cute. Keep face and outfit unchanged. Static camera. |
| Victory shuffle | The person does a small shuffle step side to side, pumps one fist, then points at the camera with a big grin. Keep face and outfit unchanged. Static camera, full body. |
| Office chair spin | The person sitting in the photo spins once in the chair, stops facing the camera and does a seated shoulder dance to the beat. Keep the room unchanged. Static camera. |
| Slow-motion hair flip | The person flips their hair in slow motion, then snaps back to normal speed and dances confidently. Keep face and outfit unchanged. Static camera. |

The angry dance as a ready-made effect: [Angry Dance AI](https://angrydance.com/effects/angry-dance?utm_source=github&utm_medium=referral&utm_campaign=dance_prompts). Step-by-step moves for doing it yourself: [angry dance moves](https://angrydance.com/blog/angry-dance-moves-step-by-step?utm_source=github&utm_medium=referral&utm_campaign=dance_prompts).

## Classic dance styles

| Style | Prompt |
| --- | --- |
| Hip-hop groove | The person bounces on the beat, rocks the shoulders and does a simple two-step with relaxed arms. Keep face and outfit unchanged. Static camera, full body, vertical. |
| Disco point | The person does the classic disco point, up to the right then down to the left, with hips swaying on the beat. Keep everything else unchanged. Static camera. |
| K-pop style poses | The person hits four sharp poses on the beat: arm wave, hip pop, finger heart, final point at the camera. Keep face and outfit unchanged. Static camera. |
| Salsa basic | The person steps forward and back in a salsa basic step with relaxed hip motion and one turn. Keep face and outfit unchanged. Static camera, full body. |
| Robot | The person does the robot dance with stiff, stop-start arm and head movements. Keep face and outfit unchanged. Static camera. |

## Pets and kids

| Subject | Prompt |
| --- | --- |
| Cat hip sway | The cat in the photo stands up on its hind legs and sways its hips to a funky beat, waving its front paws and flicking its tail, with a grumpy unbothered face. Keep the exact cat, fur pattern and room unchanged. Natural feline anatomy, static camera. |
| Dog happy dance | The dog in the photo stands on its hind legs and bounces happily left and right, front paws waving, tongue out. Keep the exact dog, fur and background unchanged. Natural dog anatomy, static camera. |
| Baby bounce | The baby in the photo bounces on the spot, claps and giggles. Keep the face and clothes unchanged. Gentle motion, static camera. |

Generic models often bend cat legs like a human's or turn the cat into a different breed. "Natural feline anatomy" and "keep the exact fur pattern" help. More on that: [angry cat dance meme guide](https://angrydance.com/blog/angry-cat-dance-meme-ai-guide?utm_source=github&utm_medium=referral&utm_campaign=dance_prompts).

## Seasonal

| Theme | Prompt |
| --- | --- |
| Christmas sway | The person sways side to side in a festive mood, snaps fingers on the beat and throws a handful of snow toward the camera. Keep face and outfit unchanged. Static camera. |
| New Year countdown | The person counts down on their fingers from three, then jumps and celebrates with both arms up. Keep face and outfit unchanged. Static camera. |

## What to avoid

- **Too many moves** for the clip length.
- **Orbiting or zooming cameras** during a full routine.
- **Naming a real choreography or a celebrity.** Models rarely know routines step by step, and copying protected choreography or someone's likeness can cause problems. Describe the moves instead.
- **Photos of people who did not agree.** Use your own photos or photos with permission, and do not present AI clips as real footage.

## Photo checklist

- One subject, front-facing, head to at least the hips visible (full body is best for stomps and steps).
- Even front light, face not covered by hair, hands or sunglasses.
- Plain background with clear separation from the body.
- Some space above the head so the model does not crop on jumps.

## Turning a clip into a GIF

GIFs have no sound and get large fast. Trim to the best 2 to 3 seconds, use 10 to 12 fps and 320 to 480 px width. A free in-browser converter: [Video to GIF](https://angrydance.com/tools/video-to-gif-converter?utm_source=github&utm_medium=referral&utm_campaign=dance_prompts).

## Contributing

Pull requests with new prompts are welcome. Please test a prompt on at least one model before adding it, keep the structure above, and do not add prompts that copy a real person's likeness.

## License

[CC BY 4.0](LICENSE). Use the prompts anywhere, including commercially; a link back is appreciated.
