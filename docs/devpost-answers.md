# Deck the Pixels — Final Written Answers

---------------------------------------------------------------
## PROJECT NAME
No Snow, Just Pitha! A Bangladeshi Winter Ugly Sweater

## ELEVATOR PITCH
Bangladesh gets no snow, but our winter has pitha! An ugly sweater with a robot-run pitha machine, and a holiday card set in a misty Bangladeshi village, made with Nano Banana in Photoshop.

---------------------------------------------------------------
## ABOUT THE PROJECT (Markdown)

## Inspiration
In Bangladesh, winter never brings snow. It brings **pitha**.

When fog settles over the villages, families gather around clay stoves to steam *bhapa pitha*: soft rice-flour cakes filled with date-palm jaggery and coconut. Date-palm sap drips into clay pots before sunrise, mustard fields turn gold, migratory birds arrive, and hand-stitched **Nakshi Kantha** quilts come out of the trunks.

That is our holiday season. So instead of snowflakes and reindeer, I stitched the winter I love onto a holiday sweater, with all the playful excess the tradition calls for, and added a twist from my own world of AI and code. The sweater may be "ugly" by design, but the culture on it is woven with love, respect and pride.

**No snow. Just pitha!**

## What it does
**The sweater: a robot-run pitha factory.** Tiny robots operate a knitted machine. Rice flour, date-palm jaggery and coconut go into the hopper, and steaming bhapa pitha tumble out into a woven basket. Around it are Nakshi Kantha running-stitch borders, rickshaw-art patches, knitted pitha and folk motifs on the sleeves, and a generous excess of mismatched pom-poms and jingle bells. It is loud, crowded and playfully over the top, as an ugly sweater should be, but every motif is a tribute to home.

**Me: the proud pitha host.** A storybook-style version of myself, created from my own photo, wearing the sweater and holding out a plate of fresh pitha.

**The card: a Bangladeshi winter morning.** I stand in the center of a misty village with a golden mustard field, a thatched hut strung with holiday lights, a lily pond with a wooden boat and migratory ducks, a flock of birds in the sky, a Nakshi Kantha quilt drying on a line, a woman frying pitha at a clay stove, and a painted rickshaw rolling down the road. Above it all, the title "No Snow, Just Pitha!" is embroidered in Nakshi Kantha stitches on cream fabric patches, and the whole card is framed in a red-and-green kantha border.
*"Warm Wishes from Bangladesh."*

## How I built it
Everything was made in **Adobe Photoshop on the web** with **Nano Banana (Gemini 3.1 / Nano Banana 2)** through AI Markup, inside one organized PSD where every generation is a named layer. On the free tier I had five generations a day, so I judged every result against a checklist before spending the next one.

1. **Sweater** generated from a blank canvas, then one targeted edit to fix the machine's logic.
2. **Avatar** created from my own photo over four iterations until the likeness was right.
3. **Dressing the avatar**: I placed the sweater as a small reference on the canvas and asked Nano Banana to dress my avatar in that exact design.
4. **Card scene**: Nano Banana built the village around my dressed avatar, standing in the center with a pitha plate.
5. **Kantha title**: I generated the title lettering with Gemini on a separate white layer, isolated it with Remove background and placed it in the sky with numeric Transform, so the finished card was never regenerated.
6. **Finishing**: the migrating birds were copied to their own layer and moved beside the title, and the subline is a live Type layer in kantha green.

## Challenges I ran into
- **Logic matters, even in an ugly sweater.** My first machine fed pitha in and pushed pitha out. I redesigned it so the real ingredients go in. Now the sweater also teaches viewers what pitha is made of.
- **Likeness.** My first cartoon did not look like me because my photo was tiny on the canvas. Enlarging it and describing my real features precisely fixed it.
- **The arms versus the motif.** Crossed arms kept hiding the sweater's machine, and one attempt turned the sweater almost entirely green. Rewriting the prompt to shrink the motif, move it high on the chest and match the reference colors solved both.
- **A title that respects the artwork.** Plain fonts looked flat against the hand-made scene, but regenerating the card to add lettering would have changed it. Generating the embroidered title on its own layer and compositing it kept the card untouched. Remove background also hid parts of the thin subline, so I set that line as live type instead, which guarantees the spelling.
- **Protecting good work.** In one earlier version, an edit fixed the arms but erased the machine. Instead of regenerating, I used a Layer Mask to bring the machine back from the previous layer. That taught me to treat every generation as a layer, not a final answer.

## Accomplishments that I'm proud of
- A cartoon avatar that genuinely looks like me, reached through careful iteration rather than luck.
- A sweater that tells a story and quietly explains Bangladeshi food culture.
- A card where every element (mustard fields, migratory birds, kantha, rickshaw art, pitha) is a real part of a Bangladeshi winter.

## What I learned
- **Specific beats general.** Exact materials, positions, colors and physical features produced far better results than broad descriptions.
- **Show, don't just tell.** Placing references on the canvas kept my identity and the sweater design consistent across generations.
- **Plan before you generate.** With limited generations, diagnosing a result and fixing the prompt beat random retries.

