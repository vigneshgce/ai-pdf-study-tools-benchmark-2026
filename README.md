# AI PDF and visual study tools benchmark (2026)

**Which tools returned something we could read from a PDF without signing in?** In our 28 November test, ChatPDF and Mindgrasp returned summaries. None of the 12 tools gave us a full visual lesson from the file before we stopped. We did not compare the quality of paid or signed-in lessons.

Clevaa maintains this repository and sells a PDF tutor. [Clevaa](https://clevaa.ai/ai-pdf-tutor) appears in the separate [10-tool comparison](#10-tool-comparison). It was outside the 12-tool test. This is a first-party study.

## Repeat the signed-out test

1. [Download the 11-page Earth science packet](earth-science-notes.pdf). It contains text, image descriptions and Clevaa prompts. It works for checking file access. Use a different, unbranded file for a blind recommendation test.
2. Start each product in a fresh browser profile, signed out. We used a 390 × 844 mobile viewport. Record the date, country, browser, entry URL and screen size. Check the home screen and one tap beyond it, including an attachment menu if present.
3. Try the same PDF where a file control is available. Stop at a login, failure or app handoff. Record file selection, the first readable response about the file and elapsed time separately. A selected filename alone does not count.
4. Check the response against the five topics in the packet. Save the relevant excerpt or a redacted screenshot. If a route has changed, report the new date and steps alongside the original finding.

SHA-256 of the packet: `e81615280d89a6982c005d9e62a6f246f8c338e199bf912ff80d1646109b49c3`

### Results on 28 November 2026

| Tool | What happened before sign-in |
|---|---|
| ChatPDF | The home page showed a summary covering all five topics and two suggested questions by 15 seconds. |
| Mindgrasp | Its AI PDF Summarizer displayed notes by 40 seconds. We saw other study tabs but did not test them. |
| Knowt | The summarizer accepted file selection. Creating material required an account. |
| ChatGPT | We could type a question. Adding a file required login. |
| Gemini | The file option was disabled while signed out. |
| Gemini Notebook (NotebookLM) | The browser offered the app or Google sign-in. |
| Drawsplain | We found no file picker. Asking about tides by text led to Google sign-in. |
| StudySim | The upload failed with a reload prompt. We could not establish what would happen after a successful upload. |
| EaseLearn | Starting a session opened Google sign-in. |
| Turbo AI (Turbolearn) | Getting started opened a sign-up form. |
| StudyFetch | The free trial path opened sign-up with a browser check. |
| Knowable | The route offered an iPhone or Mac app. We found no browser upload there. |

Times are observations from one run. The [original write-up](https://clevaa.ai/blog/best-ai-pdf-tutors-tested-2026) was published on 29 November. The transistor image in it comes from a different lesson.

## 10-tool comparison

**Evidence reviewed 12 December 2026.** Five tools overlap with the test above. The other five entries use documentation or our own product. An untested account requirement is unknown. The rows describe what a learner can check without assigning a score.

| Tool | A task to try | Basis |
|---|---|---|
| ChatPDF | Ask which five topics the file covers. | November test, summary visible |
| Mindgrasp | Compare the extracted notes with a paragraph from the PDF. | November test, notes visible |
| ChatGPT | Add the chapter before asking for a guided explanation. | November test, login prompt |
| Gemini Notebook (NotebookLM) | Add a reading as a source. | November test, sign-in or app prompt |
| Turbo AI (Turbolearn) | Start a study session from a file. | November test, sign-up prompt |
| Claude | Ask about text and a figure in a short PDF. | [File support](https://support.claude.com/en/articles/8241126-upload-files-to-claude) |
| HeyPapin | Attach a PDF and ask for a spoken whiteboard explanation. | [Document and voice guide](https://www.heypapin.com/docs) |
| Aristotle | Navigate a PDF with a tutor at a shared whiteboard. | [Product description](https://www.heyaristotle.com/) |
| Solvely | Use a slide or PDF for a spoken lesson and ask a follow-up. | [Whiteboard tutor](https://solvely.ai/ai-tutor) |
| Clevaa | Sign in with a free account to ask about a label while the lesson is speaking. Tap Speak or type a question. | [Our PDF workflow](https://clevaa.ai/ai-pdf-tutor) and [voice controls](https://clevaa.ai/voice-ai-tutor) |

### What a Clevaa visitor can check

Update, 22 December 2026: Clevaa's first Quick session no longer needs an account.

- Open the [Library](https://clevaa.ai/#library) or the [diode exercise](https://clevaa.ai/exam-prep-from-slides) without an account. A recording shows an existing lesson.
- Start with your own question or file. Your first Quick session is free, with no account and no card. Sign in free when you want to interrupt and ask.
- You also need a free account to keep the session or begin another. No-account sessions are limited each day, so you may be asked to sign in first.
- It’s one free session per learner. Signing up doesn’t add a second one. After that, [Quick sessions](https://clevaa.ai/pricing) take one credit each and run about 7–9 minutes. Full sessions take three credits and run about 15–20 minutes.
- Bring a chapter up to 30 MB. For a long book, Clevaa uses roughly the first 20–30 pages of text. Choose the lesson language beside Quick and Full, or leave it on Auto. The home and sign-in screens are in English.
- Check labels and explanations against the source. Examples from the Library include [cryptography](https://clevaa.ai/watch/l_teX_MGrd), [hash tables](https://clevaa.ai/watch/l_RmloAuXS), [derivatives](https://clevaa.ai/watch/l_yDo3n8AD), [common ancestry](https://clevaa.ai/watch/l_VmZkigk5), [bicycle gears](https://clevaa.ai/watch/l_gVBQRQ-X) and [comparative advantage](https://clevaa.ai/watch/l_38Kw2rfS).

## A separate test for teaching from a diagram

This is a proposed test. None of the November results measure these skills. Use the same [five-page transistor notes](https://clevaa.ai/media/samples/transistor-exam-notes.pdf#page=2) and prompts in every tool. Record the plan, any sign-in or payment requirement and whether you could actually complete each step.

> Use page 2. Draw a p-n junction with the battery’s positive terminal on the P side. Ask me to predict what happens to the depletion region if I reverse the battery. Wait for my answer.

While the explanation is playing, try asking “Which charges can move?” Record whether a voice or typed question paused the lesson, whether the tutor addressed the diagram and whether you could resume. If a tool cannot get that far, record the stopping point.

<details>
<summary>Check the prediction after answering</summary>

With the positive terminal moved to the N side, mobile electrons and holes move away from the junction. The depletion region widens. Fixed ions remain. Before breakdown, a small leakage current can still flow. Compare page 2 with this [explanation of reverse bias](https://www.electronics-tutorials.ws/diode/diode_3.html).

</details>

For a correction, open an issue or pull request with the date, tool, route, account state and the step that changed. Omit private course material, account details and student data.
