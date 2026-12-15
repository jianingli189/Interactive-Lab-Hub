# Recipe in Motion

### A cooking companion that moves with you

**Cornell Tech · Developing & Designing Interactive Devices · Fall 2026**

Jianing Li (`jl4837`) · Aurora Jiaxin Shen (`js3996`) · Tzu-Yao Chang (`tc845`)

A bowl of batter, flour on your gloves, and a recipe waiting for your next tap. **Recipe in Motion** asks whether the cook can keep going without reaching for the screen. Our prototype combines a sensor-equipped chef's hat and gloves, a utensil station, and an illustrated recipe for a scallion egg pancake. Head gestures control progress; hand movements bring the illustrations to life; the station acknowledges tools being picked up and returned.

![Recipe in Motion at the final showcase](assets/product/final-setup.jpg)
*The assembled station: wearable sensors on the left, ingredients and pan in the middle, and the utensil station and recipe screen on the right.*

**[Watch the 45-second showcase video](https://drive.google.com/file/d/1g60sNzt-y7SpzYdWzCEP49GR8kQY58Lc/view)** · [Archived video](assets/video/showcase-demo.mov) · [System setup](docs/RUNNING.md) · [Wiring](docs/HARDWARE.md) · [Code and recognition](docs/RECOGNITION.md)

## The experience: one pancake, at your own pace

We designed for someone who wants to cook but still needs the recipe to spell out the small things: how much flour, which utensil, what to look for in the batter, and what comes next. A video moves on unless the viewer stops it. Our recipe waits for the cook.

The interface uses a warm background, hand-drawn food illustrations, short instructions, and optional spoken guidance. Each screen focuses on one action. A completed action earns a checkmark and sound cue, but the next action waits for a separate command.

| Start with a clear invitation | Gather ingredients before cooking |
|---|---|
| ![Welcome screen](assets/screenshots/welcome.jpg) | ![Ingredient preparation screen](assets/screenshots/ingredients.jpg) |

### 1. Know what to pick up

A cooking step begins by highlighting its tool. Picking it up clears the check-in; putting it back closes the loop. Pickup and return belong inside the cooking step rather than becoming two more steps to navigate.

| At the station | On the screen |
|---|---|
| ![Utensils arranged over the proximity-sensor station](assets/product/utensil-station.jpg) | ![Knife pickup prompt beside the illustration](assets/screenshots/tool-pickup.jpg) |

The software maps five fixed stations to the knife, chopsticks, spatula, salt grinder, and pepper grinder. The sensors detect whether something is at a station; they do not identify arbitrary objects. The showcase layout also includes scissors and an oil spray bottle, visible in the photograph. These props do not add new recognition classes.

### 2. Cook with your hands; direct the recipe with your head

| Gesture | Meaning |
|---|---|
| Forward nod | Complete the current action |
| Right nod | Advance once the action and required tool return are complete |
| Left nod | Undo completion or return to the previous action |

Hand sensing is a separate channel: cutting, stirring, twisting, and flipping produce movement feedback. The user still judges whether the food is ready. Adding flour or oil needs confirmation, not an invented sensor measurement.

| Adding an ingredient at the showcase | A specific, measurable instruction |
|---|---|
| ![Adding flour while wearing the hand sensors](assets/user-tests/adding-flour.jpg) | ![Three level spoonfuls of flour instruction](assets/screenshots/flour.jpg) |

| Testing the hand-to-screen connection | The stirring feedback scene |
|---|---|
| ![Development test with hand sensors beside the stirring scene](assets/process/IMG_6478.jpg) | ![Stirring interface with manual preview active](assets/screenshots/stirring.jpg) |

*Interface screenshots were captured from the archived application using manual controls, with sensors disconnected. They illustrate the interface states, not additional hardware-test results. The development photograph shows an earlier interface revision.*

### 3. Finish, return, remember

![Completed action and tool-return prompt](assets/screenshots/tool-return.jpg)
*Completion and return feedback stay beside the cooking scene, where the user is already looking.*

The recipe moves through eight stages: scallion preparation; egg, water and flour; seasoning; stirring; folding in scallion; preparing the pan; cooking and flipping; finishing and plating. The [recipe configuration](src/config/recipeConfig.ts) contains the quantities and smaller actions. Oil is added before heating; time estimates are guidance, not food-doneness detection.

At the end, **Recipe Memory** turns the session into a visual record of its timeline, pauses, confirmations, and movement-feedback time. The record stays in the browser. It is a playful way to revisit the experience, not a score for cooking skill or a measurement of ingredient quantities.

## How the idea developed

We began with a broader question: how could wearable sensors distinguish deliberate commands from the movements people already make? Cooking, exercise, and other hands-occupied activities were possibilities. Instructor feedback pushed us toward a concrete scene: choose a dish, specify the actions, and make the classroom demonstration tangible.

A scallion egg pancake gave us several contrasting movements within a familiar task. We moved from controlling tutorial playback to designing an entire interaction: choose a tool, perform an action, receive feedback, confirm, and continue. We standardized stirring on chopsticks and kept one recipe so that we could develop the physical setup and interface together.

### Building the wearable system

| Raw sensing and wiring | Trying the wearable form |
|---|---|
| ![Sensor readings and early wiring on the workbench](assets/process/IMG_6034.jpg) | ![Fitting gloves, hat and sensor wiring](assets/process/IMG_6240.jpg) |

The early wiring photograph records an experimental cable arrangement, including foil that was later removed. Long extensions and loose connections caused resets and missing readings. A deformed multiplexer connector and a high-resistance power extension were identified during debugging. These findings changed both the assembly and our software: missing data needed an explicit fault state, not a zero that could be mistaken for a stationary hand.

### Changes that shaped the final interaction

| What we encountered | What we changed | What we learned |
|---|---|---|
| A broad gesture toolkit had no clear everyday task | Focused on one complete recipe | A concrete sequence made the usefulness of each input easier to judge |
| Completion and navigation could be confused | Separate forward-confirm, right-next, and left-undo | A reversible interaction needs distinct commands |
| Tool prompts were too far from the cooking illustration | Moved check-ins beside the scene | Feedback belongs near the current focus of attention |
| Sensor faults interrupted the interaction | Added validity checks, window clearing, recovery attempts, and visible manual controls | A recoverable prototype must distinguish sensed actions from assisted ones |
| A failed channel switch could leave the bus locked | Added lock cleanup and timeout handling | Recovery must include the shared bus, not only individual sensors |
| Long retry delays made recovery feel unresponsive | Shortened backoff and required valid samples before resuming | Faster retries help transient faults, but cannot fix a persistent connection problem |
| Browser speech sounded mechanical | Integrated Sarah voice recordings with text matching | Audio is part of the experience, not just an accessibility toggle |

### Original concept work

The team's original sketches and handwritten notes remain to be added to [the original-ideas archive](assets/original-ideas/README.md), with authors and dates. This course component requires independent student work. The system diagrams below document the implemented design and are not substitutes for those initial sketches.

## Testing with people

The showcase brought the prototype out of the workbench setting and into a busy room with visitors, real ingredients, and an actual pan. The photographs and video document people wearing and using the system; the team also assisted at the station.

![Visitors and team members with finished pancakes](assets/user-tests/IMG_8935.jpg)
*The outcome was something people could share and eat, as well as an interactive interface.*

### What users told us

These are paraphrases of feedback collected by the team, not verbatim quotations or survey scores. The available record does not specify a participant count or a formal rating scale.

| Feedback | Our interpretation | Next design decision |
|---|---|---|
| Repeated nodding became tiring | Hands-free interaction still has a physical cost | Reduce required commands and test smaller gestures rather than simply making every threshold more sensitive |
| Add lights beside the tools: red for pickup, green for return | Users want guidance at the place where they act | Adopt station lighting as a future iteration, paired with labels or symbols so color is not the only cue |
| The page felt cute, novel, and enjoyable; the final visualization was memorable | Visual character and a satisfying ending contributed to the experience | Preserve the illustrated style and session memory while simplifying navigation |

**The nodding tradeoff matters.** Increasing sensitivity could let users make smaller movements, but could also turn ordinary glances into commands. Combining small actions would reduce nods, but might remove the detail a novice needs. Our next test should compare detailed and grouped guidance, recording both unintended commands and perceived effort. We have not yet evaluated that change.

### What we noticed at the exhibition

Jianing's observation was that the physical cooking route deserved as much design attention as the screen. Ingredients, tools, and the bowl could be arranged to reduce reaching and backtracking. One possible revision is to snip scallion directly into the mixed batter, rather than prepare and transfer it separately. This is a proposed workflow change, not a new recognized action in the submitted program.

Cooking also becomes easier through repetition. A product that supports a first attempt should not require the same number of confirmations on the tenth. We see two directions for further development:

- **Breadth:** more recipes and a better-validated range of cooking actions.
- **Depth:** adjustable guidance, from explicit beginner instructions to grouped actions for a more practiced cook, while keeping detailed help available.

### Video evidence

**[Play the showcase clip](https://drive.google.com/file/d/1g60sNzt-y7SpzYdWzCEP49GR8kQY58Lc/view)** · [Download the archived original](assets/video/showcase-demo.mov)

| Approximate time | Visible interaction |
|---|---|
| 0–5 s | Wearable-equipped user and the stirring screen; another person points toward the work area |
| 10–15 s | Scallion is added to the bowl with assistance; the screen shows the scallion step |
| 20–35 s | Hands, bowl, pan, and screen remain visible during the interaction; assistance continues |
| 40–45 s | Close-up of completion feedback and the transition toward preparing the pan |

This is a short, facilitated showcase excerpt, not an end-to-end recipe or a controlled accuracy trial. The footage does not establish which software recognition mode was active. [Media sources and captions](assets/README.md) link the wider archive.

### Technical tests and remaining limits

The [November 21 mixed-action trace](tests/2026-11-21-mixed-actions.md) records four head commands matching the developer's intended sequence, one flip candidate, and a cutting interval. It also exposes a useful failure: continuous stirring produced four false twist-stroke candidates and one paired cycle. Context filtering protects a recipe step from irrelevant events; it does not make the underlying classifier more accurate.

That short run reported a 25.01 Hz loop and no sensor-read failures. Later integration runs did experience intermittent hand-sensor faults. Software tests cover recovery scheduling, mux locking, message handling, and recipe transitions, but do not establish long-term hardware reliability or recognition accuracy across users. A future controlled study needs labeled video, manual-intervention records, and separate counts for valid and invalid sensing intervals.

## System and technical development

![Two-Pi system architecture](assets/diagrams/system-architecture.png)

The wearable Pi reads four sensor channels sequentially at a target of 25 Hz. A second Pi reads utensil proximity sensors and publishes through the course MQTT broker. The bridge on the wearable Pi combines both event streams and sends them to the laptop browser through an SSH-forwarded connection. The webpage keeps its recipe state separate from the raw sensor events.

![Sensor wiring and channel assignments](assets/diagrams/sensor-wiring.png)

The action-specific implementation uses interpretable rules: signed angular velocity for head directions, and windowed motion energy, acceleration variation, axis distribution, and periodicity for hand actions. Flip and twist events also have their own segmentation. The forehead sensor provides the head-direction decision; the temple accelerometer is read and monitored. See [recognition details](docs/RECOGNITION.md) and [the signal pipeline](assets/diagrams/interaction-pipeline.png).

The default program is `motion_live.py`. A separate historical exhibition mode, `motion_demo.py`, interprets general movement through recipe/tool context and allows single-hand fallback. These modes have different capabilities and are documented separately. Manual controls keep the interaction accessible when sensing fails; neither manual input nor general movement is treated as evidence of action-classification accuracy.

### Reproduction and code archive


| Purpose | Source |
|---|---|
| Action-specific classifier | [motion_live.py](motion_live.py) |
| Hardware initialization / guided capture | [motion_capture.py](motion_capture.py) |
| Fault recovery / mux lock handling | [sensor_recovery.py](sensor_recovery.py), [safe_mux.py](safe_mux.py) |
| Bridge and MQTT normalization | [sensor_bridge.py](bridge/sensor_bridge.py), [utensil_mqtt.py](bridge/utensil_mqtt.py) |
| Teammate utensil publisher | [pi-utensils](pi-utensils/) |
| Recipe, amounts, text, action/tool mapping | [recipeConfig.ts](src/config/recipeConfig.ts) |
| State transitions / manual overrides | [recipeState.ts](src/state/recipeState.ts), [UtensilPanel.tsx](src/sensors/UtensilPanel.tsx) |
| Message validation / action routing | [protocol.ts](src/sensors/protocol.ts), [sensorAdapter.ts](src/sensors/sensorAdapter.ts) |
| Visual patterns and motion scenes | [illustrations](src/illustrations/), [components](src/components/), [styles.css](src/styles.css) |
| Voice assets and playback | [public/voice](public/voice/), [useVoiceGuidance.ts](src/voice/useVoiceGuidance.ts) |
| Session record | [recipeMemory.ts](src/memory/recipeMemory.ts) |
| Dependencies | [requirements.txt](requirements.txt), [bridge requirements](bridge/requirements.txt), [utensil requirements](pi-utensils/requirements.txt), [package-lock.json](package-lock.json) |
| Tests / historical events | [tests](tests/), [examples](examples/), [bridge fixtures](bridge/fixtures/) |

**To recreate the system:** follow [HARDWARE.md](docs/HARDWARE.md), then [RUNNING.md](docs/RUNNING.md). The latter includes first-time installation, deployment to both Pis, all four terminal commands, MQTT credentials supplied at runtime, browser URL, diagnostics, and safe shutdown. Do not run two motion readers against the same bus. No password is committed.


## Updated project plan

**Big idea:** give a novice cook an illustrated, touch-free guide that responds to deliberate commands, cooking movement, and utensil context. **Scope:** one recipe, four wearable sensors, five utensil stations, two Pis, and a laptop.

| Period | Milestone |
|---|---|
| November 11 | Initial direction planned |
| Week of November 16 | Sensor comparison, placement and wiring experiments |
| November 21 | Archived head and hand event tests |
| November 22–23 | Pi-to-web and utensil integration; feedback and fault handling iterations |
| November 30 | Consolidated system startup workflow |
| December 7 | Recorded voice integration |
| Final showcase | Human interaction, cooking, photographs and video; exact event date not recorded here |
| December 15 | Consolidated showcase media and qualitative feedback in this report |

### Parts and materials


| Quantity | Component | Role / status |
|---:|---|---|
| 2 | Raspberry Pis with separate appropriate power supplies and storage | Wearable acquisition and utensil acquisition; motion Pi identified as Pi 5 Model B |
| 2 | TCA9548A-compatible eight-channel I²C multiplexers | Isolate same-address sensors on each Pi |
| 2 | LSM6DS3-family accelerometer/gyroscope breakouts | Left hand and forehead; current logged identity `0x6A` selects the TR-C driver |
| 1 | BNO055 breakout | Right hand, accelerometer and gyroscope data in IMUPLUS mode |
| 1 | MSA311 breakout | Right temple, acceleration only |
| 4 | APDS9960 proximity breakouts | Chopsticks, knife, spatula, and salt stations |
| 1 | VCNL4040 proximity breakout | Pepper station |
| 1 | Laptop, browser, and network access | Recipe screen, development server, SSH forwarding |
| As needed | Qwiic/STEMMA QT cables, Pi adapters, insulated connections, mounting materials | See assembly photographs and the wiring reference |
| 1 set | Pan, spatula, chopsticks, knife, board, bowl, measuring spoon, salt/pepper grinders | Physical recipe props; spoon is not proximity-instrumented |
| Per session | Scallion, egg, water, flour, salt, optional pepper, oil | Pre-portioned ingredients; quantities are in `recipeConfig.ts` |

Flex sensors, ADCs, NFC tool tags, and general-purpose activity recognition were considered but are **not required by the archived final implementation**. We do not include them in the final wiring diagram or claim that they were deployed.


### Fall-back plan

Completion, navigation, tool check-in, and movement preview have visible manual controls. These allow a facilitated session to continue when a sensor fails. Faults trigger per-device recovery attempts; invalid samples are excluded from recognition. Persistent faults still require hardware attention. The report distinguishes the default classifier, the historical context-based mode, and manual operation.

## Reflection

The most useful distinction in this project was between **asking to move on**, **seeing an action happen**, and **deciding that the food is ready**. Head commands, motion sensing, and the cook's judgment have different roles. Keeping those roles separate gave us a clearer interaction and a way to recover from mistakes.

The exhibition added another lesson: interaction effort accumulates. A nod can feel effortless once and tiring when repeated throughout a recipe. Our next prototype should spend less of the cook's attention on operating the guide. Local utensil lights, a better station layout, and guidance that becomes less detailed with experience are promising ways to do that. They remain design directions to test, rather than completed features.

## Team and acknowledgements

| Member | Contribution |
|---|---|
| Jianing Li | Head-sensor investigation; wearable acquisition and debugging; action-event integration; Pi-to-web operation; individual project archive |
| Aurora Jiaxin Shen | Hand-sensor testing; recipe webpage; visual and audio interaction |
| Tzu-Yao Chang | Hand-sensor testing; utensil proximity sensing and MQTT publisher |
| All three | Wearable form and placement, recipe interaction design, and system integration |

![The project team at the showcase](assets/user-tests/team2.jpg)

The project builds on the course's sensing and distributed-interaction labs, Adafruit libraries, and the Qwiic/STEMMA QT ecosystem. [Aurora's report and web contribution](https://github.com/aurorajxshen/Interactive-Lab-Hub/tree/Fall2026/Final%20Project) and [Tzu-Yao's sensing code](https://github.com/ctyaaaaao/Interactive-Lab-Hub/tree/Fall2026/final_project/sensors) are credited in the archive. Voice recordings use ElevenLabs Sarah. ChatGPT/Codex assisted with implementation, debugging, documentation editing, and technical diagrams; the initial concept work is reserved for the students' own materials.

*Individual submission: Jianing Li. Updated December 15, 2026.*
