# Building a site or portfolio like this one

Numbered steps. Each one says what happens and what it is there to catch.

## 1. Collect only what is already true

Before any copy, list the projects that are live and his. Fetch every link and read what the page actually shows. Take the stack from the repositories, not from memory.

**Catches:** dead links, half-finished projects, and stack claims with nothing behind them. A portfolio with three working links beats one with six, two of which 404.

## 2. Write the copy as the original, in the primary language

English is written as English. Arabic is then written as its own Arabic text, not a word-for-word rendering of the English.

**Catches:** translationese and brochure tone. If the Arabic is a translation, an Arabic reader hears the English running underneath it.

## 3. Settle the content rules before layout

No client names, no testimonials, no numbers that cannot be pointed at, no logos that cannot be sourced, no "demo" wording, no images of people, nothing music, gambling or alcohol related. The footer reads © 2026 with جميع الحقوق محفوظة.

**Catches:** a page he cannot send to a client without editing it first, and claims that invite a question he cannot answer.

## 4. Decide the design in one pass, in code, with no Figma file

There was no Figma pass on this build. The design was fixed before the markup: one type scale, one accent colour, one spacing rhythm, one rule for section heads, and the same structure mirrored in both languages.

**Catches:** design by accumulation, where each section invents its own spacing and weight and the page reads as stitched together. It also keeps the work inside a day rather than a week.

## 5. Critique the plan yourself before building it

Read the intended page back as a stranger. What does the first screen promise, what is the second screen for, which section could be deleted without loss. Write the faults down, then fix the plan.

**Catches:** shipping the first idea, which is usually a hero, three cards and a contact block with nothing that tells one developer from another.

## 6. Build one page, one file, no build step

Inline CSS, a small script, no framework and no bundler. Both language versions live in the same file and CSS hides the one that is not active.

**Catches:** a pipeline to maintain for a page that changes twice a year. One file also means the deployed artifact is the source, with nothing to drift out of step.

## 7. Make the language switch honest

English is the default. The page reads the browser's languages on load and opens in Arabic only when the browser says Arabic. The toggle overrides the detection and the choice persists for that visitor after they switch. Neither version is a fallback: both carry their own headings, copy and metadata.

**Catches:** a hardcoded first language, a toggle that forgets on reload, and an Arabic version that reads like an afterthought bolted onto the English.

## 8. Treat right-to-left as its own typography, not a mirror

Arabic gets its own line-height and letter-spacing, uppercase and mono styling turned off where they do not apply, and Latin numerals isolated with dir="ltr" and unicode-bidi:isolate.

**Catches:** section numbers that render as ".01", separators in the wrong place, cramped leading, and Latin text that jumps around inside an Arabic sentence.

## 9. Take a second critique from Claude and Gemini, after your own and before calling it finished

Give them the built page, not the plan. Claude reads the live page first, then the code in the repo. Gemini takes the page as text on his account and refuses video, so anything that has to be watched cannot go through it. Both are usable on his accounts for text as of this build.

Their notes are opinion, not verdicts. Keep what is concrete and true, drop the rest, and reject anything that breaks the rules in step 3.

**Catches:** your own blind spots, and the suggestions that sound good and would quietly make the page worse.

## 10. Deploy, then prove the deploy

Publish to Cloudflare Pages and load the live URL to confirm it serves the new build rather than the old one. Attach the custom domain, confirm the certificate issued, and check that http redirects once to https with no loop.

**Catches:** a deployment that reported success while the domain still serves an older page, and a domain that answers over https for you and not for a visitor.

## 11. Keep the source in a repo so the next change is a push

Source in a GitHub repo under his account, the host connected to that repo, and one real change made after connecting to prove that a push deploys by itself. When a file goes in through a web upload or an editor, read it back through the API and compare it to the local file byte for byte.

**Catches:** a live site with no source, a corrupted commit nobody noticed, and a connection that was never actually exercised.

## 12. Look at the rendered page at desktop and phone width before calling it done

Screenshot the live page in both languages at both widths and read the images: headings, cards, numerals, footer.

**Catches:** everything the code says is correct and the screen says is not. On this build this step is what caught the Arabic section numbers rendering as ".01", and the same look catches overlap, truncation and a heading that wraps into nonsense.