## What's next for No Snow, Just Pitha! A Bangladeshi Winter Ugly Sweater
Printing this card and sending it to friends around the world, so that next winter they'll ask for pitha instead of snow.

---------------------------------------------------------------
## BUILT WITH (tags)
adobe-photoshop, nano-banana, gemini, generative-ai, photoshop-web, ai-markup, digital-illustration

---------------------------------------------------------------
## Explain how your project meets the main technology requirement.

Every image in this project was created in Adobe Photoshop on the web using Nano Banana.

Nano Banana (Gemini 3.1 / Nano Banana 2), selected as the model in Photoshop's AI Markup: I used it to generate the knitted sweater from a blank canvas, edit the sweater's central machine, transform my own photo into a recognizable cartoon avatar, dress the avatar in my sweater using an on-canvas reference image, and generate the full Bangladeshi village card scene around my avatar, and generate the Nakshi Kantha-embroidered title lettering on a separate layer.

Adobe Photoshop on the web: the workspace that holds the whole piece. Every generation is kept as a named layer in one PSD. I used Transform to scale my photo, the sweater reference and the dressed avatar; Layer Masks to merge parts of different generations; Remove background to isolate the AI-generated kantha title; Marquee selection to move the birds onto their own layer; and the Type tool for the greeting text.

---------------------------------------------------------------
## Walk us through your sweater design (≈250 words)

I wanted an ugly sweater that celebrates a Bangladeshi winter, where there is no snow, only warm pitha.

I started from a blank canvas in Photoshop and prompted Nano Banana for a studio-style flat-lay, so the garment would read clearly on its own:

"A front-view flat-lay ugly holiday sweater, shown like a studio product image on a plain neutral background. Chunky knitted wool, clearly visible knit stitches, ribbed collar, cuffs and hem, full sleeves visible... Center chest: one large funny focal motif, a pitha-powered machine with tiny playful robot helpers... Nakshi Kantha-inspired embroidered running-stitch borders... pom-poms, little bells and colorful rickshaw-art inspired accents... No people, no text, no brand logos."

Describing materials precisely made it look knitted rather than printed, one dominant motif made the joke readable at a glance, and naming specific Bangladeshi folk art made the culture authentic. I scored the result on garment shape, knit texture, clarity, cultural identity and ugliness, and kept it.

Then I spotted a logic flaw: pitha went into the machine and pitha came out. I edited only the machine:

"Edit only the contents of the central machine... The hopper must contain the ingredients, not pitha: a small sack of white rice flour, a small brown clay pot of date-palm jaggery and a halved coconut... The white bhapa pitha come out of the machine's front opening and fall into the woven basket below."

Everything else stayed intact. I also tested a cleaner version with a smaller motif, but rejected it because it lost the playful, over-the-top spirit of an ugly sweater.

---------------------------------------------------------------
## Walk us through your holiday card (≈290 words)

Avatar. I placed my own photo in the PSD and asked Nano Banana to turn me into a cartoon while preserving my likeness. It took four iterations: I enlarged the photo with Transform, described my real features ("long narrow oval face, medium-brown South Asian skin tone, short neat black hair, black beard"), asked for "head perfectly vertical and level", and finally a "thin, light mustache exactly like in the photo" and "a young man in his twenties."

Dressing the avatar. I duplicated the final sweater layer, scaled the copy into a small reference in the corner, and prompted: "Dress the man in the knitted ugly holiday sweater shown in the small reference image... Match the reference colors and layout exactly... place a SMALL compact motif... high on the upper chest... Keep his face exactly unchanged." My first attempt hid the machine behind the crossed arms and turned the sweater mostly green, so I rejected it and rewrote the prompt to fix both.

Card scene. Nano Banana built a cozy Bangladeshi village winter morning around my dressed avatar: a mustard field, a thatched hut with string lights, a lily pond, migratory birds, a woman frying pitha at a clay stove, a painted rickshaw and a red-and-green Nakshi Kantha border. No snow, and a clear misty sky at the top for the title. I stand in the center holding a plate of pitha.

Title. Instead of a plain font, I generated the lettering with Gemini on a separate white layer: "chunky rounded letters that look embroidered in Nakshi Kantha running-stitch, deep red and leaf green thread on cream fabric patches... a few mustard-yellow stitched flowers and one tiny steaming pitha cake. Spell every word exactly as written." Remove background isolated the letters, and numeric Transform placed them in the sky above my head, so the finished card was never regenerated. The birds that the title covered were copied to their own layer and moved beside it. The subline "Warm Wishes from Bangladesh" is a live Type layer in Nunito ExtraBold, kantha green to pair with the red title, with a cream offset copy for a stitched highlight.

---------------------------------------------------------------
## What would you use Nano Banana in Photoshop for next?
Illustrated Bangladeshi festival cards and posters for Pohela Boishakh and Eid, plus cartoon avatars and visuals for my AI and coding projects.
