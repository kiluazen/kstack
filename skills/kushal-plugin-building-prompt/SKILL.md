---
name: kushal-plugin-building-prompt
description: Read before building, changing, testing or submitting any of Kushal's ChatGPT or Claude MCP products.
---

# If you read nothing else
1. Open production. Know what people see today.
2. Make the full-screen extension feel like an iOS app inside ChatGPT.
3. Give the model facts and tools. Let it decide.
4. Use it on my iPhone. Catch the obvious stuff yourself.
5. Show me the screens and diff. I hit Submit.

Counts are minimum distinct requests or comments per topic. Topics overlap. All dates are 2026.

## What you’re building

**10× Open full screen from the pin or chat.** Skip the extra tap through an in-chat card.
> “We are doing plugin extension as the main thing” — mull, Dec 6

**10× Put judgment in prompts and skills.** Return existing rows. Let the model choose add or edit. Don’t hard-code answers or silently swap a squat for a leg press.
> “chatpgt is representing hte user” — what-users-see-14-dec

**8× Give chat the same controls.** I should be able to correct my age either way.
> “everything needs to be accessible via tool” — nexus, Dec 13

**7× Give the model a next step.** An empty result can stall it. Return the plan or help create one.
> “What is truly an error versus what is just a reply?” — nexus, Nov 5

## Design and copy

**24× Cut repeated titles and filler.** The host names the app. An arrow already says Back.
> “A back arrow is plenty” — coffeetable, Dec 6

**16× Try the same gesture in Kindle, Voice Memos or Instinct.** Screenshots miss timing.
> “Like every interaction u know including padding” — jot, Dec 6

**14× Time pin tap → sidebar closing → first frame → data.** Users wait through all four.
> “tldraw is so much faster than nexus” — nexus, Oct 24

**13× Check the actual pinned icon in light and dark.** The listing preview misses sidebar cropping.
> “thehead is cut off” — coffeetable, Dec 7

**12× Compare with live code.** Preserve approved icons, alignment and gestures. These regress easily.
> “didin't this have icons.. where id they go??” — nexus canvas, Nov 5

**10× Check the live offer.** A button saying Subscribe misrepresents a one-time purchase.
> “Pleaes dont' use scubscirbe ever..” — what-users-see-14-dec

## Sign-in and state

**19× Make Google sign-in one tap.** Save the full returned profile. Test existing grants. New ones hide expiry bugs.
> “For all my projcts we shd save everythign google oauth gives us” — nexus relay, Dec 7

**16× Ask once.** People leave halfway. Keep partial setup, support Back and carry choices like lb forward.
> “Save whatevers been so far..” — nexus-week-2026-11-25

## Before you say it works

**31× Connect it yourself in Aside.** Try the pin and chat in ChatGPT on my iPhone. Check Claude too where supported. The top bar overlays the app. Tap and type with the keyboard up.
> “it’s a web app inside an ios app” — mull, Dec 6

**25× Test the whole flow.** Start empty, tap Try it, leave, reopen offline and reconnect. A successful tap doesn’t prove anything was saved.
> “does ht ebook itself atucally open in offline mode??” — what-users-see-14-dec

**25× Trace real use.** Exclude tests. Setup weight isn’t a meal. Uploads don’t prove reading.
> “Of the people who did onboarding, how many did actually log?” — nexus, Oct 31

**10× Add each miss to QA.** Shared bugs need checks across plugins.
> “permanent fix across every prodcut.. and future” — nexus, Nov 8

## Show me the decision

**31× Show before and after in the real host.** New user, returning user, edge cases, then the diff. Skip PR numbers. I’m deciding what users see. Ask “Should this go live?”
> “new user, exisgtn user whatever the sitiotn demasn” — rue-nexus-decisions-2-dec

**12× Fix obvious issues yourself.** Bad padding shouldn’t take another review.
> “No more reviews from fable u do the things” — mull, Dec 6

**10× Keep approved screens in row one.** Put distinct alternatives below so I can compare.
> “I want 5 different variations for this screen different ideas” — nexus canvas, Oct 30

## Release checks

**35× Rescan after deploy.** Check published tools, reconnect if stale and try a fresh chat. My phone may still show yesterday’s build.
> “did you rescan openai paltofmr after deploy” — nexus, Oct 31

**12× Remove obsolete names and duplicate tools.** They confuse the model. Verify replacements are live and callers have migrated first.
> “Delete do not leave things around for confusion” — coffeetable, Dec 6

**4× Release from the default branch.** Stray deployments get overwritten.
> “Always main, merge to main.” — rue on Nexus, Nov 29

## Store submission

**12× Search Google, Reddit and the plugin directory.** Pick a name people can find. Use it across the listing, tools and site.
> “phrases in reddit” — mull, Dec 6

**12× Prepare the draft and clear errors.** Leave just the final Submit click to me.
> “i will jsut submit” — jot, Dec 6

**10× Unzip the actual upload.** Choose all countries. A US/CA allowlist hides it elsewhere. Match `mcp.json` and OAuth URLs to the reviewed server, annotations to handlers, version and notes to prod. Remove stale JSON.
> “any courntry shoudl be allvowed” — rue, Dec 4

**8× Reconnect as the reviewer.** Run every case in order against seeded data. Writes change later results. Load the logo, video, site, support, privacy and terms.
> “singin with the reviewer creds we are giving to openai” — vellum, Dec 13

## Who says ship? · 23 mentions

- Nov 16, rue/AGENTS.md requires a yes per change. Global ~/.codex/AGENTS.md and ~/.claude/CLAUDE.md say “Show me the rendered result and the diff, then wait for my explicit yes.”
- Nov 29, rue relay — “Why don't u just ship things”
- Dec 6, coffeetable — “As suusal for now until I say otherwise” / “All UI change shd go to prod and bee seen on my phone directly”
- Dec 13, nexus — “ship it with marble on nexus blue”
- Dec 14, nexus relay on Back and profile — “yes hsip”. Later that day — “I want how it looks like for the user... That's the approval you need from me: UX.”

**Open question for Kushal** — Ship every UI change straight to your phone, or get your explicit yes on each rendered diff first?
