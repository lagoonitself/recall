# Prepare a multimodal Recall demo

Status: proposed asset plan and rehearsal script. No demo assets have been generated, downloaded, uploaded, or tested. P12 completion still depends on deployment and QA.

Audience: the presenter preparing a three-to-five-minute demo. Goal: assemble a small library, ask questions across media, and verify the cited evidence before recording.

## Build one connected library

Use a fictional product launch called Atlas. Give each medium a useful fact so a question needs several sources. Label the collection and generated materials as fictional demo content.

| File | Content to prepare | How to create it |
|---|---|---|
| `atlas-launch-brief.pdf` | Three pages: product overview, original Friday launch plan, release criteria | Draft in ChatGPT or another writing assistant; export from Google Docs, Word, or Canva |
| `atlas-whiteboard-scan.pdf` | One image-only page listing release criteria | Write the criteria on paper, photograph it, and export the photo as a PDF |
| `atlas-desktop.png` | Desktop product screen | Design a fictional screen in Canva or Figma and export PNG |
| `atlas-mobile.png` | Matching mobile screen with a distinctive orange checkout button | Export from the same design; preserve this feature in the video |
| `atlas-review.mp3` | A 60–90 second review: mobile checkout loses the delivery address; Maya owns the fix; launch moves to Monday | Record yourself, or use a text-to-speech service and export MP3 |
| `atlas-checkout-demo.mp4` | A 30–60 second screen recording: enter an address, navigate back, and show the empty field | Record a prototype with OBS or a built-in screen recorder; show the problem visually |
| `atlas-decisions.docx` | Dated notes confirming the revised Monday launch and the requirement to retest mobile checkout | Create in Word or Google Docs; export DOCX |
| `atlas-checklist.txt` | Short checklist: desktop approved; mobile address persistence pending | Save as UTF-8 plain text |

The original Friday date and later Monday decision create a deliberate revision to resolve. Put explicit dates and version labels in the documents and audio. Keep the remaining facts consistent. These are proposed fictional facts, not claims about Recall's release status.

Generate the written material from this shared brief:

> Create fictional demo material for Atlas, a shopping app. The original release plan is Friday. A later review finds that mobile checkout loses the delivery address after navigating back. Maya owns the fix. The revised release is Monday, conditional on a passing mobile retest. Desktop checkout is approved. Draft a three-page product brief, a 75-second spoken review, dated decision notes, and a short checklist. Use explicit dates and version labels to distinguish the old plan from the new decision. Keep the facts consistent and label the material fictional.

Use the same screen designs in the images and video. A screen recording keeps the visual evidence consistent without requiring generated video. Avoid tiny text and briefly flashed evidence.

## Choose formats the app accepts

The app normalizes uploads before embedding. Google’s direct model formats and the app’s upload formats differ.

| Medium | App upload formats | Demo recommendation |
|---|---|---|
| Text | TXT, Markdown, DOCX | One short TXT and one DOCX |
| PDF | PDF, including scanned pages | Three digital pages plus one scanned page |
| Images | JPEG, PNG, WebP; browser conversion for HEIC | Two PNGs |
| Audio | MP3, WAV, M4A, OGG, audio WebM | One MP3 under 90 seconds |
| Video | MP4, MOV, WebM | One MP4 under 60 seconds; app maximum is 80 seconds |

The default library limit is 50 MB per file; deployment configuration can lower it. Chat attachments allow up to three files and have a 20 MB request cap, so keep attachments well below that total. Start with the eight files above to conserve ingestion time and API quota.

[Google’s embedding documentation](https://ai.google.dev/gemini-api/docs/embeddings), checked 2026-11-14, lists text, images, audio, video, and PDFs. It lists 8,192 input tokens, six PDF pages per request, 180 seconds of audio, and 120 seconds of video. Recall uses one PDF page per piece, audio pieces of at most 150 seconds, and an 80-second video cap.

Embedding produces search vectors. The separate chat model reads retrieved evidence and writes the answer. Google’s embedding model ignores video audio tracks, so upload important speech as a separate audio file. Do not rely on a video transcript alone to demonstrate visual retrieval.

## Rehearse the presentation

Preload the collection and wait for processing to finish. Show one small live upload to demonstrate ingestion without making the audience wait for the whole library.

1. **0:00–0:35:** Explain the task: reconstruct a launch decision from scattered files. Show the five media types and upload the checklist.
2. **0:35–1:35:** Ask, “Is Atlas still launching Friday? Explain what changed, who owns the blocker, and what must happen before release. Cite your sources.” Check that the answer distinguishes the original plan from the revised decision.
3. **1:35–2:20:** Attach a crop of the mobile screenshot. Ask, “Find the related product screen and any demonstration of this checkout flow.” Rehearse whether the image retrieves the matching video or documentation.
4. **2:20–3:10:** Attach a short recorded question: “Who owns the mobile checkout fix, and what is the revised launch day?” Verify audio input and the supporting citations.
5. **3:10–4:10:** Open a cited PDF page, an image, and the audio or video player. Expand the activity log to show the searches and source openings.
6. **4:10–4:30:** Ask, “What was the approved advertising budget?” No asset contains a budget. Check that the answer acknowledges the missing evidence.

Use the existing attachment picker for recorded questions if the final UI has no built-in recorder. Verify photo and audio questions in the final UI before including them in a recorded presentation.

Current locations describe ingestion pieces. A short video is one piece covering the whole clip; its citation starts at zero. Short audio also starts at zero. Do not promise automatic frame-level or spoken-word timestamp localization. PDF citations retain the page number. Demonstrate the locations the app actually returns.

## Use existing public material instead

For an archive-style demo, curate an Apollo 11 collection from NASA. Use a short mission document excerpt, two lunar photographs, a mission audio excerpt, and a video clip shorter than 80 seconds. Add a short text index that attributes the originals.

- [NASA Apollo 11 mission page](https://www.nasa.gov/mission/apollo-11/): mission context and links to resources
- [NASA Image and Video Library](https://images.nasa.gov/): search Apollo 11 images, audio, and video
- [NASA media guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/): check credits and reuse conditions for each asset
- [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page): diagrams and photos with per-file licenses and attribution details

These are source portals, not a downloaded or validated asset pack. Trim source audio and video before upload. Record each excerpt’s original time offset; Recall’s locations refer to the uploaded excerpt. Check individual credits, particularly third-party material.

Product support and research study collections are other options: pair a manual with matching photos and tutorial clips, or pair a paper with diagrams and a spoken explanation. Choose material with overlapping entities and complementary evidence.

## Check the prepared assets

Keep a separate rehearsal answer sheet outside the uploaded collection. Record the expected fact, source file, PDF page, and media interval for each question. Keep transcripts out of the library during the multimodal retrieval rehearsal so a successful text search does not stand in for a media check.

Before recording, verify:

- Every file reaches the ready state with the real embedding and chat providers
- The text, image, and audio questions retrieve supporting sources
- The revised date follows dated evidence, rather than an unsupported assumption
- The scanned PDF can support a factual answer
- Source cards open the expected page or media piece
- The missing-budget question acknowledges the evidence gap
- The service is awake and the Gemini quota can cover the rehearsal and recording

Repository inspection and documentation verification support this plan; they do not establish a successful end-to-end demo.
