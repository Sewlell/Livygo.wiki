In this page, I will explain how is the folder structure for the entire application.

By default, the path hierachy of the application looks like this :

```
/Livygo
├── add_course.html
├── codeParser.js
├── courses
│   ├── ES-en
│   │   ├── general
│   │   │   ├── 001
│   │   │   │   ├── audiofiles
│   │   │   │   │   ├── sentence
│   │   │   │   │   │   └── <This folder is filled entirely with .wav files>
│   │   │   │   │   └── words
│   │   │   │   │       └── <This folder is filled entirely with .wav files>
│   │   │   │   ├── cutscenes.json
│   │   │   │   ├── lesson_progress.json
│   │   │   │   ├── notes
│   │   │   │   ├── type1_vocabulary.json
│   │   │   │   ├── type2_grammar.json
│   │   │   │   ├── type3_listening.json
│   │   │   │   └── type4_sentence.json
│   │   │   ├── guidebook
│   │   │   │   ├── GB-001001
│   │   │   │   │   ├── introduction.md
│   │   │   │   │   ├── media
│   │   │   │   │   │   └── sentence-structure.jpg
│   │   │   │   │   └── meta.json
│   │   │   │   ├── GB-001002
│   │   │   │   │   ├── grammar.md
│   │   │   │   │   └── meta.json
│   │   │   │   └── guide_structure.json
│   │   │   └── pathway_structure.json
│   │   ├── sub_courses.json
│   │   └── vocabulary
│   │       └── pathway_structure.json
│   └── JP-en
│       ├── general
│       │   ├── 001
│       │   │   ├── audiofiles
│       │   │   │   ├── sentence
│       │   │   │   │   └── <This folder is filled entirely with .wav files>
│       │   │   │   └── words
│       │   │   │       └── <This folder is filled entirely with .wav files>
│       │   │   ├── cutscenes.json
│       │   │   ├── lesson_progress.json
│       │   │   ├── type1_vocabulary.json
│       │   │   ├── type2_grammar.json
│       │   │   ├── type3_listening.json
│       │   │   ├── type4_sentence.json
│       │   │   ├── type5_context.json
│       │   │   └── type6_characters.json
│       │   ├── guidebook
│       │   │   ├── GB-001001
│       │   │   │   ├── addition.md
│       │   │   │   ├── introduction.md
│       │   │   │   ├── media
│       │   │   │   │   └── 877.jpg
│       │   │   │   └── meta.json
│       │   │   └── guide_structure.json
│       │   └── pathway_structure.json
│       └── sub_courses.json
├── courses_available.json
├── editor
│   ├── core_logic.py
│   └── courseeditor.py
├── favicon.png
├── images
│   ├── banner.jpg
│   ├── banners
│   │   └── <Application's Add Course Banner is stored here>
│   ├── default.png
│   └── mascot
│       ├── livygo1.png
│       ├── livygo2.png
│       └── livygo3.png
├── main.html
├── mainnightly.html
├── profile.json
├── question.html
└── scripts
    ├── answerHandler.js
    ├── cutsceneEngine.js
    ├── distractorEngine.js
    ├── handwritingEngine.js
    ├── questionEngine.js
    ├── questionRenderer.js
    ├── uiHelpers.js
    └── utils.js
```

For most users, you will be only looking for `editor` and `courses` folders and some files like `course_available.json`, as this is where you will add and edit Course/Question files.

First, I want to clue in the `courses` file as this is one of the crucial parts of the program and is more likely to require you to add some stuff in it.


# 1. `courses` Folder In General

For starters, this is where your question stuff + guidebooks notes are. You may notice the `sub_courses.json` and `pathway_structure.json`. These two files are mandatory in order for the application to function as it tells the code where it should look at. The difference between these two is that `sub_courses.json` is for Subcourses and `pathway_structure.json` is for Sections and number of Circles inside the Subcourses. Think of it as : 

```
TES-en <from courses_available.json>
├── General <from sub_courses.json>
│    ├── 001 <from pathway_structure.json>
│    ├── 002
│    ├── 003
│    └── 004
└── Vocabulary 
     ├── 123
     └── 476
```
Unlike sub_courses.json, where there are only three variables, you can set a lot of things inside `pathway_structure.json`. Things like number of Circles (lessons) in that specific Section, `newQuestionRatio`, `practicecirc`, etc.

`courses_available.json` and `sub_courses.json` are rather strict on what naming you should give to course files, which must be the same as `id` in both folders. `pathway_structure.json` however, is more flexible at this and allows you to create something like `General/001/001/...` folder hierarchy if you want to create a super enormous Course.

Livy is still advising to make `code` from `pathway_structure.json` the same name as the folder. It can make things easier and more manageable without confusion. Before I forget, the `code` can be anything you like, a numerical label like the default, an Identifiers-like naming, or just straight-up sentences. It will not be shown to the end-user unlike `title`.

## Inside Section Folders... (e.g. 001,002,003,473)

Every single Section Folders contains some of these files; otherwise it will not be able to show up.
```
cutscenes.json*
lesson_progress.json
type1_vocabulary.json**
type2_grammar.json**
type3_listening.json**
type4_sentence.json**
type5_context.json**
type6_characters.json**
type8_association.json**

* well, technically without cutscenes.json, the question will still be able to show up as normal without any warning.
** depends on what kind of setting you had with pathway_structure.json, you may not contain numerous specific Question JSON that you do not enable.
```

**These Question files' naming and location are hardcoded, that mean you have to follow exactly how the default do it.** What you can change however is its inside.

You may notice the `audiofiles` in the default structure. Both are folders exclusively for their types, Type 3 and Type 4. You cannot change the `audiofiles` folder itself, but you can arrange what's inside through `type3_listening.json` and `type4_sentence.json` itself for each question.

`notes` was created for Cutscenes function when this project is still in its baby stage. However, there is no real code implementation regarding putting images or any media into the cutscene. I still see the chance for it to be a media file exclusively for Type 1. But for now, it is nothing useful.

## Guidebooks Folder (`guidebook`)

I will continue this tomorrow. :sleeping_bed: 