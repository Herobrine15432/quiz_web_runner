# quiz_web_runner

`quiz_web_runner` is a small, static, browser-based quiz and flashcard runner.

It loads quiz content from a JSON file and provides a simple local interface for reviewing structured question sets. The repository currently includes example material related to neuroanatomy, especially classical lesion-localization questions and neuroanatomical reasoning.

This is not intended to be a large project, a production learning platform, or a validated educational resource. It is simply a lightweight utility that may be useful for quick personal revision.

## AI-generated notice

This project was created with the assistance of AI.

Both the interface and some of the example quiz content may contain mistakes, imprecisions, awkward wording, or incomplete explanations. The included neuroanatomy material should be treated as example study content only and should always be checked against reliable textbooks, course material, or instructor-provided resources.

The tool is not intended for clinical, diagnostic, or therapeutic use.

## What it does

The runner provides:

- multiple-choice quiz mode;
- flashcard mode;
- topic filtering;
- text search;
- tag-based organization;
- local progress storage through the browser;
- manual JSON loading from the interface.

The current example JSON files contain neuroanatomy-related questions, including:

- classical lesion localization;
- vascular territory reasoning;
- brainstem syndromic anatomy;
- cortical functional localization;
- sensory and motor pathway localization;
- selected general neuroanatomy review items.

These files are examples of how the runner can be populated. The tool itself is not specific to neuroanatomy.

## Repository structure

A typical repository layout may look like this:

```text
quiz_web_runner/
├── quiz_runner.html
├── neuroquiz_config.json
├── neuroquiz_lesioni_classiche.json
└── README.md
```

### `quiz_runner.html`

Main static HTML file.

It contains the interface, styling, and JavaScript logic. No build step, package manager, backend, or database is required.

### JSON files

JSON files contain the actual quiz and flashcard content.

The runner can load a default JSON configuration file or a manually selected JSON file through the file picker in the interface.

## How to run

Open `quiz_runner.html` directly in a web browser.

No installation is required.

```text
quiz_runner.html
```

Depending on the browser and local security settings, automatic loading of a local JSON file may be restricted. If that happens, use the built-in JSON upload area in the interface and manually select the desired `.json` file.

## Progress storage

Progress is stored locally in the browser using `localStorage`, when enabled in the JSON configuration.

This means:

- progress can remain available after closing and reopening the page;
- progress is not written back into the JSON file;
- progress is specific to the browser and local file origin;
- progress may be lost if browser data are cleared;
- progress is not synchronized across devices.

## JSON format

A quiz dataset is a JSON object with three main parts:

```json
{
  "app": {},
  "topics": [],
  "items": []
}
```

## `app`

The `app` object defines general configuration for the runner.

Example:

```json
{
  "app": {
    "title": "Example Quiz Runner",
    "subtitle": "Flashcards and multiple-choice questions",
    "exam": "Example subject",
    "version": "1.0.0",
    "accentColor": "#6d5dfc",
    "passThreshold": 75,
    "shuffleOnStart": true,
    "persistProgress": true
  }
}
```

Recommended fields:

| Field | Type | Description |
|---|---:|---|
| `title` | string | Title shown in the interface. |
| `subtitle` | string | Short description shown below the title. |
| `exam` | string | Optional subject or exam name. |
| `version` | string | Dataset version. |
| `accentColor` | string | Main interface color, usually a hex color. |
| `passThreshold` | number | Informational pass threshold percentage. |
| `shuffleOnStart` | boolean | Whether items should be shuffled at startup. |
| `persistProgress` | boolean | Whether local browser progress should be saved. |

## `topics`

The `topics` array defines categories used for filtering.

Example:

```json
{
  "topics": [
    {
      "id": "brainstem",
      "name": "Brainstem",
      "description": "Questions about medulla, pons, midbrain, and cranial nerve nuclei."
    },
    {
      "id": "visual_pathways",
      "name": "Visual pathways",
      "description": "Questions about optic nerve, chiasm, optic tract, radiations, and visual cortex."
    }
  ]
}
```

Each topic should have:

| Field | Type | Required | Description |
|---|---:|---:|---|
| `id` | string | yes | Stable identifier used by quiz items. |
| `name` | string | yes | Human-readable topic name. |
| `description` | string | no | Short explanation of the topic. |

Topic IDs should be short, lowercase, and stable. For example:

```text
brainstem
internal_capsule
vascular_syndromes
visual_pathways
```

## `items`

The `items` array contains the actual flashcards and multiple-choice questions.

Each item must include:

| Field | Type | Required | Description |
|---|---:|---:|---|
| `id` | string | yes | Unique item identifier. |
| `type` | string | yes | Either `flashcard` or `multiple`. |
| `topicId` | string | yes | Must match one of the topic IDs. |
| `difficulty` | string | no | Suggested values: `base`, `intermediate`, `advanced`. |
| `tags` | array | no | List of searchable tags. |
| `question` | string | yes | Question shown to the user. |
| `answer` | string | yes | Correct answer or flashcard back text. |
| `explanation` | string | no | Explanation shown after answering or flipping. |

## Multiple-choice item

Use `type: "multiple"` for a multiple-choice question.

Example:

```json
{
  "id": "lesion_001",
  "type": "multiple",
  "topicId": "brainstem",
  "difficulty": "base",
  "tags": ["medulla", "hypoglossal", "corticospinal"],
  "question": "A patient has left tongue deviation, right hemiparesis, and loss of right discriminative touch. Where is the lesion?",
  "options": [
    "Left medial medulla",
    "Right lateral pons",
    "Left dorsal midbrain",
    "Right thalamus"
  ],
  "correctIndex": 0,
  "answer": "Left medial medulla",
  "explanation": "The lesion involves the left hypoglossal fibers, left pyramid, and left medial lemniscus. Hypoglossal findings are ipsilateral; corticospinal and medial lemniscus findings are contralateral."
}
```

Important rule:

```text
correctIndex is zero-based.
```

So in this example:

```text
0 = first option
1 = second option
2 = third option
3 = fourth option
```

## Flashcard item

Use `type: "flashcard"` for a flashcard.

Example:

```json
{
  "id": "flashcard_001",
  "type": "flashcard",
  "topicId": "internal_capsule",
  "difficulty": "base",
  "tags": ["internal capsule", "posterior limb", "motor pathway"],
  "question": "What is the main functional relevance of the posterior limb of the internal capsule?",
  "answer": "It contains compact corticospinal and thalamocortical sensory fibers.",
  "explanation": "Because these fibers are tightly packed, small lesions can produce dense contralateral motor and sensory deficits."
}
```

## Optional fields for lesion-localization datasets

For neuroanatomy lesion datasets, additional fields may be useful. The runner can ignore fields it does not explicitly use, so these can be added for organization or future processing.

Example:

```json
{
  "lesionSite": "Left medial medulla",
  "vascularTerritory": "Anterior spinal artery or paramedian vertebral branches",
  "structuresInvolved": [
    "hypoglossal fibers",
    "pyramid",
    "medial lemniscus"
  ]
}
```

Suggested optional fields:

| Field | Type | Description |
|---|---:|---|
| `lesionSite` | string | Anatomical localization of the lesion. |
| `vascularTerritory` | string | Relevant artery or vascular territory, if applicable. |
| `structuresInvolved` | array | Main tracts, nuclei, cortical areas, or commissures involved. |

These fields are useful for keeping the dataset readable even if the current interface mainly displays the question, answer, options, tags, and explanation.

## Minimal complete JSON example

```json
{
  "app": {
    "title": "Example Quiz Runner",
    "subtitle": "A small local quiz dataset",
    "exam": "Example subject",
    "version": "1.0.0",
    "accentColor": "#6d5dfc",
    "passThreshold": 75,
    "shuffleOnStart": true,
    "persistProgress": true
  },
  "topics": [
    {
      "id": "example_topic",
      "name": "Example topic",
      "description": "A short topic description."
    }
  ],
  "items": [
    {
      "id": "q001",
      "type": "multiple",
      "topicId": "example_topic",
      "difficulty": "base",
      "tags": ["example"],
      "question": "Which option is correct?",
      "options": [
        "Correct answer",
        "Wrong answer",
        "Wrong answer",
        "Wrong answer"
      ],
      "correctIndex": 0,
      "answer": "Correct answer",
      "explanation": "This field explains why the selected answer is correct."
    },
    {
      "id": "fc001",
      "type": "flashcard",
      "topicId": "example_topic",
      "difficulty": "base",
      "tags": ["example"],
      "question": "Front side of the flashcard",
      "answer": "Back side of the flashcard",
      "explanation": "Optional additional explanation."
    }
  ]
}
```

## Creating a new JSON file

To create your own dataset:

1. Create a new `.json` file.
2. Add an `app` object.
3. Add one or more `topics`.
4. Add items in the `items` array.
5. Make sure every `topicId` used by an item exists in `topics`.
6. Make sure every item has a unique `id`.
7. For multiple-choice questions, make sure `correctIndex` points to the correct option.
8. Open `quiz_runner.html` in the browser.
9. Load the JSON file through the interface.

## Content quality warning

The example neuroanatomy questions are provided as sample content only.

They may contain errors or oversimplifications, especially because they were generated or organized with AI assistance. Before relying on any item for exam preparation, verify the relevant anatomy using trusted academic sources.

## License

No license is currently specified.

Unless a license is added, the repository should be treated as an unlicensed personal project.
