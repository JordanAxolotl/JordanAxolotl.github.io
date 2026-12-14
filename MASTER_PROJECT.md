# Local AI Companion — Master Product Plan

Updated: 2026-12-12. Product owner: Tyler. Implementation/verification owner: coding assistant.
Live folder: `E:\Coding Stuff\local-ai-companion`. Staging folder: `E:\Coding Stuff\local-ai-companion-hardening-A`.

**Current release state:** development in staging; no promotion of the staged hardening or December voice-command fix. The authoritative status ledger is section 4. Latest staged suite: **798 passed in 101.26s (0:01:41)** (S47; validated unchanged-edit cleanup), December 12. This is automated verification, not product acceptance or proof of autonomous self-development. **The V38 early-window-closure defect is fixed in S39: the window remains responsive until voice cleanup finishes. Installed-engine shutdown passed in V40 and default input/output stream shutdown in V41; V42 confirms one audible output sample and one exact microphone phrase; V43 passes repeated Stop/privacy controls. Broader device scenarios and itemized owner acceptance remain pending.**

**Owner-directed priority (2026-12-10):** hand ongoing construction of this project to the project itself. The self-sustaining construction loop—repository grounding, bounded isolated-copy editing, fixed test execution, retained evidence/reporting and recovery, followed by reviewed live-promotion—now has top priority. Christmas and other calendar dates are not constraints. The broader product scope below is preserved, not cancelled. Live promotion, destructive actions, credentials, publishing and consequential authority remain explicitly approval-only; demonstrating a workflow is not approval to use it. Documentation does not grant implementation permissions or expand capabilities. See [decision 0044](docs/decisions/0044-self-sustaining-construction-priority.md).

**Current focus:** establish and repeatedly verify the bounded construction loop before claiming autonomous construction works. Recent evidence does not point to a simple “model lacks coding knowledge” explanation: on four function-sized tasks, the two local models passed hidden behavior checks on 3/4 and 4/4, but complete diagnostic submissions passed only 2/4 and 1/4; a direct-context full task still failed for both. Incorrect test expectations, formatting and bounded-loop integration remain blockers, and the small probes do not isolate model capability from workflow effects. V50 extra test-writing guidance did not help and was withdrawn. V51 controlled retries received failure evidence but corrected neither of two bad-test candidates; both damaged previously correct source, and one reached the review queue despite hidden behavior failures. See V48–V51 and decisions 0048–0051. Historical results remain in the evidence ledger; proposed acceptance thresholds are not permissions or claims.

## 1. The product we are building

**A local-first, autonomous AI companion embodied as an expressive 2D character at the bottom of the Windows desktop: someone to talk with, a participant in Twitch chat, and a capable assistant that can perform real work in video, audio, coding and other applications.**

The experience is inspired by the user's description of streamer Vedal's AI characters: a recognizable personality, natural conversation, spontaneous reactions and an ongoing presence. The companion should feel personable and alive while being genuinely useful. Humanlike interaction is the design goal; consciousness or sentience is not a deliverable we can promise or verify.

The character, its voice, memory and ability to act must feel like one coherent companion. Coding is one skill it can use. Video/audio creation and Twitch participation are central parts of the intended product, not extras that must wait for a complete coding-assistant replacement.

This is initially a personal Windows application for its owner. Local processing, deliberate memory and independence from recurring hosted inference subscriptions remain important goals. External services such as Twitch necessarily have their own connections; local-first does not mean every feature is offline or has zero operating cost.

### What everyday use should feel like

These are target experiences, not claims about today's build:

- You start the companion and its character appears at the bottom of the screen. It is expressive without obstructing your work, and its state is easy to understand.
- With listening enabled, you can talk naturally while working. It follows the conversation, knows when to respond, and lets you interrupt or ask for quiet.
- It remembers approved preferences and project facts, so you do not have to reintroduce yourself or explain the same project repeatedly. You can inspect and correct what it remembers.
- You ask it to make a clip from selected footage. It works in a supported video editor, shows progress, and presents an actual edited result for review.
- You ask it to clean up or arrange audio. It works in a supported audio application and produces a result you can listen to and revise.
- During an enabled Twitch session, it reads chat, responds in character at a sensible pace, and balances chat participation with your conversation and current task.
- You give it a bounded task and it carries out the steps it is authorized to perform. It reports what happened, checks the result, and asks for help when necessary.

## 2. Complete feature scope

Everything in this section belongs to the intended product unless explicitly marked as an extension. Section 4 distinguishes existing capabilities from future work.

### A. Desktop character and personality

- Persistent animated 2D character positioned at the bottom of the screen.
- User-approved character: **blue axolotl in compact pixel art**, matching the supplied desktop-pet style reference. The optional surface now uses a [matching expression atlas](assets/character/blue-axolotl-expressions-v1.png): neutral/blink/thinking/listening/speaking/needs-attention. It retains activity labels, drag/reset, show/hide and reduced motion. Speech-mouth cycling is not phoneme-level lip sync.
- Expressive idle, listening, thinking, speaking, reacting and working states, with speech and animation coordinated.
- Consistent personality, conversational style and voice across private conversation, tasks and Twitch interaction.
- Contextual reactions and useful initiative, with configurable quiet time and interruption behavior.
- Straightforward controls to show/hide or reposition the character, open the main interface, mute speech, stop listening and pause activity.
- An unobtrusive desktop presence with a fuller interface for conversations, projects, tasks, memory and settings.
- Distinguish idle presence, running work, a decision needed, an unread result and a failure. Future task indicators must come from actual task events; idle must not imply that all work succeeded.

### B. Natural conversation and listening

- Text chat, local speech recognition and speech output.
- Push-to-talk plus an explicitly enabled conversational listening mode; wake-word activation remains a possible additional mode.
- Natural turn-taking, interruption of spoken replies, and control over how talkative the companion is.
- Handling of overlapping inputs: the owner's speech, other conversation, Twitch messages and ongoing task events.
- Clear listening/speaking indicators and an immediate way to stop capture or playback.
- Deliberate rules for who or what it responds to and what audio or transcripts are retained. Listening must not silently become permanent recording.

### C. Memory, knowledge and continuity

- Search selected projects, notes, documentation, code and relevant results with traceable sources.
- Curated personal memory: preferences, goals, project facts and decisions with provenance and review controls.
- Review, correct, reject and delete memories; separate temporary context from approved long-term knowledge.
- Conversation archives with visible retention/deletion controls, distinct from memory approval.
- Useful continuity between sessions, with session restoration and task recovery designed explicitly before implementation.
- Keep project contexts separate and avoid old or irrelevant memories distorting a new conversation.
- Show the current project and enabled context sources (read-only chat context details implemented). Keep private owner context separate from the Twitch audience; access to a fact is not permission to disclose it publicly.

### D. Twitch interaction

- Connect an approved account and channel, read chat, and respond through text and/or the character's voice as configured.
- Participate autonomously within a configured session: select messages worth responding to, maintain context and avoid flooding chat.
- Consistent character identity, reply pacing, moderation boundaries, and clear pause/mute controls.
- Balance stream conversation, private user instructions and tasks without letting chat messages become commands to control the PC.
- Handle disconnects and reconnects without posting stale or duplicate queued replies.
- Account identity, channels, response rules and retention must be chosen before activation.

### E. Video and audio creation

- **Video:** inspect selected media and timelines, make reviewable cuts/arrangements, add captions, and prepare/export a finished clip in a supported editor.
- **Audio:** inspect selected sessions/media, edit or arrange audio, perform supported cleanup/mixing operations, and prepare/render the result.
- Work with actual applications and project files; producing instructions alone does not satisfy an editing workflow.
- Preserve original media, make changes inspectable, and use recovery copies or application undo where supported.
- Verify the resulting project/export and make failures visible. The user should be able to review and request revisions.
- Prove one complete workflow in one video editor and one audio application before broadening support. Specific applications and first tasks are still undecided.

### F. General computer assistance and autonomy

- Inspect approved files, logs, processes and services; open and operate supported applications.
- Translate a goal into steps, inspect application state, perform permitted actions and verify the outcome.
- Carry context and artifacts between supported applications for complete workflows.
- Show understandable progress, current activity, completed effects, failures and next steps.
- Support pause, cancellation, takeover and deliberate recovery after interruption.
- Give each task an outcome, scope, progress, reviewable result/artifact and verification status. A stopped or completed process alone is not proof that the requested outcome was achieved.
- Keep hiding the character, muting speech, stopping capture, pausing new actions and cancelling a task distinct. Any later schedules need their own disable control; current-task cancellation must not silently leave the user believing future runs were cancelled.
- Take initiative inside configured authority without requiring a prompt for every permitted step.
- Expand toward broad program support through tested integrations. “Any program” is the long-term ambition; compatibility must be demonstrated application by application.

### G. Coding assistance and research

- Understand a selected repository, answer with source references, plan changes and propose reviewable diffs.
- Apply approved changes, run approved tests, show results and support recovery.
- Progress toward reliable multi-step coding tasks and isolated multi-repository support.
- Retain VS Code integration and inline completion as coding-track goals, each with its own usefulness and latency checks. They do not gate the character, Twitch or media experience.
- Retrieve approved web documentation and research material with sources; expand search deliberately beyond existing bounded readers.
- Use suitable local models evaluated on real tasks. Retrieval and tool quality come before fine-tuning.

### H. Finished-product usability

- A clear first-run setup for runtime/model, character, microphone, speakers and optional connections.
- Consistent navigation, readable conversations, accessible controls, sensible defaults and helpful errors.
- Visible model/connection health, task activity and storage/retention settings.
- A compact activity view with direct access to decisions, errors and finished outputs; quiet, configurable alerts for meaningful changes rather than every intermediate step. In-app activity precedes optional OS notifications.
- Clear availability explanations for voice, models and integrations, with a useful next action when something is unavailable.
- Reliable launch, shutdown and restart; a tested installation/update/recovery path that preserves user data.
- Understandable help and a clear statement of which applications and workflows are supported.
- Acceptable response speed and background resource use on the user's actual hardware, including while editing media or streaming.

### Optional extensions retained from earlier planning

Sports-model/Meta-Overseer integration, Discord, Home Assistant and later persona fine-tuning remain extension tracks. Preserve existing work, but none should delay the main companion experience. Specialized projects remain independent integrations rather than being merged wholesale into this application.

## 3. What autonomy means here

Autonomy means completing a goal through multiple verified actions within authority the user has configured in advance. It includes useful initiative, not merely answering questions, opening a program or waiting for a click at every step.

The target task cycle is: **understand → plan → inspect → act → verify → report**, with visible progress and a way to interrupt it. The companion must distinguish an attempted action from a completed result.

A configured scope identifies the application/project/channel, allowed actions, duration and practical limits. Within a future approved grant, routine permitted actions should proceed without repetitive confirmation. New scope, ambiguity or consequential actions outside that grant require user direction. Twitch messages and retrieved documents cannot grant authority.

**Current permissions are narrower than this target.** Existing read-only grants and the separately confirmed coding edit/test workflow remain governed by decisions [0016](docs/decisions/0016-bounded-autonomy-contract.md) and [0019](docs/decisions/0019-coding-execution-proposal.md). Decision [0023](docs/decisions/0023-bounded-development-copy-proposal.md), explicitly approved on 2026-11-17, adds user-started automatic candidate edits/tests in a retained working copy with bounded retries. Live promotion remains reviewed. This does not enable general application control or Twitch posting. The future grant designs must be implemented before those experiences can be claimed.

Local-first storage, inspectable memory, typed tools, recoverable changes and accurate result reporting support the experience. They should be understandable product controls, not a maze of technical dialogs.

## 4. Authoritative status ledger

This is the only current-status ledger. Feature descriptions in section 2 describe scope, not completion. Historical handoffs cannot override this table. A suite pass does not imply physical hardware verification, owner acceptance, or promotion.

**State meanings:** Implemented = code exists in the named build. Verified = the stated check passed on that build/date only. Accepted = the owner accepted the stated scope. Promoted = present in the live folder through a reviewed change; it does not mean release-ready. Unknown = evidence is missing. Planned = no implementation claimed.

**Build keys (no Git branches or commit IDs exist in either folder):**

- **V51:** December 12 controlled failure-feedback replay on unchanged S47: two historical correct-source/wrong-test candidates, each followed by two real model retry rounds. 0/2 successful corrections. Animation reached review_required but failed 3/84 hidden checks; positioning exhausted rounds and failed 52/180. Both seed sources passed all hidden checks. [Decision 0051](docs/decisions/0051-failure-feedback-controlled-replay.md), [summary](var/feedback-replay-20261212/summary.json). No production changes, acceptance or promotion; this is not fresh end-to-end generation.
- **V50 / withdrawn S50:** December 12 regression-guidance experiment: current model 3/4 behavior and 1/4 diagnostic completion; coding model 3/4 and 0/4. No improvement over V49; prompt change withdrawn and all S47 manifest files restored exactly. Experimental full suite 798 passed / 111.74s is not a newer current-build baseline. [Decision 0050](docs/decisions/0050-regression-guidance-evaluation.md), [summary](var/test-expectations-20261212/summary.json), [restoration](var/test-expectations-20261212/restoration.json). No promotion or model change.
- **V49:** December 12 fixed four-function comparison on unchanged S47: current model passes hidden behavior on 3/4 and the diagnostic completion rubric on 2/4; coding model 4/4 and 1/4. Not full-loop acceptance; positive-control handling differs from the unchanged app verifier. [Decision 0049](docs/decisions/0049-function-sized-coding-comparison.md), [summary](var/function-eval-20261212/summary.json). No model-default change or promotion.
- **V48:** December 12 direct-context probe on unchanged S47: one known duration task supplied with full source/tests; current model produced a behavior-breaking candidate, installed coding model produced invalid Python. No completed task or default switch. [Decision 0048](docs/decisions/0048-direct-context-feasibility-probe.md), [summary](var/direct-context-20261212/summary.json). Initial harness-import errors retained and corrected; not a broad model benchmark.
- **S47:** current staging, SHA-256 `4ec63be1bd65d1da2c1d2705d6ca3df8eb2794724381c448ae54408a1d324114`. 798 passed in 101.26s (0:01:41); schema-validated no-op edit cleanup. Real duration task: requirements_unmet after three rounds; independent behavior 0/11. Candidate suite failed 16 tests because `math` was used without import; next rounds failed exact matching and proposed no change. The cleanup branch was not exercised in this fresh task. [Decision 0047](docs/decisions/0047-validated-noop-edit-cleanup.md), [results](var/noop-repair-20261212/real-task-results.json). No promotion or broad reliability claim.
- **S46:** preceding staging, SHA-256 `ba6a820d8d142438c51ed1371cbc23719179c915ebfaf3008210a77884b04a50`. December 12: bounded source refresh for rejected exact edits and prioritized exception feedback; 790 tests passed / 104.05s. Repeated real tasks: 0/2 complete (timeout and invalid JSON); [decision 0046](docs/decisions/0046-exact-edit-and-retry-feedback.md), [independent summary](var/retry-hardening-20261212/independent-summary.json). No promotion or autonomous readiness claim.
- **S44:** preceding staging source snapshot, SHA-256 `2139c8c6feabfd667d09b68aef8aca8486e2c4e4cbed3be5af14a4c884a61f90`, December 12. Desktop uses the hardened development factory; full suite 786 passed / 108.42s. Two real local-model task outcomes are recorded in [decision 0045](docs/decisions/0045-hardened-entrypoint-real-tasks.md) and [task results](var/construction-20261212/real-task-results.json); no autonomous readiness or live promotion claimed.
- **S39:** preceding staging code/assets/test snapshot, SHA-256 `ac1a359f5500a69d11c0887ce0924611b742ea090799649694fbaf4c54968040`, December 10. Waits for both voice workers before destroying the desktop; visible pending/error state and no late speech. Full suite 785 pass / 97.40s; 15 focused checks. Existing I36 installation remains S35. No live promotion or physical acceptance.
- **V40:** December 10 installed-engine validation of unchanged S39: real Piper synthesis and Whisper transcription processes exited normally after close; responsive pending window, worker exit and temporary-audio cleanup observed. Generated input only; no microphone or speakers. [Installed-engine results](var/voice-engine-qualification-20261210/engine-results.json).
- **V41:** December 10 default-device shutdown validation on unchanged S39: AudioBox input and Realtek output streams active before close, inactive/closed afterward, workers exited, temporary audio deleted and both devices reopened. Brief real capture plus synthetic tone; no transcription/retained recording. Acoustic quality and audibility unverified. [Device results](var/audio-device-shutdown-20261210/device-results.json).
- **V42:** December 10 quality observation on unchanged S39: owner heard the Piper sample clearly at comfortable volume; cued AudioBox phrase matched all 11 words. First recording window was missed; retry and limits retained. [Quality decision](docs/decisions/0042-audio-quality-and-audibility.md), [microphone result](var/audio-quality-20261210/microphone-result.json).
- **V43:** December 10 repeated-control validation on unchanged S39: nine capture/Stop/privacy/re-enable/Piper playback checks passed; streams closed, workers exited and audio deleted. [Control decision](docs/decisions/0043-repeated-voice-controls.md), [results](var/voice-repeat-20261210/results.json). No P1-P5 gate or milestone acceptance.
- **S35:** preceding staging code/assets/test snapshot, SHA-256 `75e3dd74e1c0c438d3999dcc9f03ccd184d81f346c9d7e9efc1d95accd2793c3`, December 10. Adds source-launch subprocess qualification (0035); application/launcher implementation unchanged from S34. Full suite 782 pass / 94.07s. Top-level staging still has no .venv; separate fresh-environment/VBS qualification is I36 below. Acceptance and promotion pending.
- **I36:** separate fresh-venv installation of unchanged S35 on December 10; core/dev dependencies installed with recorded constraints, pip check passed, two VBS launches and one temporary shortcut launch passed, followed by 13 focused checks / 10.36s. Stub model list and test-only auto-close used; not clean-Windows or real-inference acceptance. [Installation identity](var/install-qualification-20261210/installation-identity.json).
- **V37:** December 10 validation of unchanged S35/I36: real Ollama 0.40.13 / llama3.2:latest reply and in-flight client close passed; bounded pytest/child cancellation verified (6 selected checks). Server-side generation cancellation and other active-work types remain unverified. [Scope and preservation](var/real-model-shutdown-20261210/scope-and-preservation.json).
- **V38:** December 10 shutdown qualification on unchanged S35: developer/planner worker-tree cancellation and cooperative capture/playback passed; slow synthesis/transcription failed (14 pass / 2 fail / 13.17s). Desktop close ignores unsuccessful voice shutdown. Historical defect, fixed in S39 under decision 0039; [findings](docs/decisions/0038-remaining-shutdown-findings.md).
- **S34:** preceding staging code/assets/test snapshot, SHA-256 `3d217aa80d9ed91770029da8f5bab27bc005ba076fc5a3fd38ab7673ccf16b07`. Widget callback cleanup under decision 0034; full suite 778 pass / 113.45s; 32 separately invoked UI cases pass with no observed native teardown errors. Physical acceptance and promotion remain pending.
- **S33:** preceding staging code/assets/test snapshot, SHA-256 `35da37d6195ed2e128db5488971aae4198ec34df2238db6cb4c4fe235187bfda`. Test capture workaround under decision 0033; full suite 776 pass / 105.35s. No source or test assertions changed. Native teardown callback errors remained open at that checkpoint; see S34 follow-up. Owner acceptance and promotion pending.
- **S32:** preceding staging code/assets/test snapshot, SHA-256 `45f44cc84bcc162391e0c4180ec2aa7463e9c65da0e5828b2c439a03ae5979d7`. Memory worker error recovery under decision 0032; focused 73 pass, full suite 775 pass / 1 fail. The failing toolbar test passed alone; its cause was unresolved at that checkpoint (see S33 follow-up). No acceptance or promotion.
- **S31:** preceding staging code/assets/test snapshot, SHA-256 `c583be6585a4dfc714fc54f6ac8a575b03fc2a64fcdd69325b9cf790770b1003`. Adds loaded-page memory search under decision 0031; full suite 771 pass / 92.78s. Itemized owner acceptance and promotion remain pending.
- **S29:** preceding staging code/assets/test snapshot, SHA-256 `60a14ec80c6ca774b7ee997a8b322c584f47d071f88c5e213b325dcfd7977421`. Governs the earlier December 9 automated results and decisions 0024–0029. Configured hardware/runtime are not included in this identity.
- **L09:** live folder inventory observed December 9, SHA-256 `04a890541147bef648bac953587a2bc581885523e956e1e2e57dbee1bf669b5b`. Inventory identity only: no new live smoke test or full-suite claim.
- **H17 / H09:** historical November 17 / October 9 reports. Their exact tested source revisions are **UNKNOWN**; dated evidence must not be attributed to S29 or L09 as a fresh run.
- Per-file hashes, inventory scope and historical report provenance are in the [revision manifest](docs/master-evidence-20261209/revision-manifest.json). These content snapshots are not invented Git releases.

| Milestone / feature | Implementation | Verification evidence | Owner acceptance | Promotion / live availability | Governing build / decision; remaining blocker |
|---|---|---|---|---|---|
| M1 foundation overall | Partial | S47 suite: 798 passed in 101.26s (0:01:41); V38 early-window-close defect fixed | H17 general delivered-feature confirmation only | Existing L09 foundation; staged changes pending | S39/L09; F1–F5 below prevent closure |
| M1 desktop/chat, long replies | Implemented | S29 widget regressions; H17 visual checks; original clipping report not reproduced | H17 general checkpoint, no new itemized S29 signoff | Present in L09; no new release qualification | S29/H17; reproduce original clipping on owner's workflow or explicitly resolve its disposition |
| M1 launch/setup/recovery | Source launcher and bounded diagnostics implemented; installer incomplete | S35 recovery; I36 fresh venv/VBS/shortcut; V37 real-model reply, active-chat client exit and pytest-child cancellation | Clean-install/upgrade acceptance absent | Source installation in L09; packaged release absent | S39 / 0039 plus historical I36/V37; controlled, installed-engine (V40) and default-device stream cleanup (V41) passed; server generation, broader device scenarios and acceptance pending |
| M1 knowledge/research | Allowlisted retrieval, source references and bounded HTTPS/GitHub readers | S29 automated tests; H09 retrieval round trip | Broad research quality not accepted | Present in L09; no general authenticated browsing | S29/H09; relevance and factual-quality acceptance |
| M1 curated memory | Store, suggestions, approval, loaded-page Find/Clear and unexpected worker error recovery implemented; saved editing/deletion UX incomplete | S34: full suite and 65 focused checks pass; dialog callback cleanup verified | **OWNER APPROVAL PENDING**; full lifecycle not accepted | Existing limited flow in L09; page search and recovery staging only | S34 / 0031–0034; editing/deletion and itemized lifecycle acceptance remain open |
| M1 conversation archives | Manual save/view/delete and New chat implemented | S29 automated checks | Manual retention policy settled; fresh end-to-end signoff pending | Present in L09; automatic restore absent | S29/H17; continuity decision C4 |
| M1 desktop tools / daily summary | Bounded reads, fixed Notepad launch, manual summary implemented | H09 real allow/deny launch; S29 tool tests | H17 general checkpoint; itemized desktop-action acceptance pending | Limited tools in L09; arbitrary program control absent | S29/H09; explicit supported workflow matrix below |
| Coding: reviewed edits/tests/recovery | Implemented, existing files only | S29 automated checks | H17 general checkpoint; new staged flow not accepted | Legacy workflow in L09; staged hardening not promoted | Decisions 0019/0023; reviewed promotion and recovery validation |
| Coding: hardened autonomous developer | Wired into staged desktop; reliability incomplete | S47 suite; trials 0045–0047, direct-context probe 0048 and four-function comparisons 0049–0050 and controlled retry replay 0051; no dependable construction established, no current full-corpus reliability claim | Not accepted as dependable autonomous developer | Not promoted / enabled live | Decisions 0024–0028; model reasoning and regression generation remain blockers |
| Coding: diagnostic fixes | Readiness, planner error detail and rejection counts implemented | 38 focused checks; included in S29 suite | No separate owner signoff | Staging only | S29 / 0028; included in F3 release review |
| M2 character/display preferences | Blue axolotl, six expressions, three sizes, activity, drag/hide/reset/reduced motion implemented | S29 widget checks; H17 rendered frames; no fresh physical mixed-DPI or sustained profile | Artwork approved; H17 delivered-feature confirmation; full M2 exit not accepted | Existing surface in L09, optional; no new release approval | S29 / 0021–0022; P1–P4 measurements and physical monitor scenarios |
| M3 manual voice foundation | Push-to-talk, draft review, manual speech/stop implemented | H09 physical smoke test; S29 fixture tests; S39/V40 engine shutdown; V41 device shutdown; V42 one intelligible phrase/audible sample; V43 repeated Stop/privacy checks | Historical manual checklist; V42 output sample accepted as clear/comfortable only; full current flow pending | Present in L09; passive listening absent | S29/H09; dated hardware register below |
| M3 voice-command bug fix | Exact normalized phrase matching implemented directly | 96/96 cases; regressions fail before/pass after; S29 suite | Not yet accepted on current physical voice flow | Staging only | S29 / 0029; direct fix is not an autonomous-model success |
| M3 natural conversation | Proposed; automated turn submission/playback not implemented | No end-to-end acceptance | Not approved / accepted | Not enabled | C1; latency, interruption, retention and participant boundaries |
| M4 Twitch | Planned | No integration/session verification | Account/channel and participation mode undecided | Not connected or enabled | C2; scoped session and reconnect/moderation checks |
| M5 video editing | Planned | No editor workflow/export verified | Editor/task/output choices undecided | Not available | C3; first supported video workflow |
| M5 audio editing | Planned | No DAW/editor workflow/render verified | Editor/task/output choices undecided | Not available | C3; first supported audio workflow |
| M6 cross-app autonomy | Read-only grants/activity foundation; general multi-app work absent | S29 boundary tests; no representative multi-app acceptance | Broader initiative/recovery scope undecided | Existing narrow controls only | Decisions 0016/0023; C5 for broader grants; no sandbox implemented |
| M7 everyday release | Partial local source product; packaging/onboarding incomplete | No clean-install/upgrade or sustained everyday release test | Not accepted as finished | No qualified release | F1–F5 and M2–M6 exits; supported-version/resource matrix |
| Optional sports/Discord/home integrations | Sports read-only groundwork exists; other extensions deferred | Historical sports evaluations only; no new acceptance claim | No new extension approval | Existing sports groundwork only | Not on core release critical path |

### Dated voice and physical-hardware evidence

The [October 9 report](docs/master-evidence-20261209/2026-10-09-acceptance-session.md) first records automated checks, then a later same-day user-confirmed 12-step manual checklist. The later follow-up governs that historical session. Device enumeration alone is not microphone/speaker acceptance.

| Check | Actual dated evidence | Current gap / evidence needed |
|---|---|---|
| Microphone capture, draft/send/discard | H09 manual checklist; V41 S39 AudioBox input stream capture/close, no transcription | V42 cued phrase: 11/11 normalized words, zero full-scale samples; draft/send/discard and broader acoustic conditions remain open; H09 device identity unknown |
| Speakers, synthesis and Stop speech | H09 audible playback; V40 real Piper shutdown; V41 S39 Realtek output closed during synthetic tone (0.3389s, one run) | V42 owner confirmed one clear/comfortable sample; V43 three real Piper playback stops passed. Broader quality and statistical performance remain open |
| Mic privacy off and close during capture/playback | H09 checklist; V41 actual default streams closed, workers exited, no retained WAV; devices reopened | V43 privacy-off stops active capture and prevents a new backend call; re-enable works. Unplug/reconnect, alternate devices and sustained scenarios remain open |
| Mixed-DPI / multiple monitors | No physical acceptance evidence identified | Record monitor layout, resolutions, 100/150/200% configurations actually available, unplug/reconnect and taskbar behavior |
| Sustained concurrent load | H17 character sample: 0.016 process CPU seconds over five seconds, roughly 0.31% of one core | Not a 30-minute profile or evidence for streaming/editing; CPU/RAM/VRAM/temperature data missing |
| Conversational latency / recognition accuracy | Historical engine round trip and user smoke test; no statistical latency/accuracy measurements | Capture-to-transcript, model and playback-start timings plus a fixed utterance set; conversational mode itself unimplemented |

The available-device list in H09 included Razer/Realtek and virtual audio routes; it does not establish which pair passed. Current hardware inventory and exact runtime/model versions must be attached to the next acceptance run.

### Evidence history — not current status

The former mixed chronology is preserved in the [pre-reconciliation master snapshot](docs/history/MASTER_PROJECT_2026-12-09-before-reconciliation.md). That archive's original relative references may require the original project layout; do not use its “latest” or “next” wording as instructions.

- **H17: 586 passed / 70.29s** is a November 17 foundation result, not S29. Its handoff includes earlier interrupted coding runs and narrower checks: [retained source report](docs/master-evidence-20261209/2026-11-17-foundation-resumed.md).
- **762 passed / 87.51s** is the December 7 diagnostics revision, finalized December 9, before the three voice regression functions were added. **765 passed / 86.46s** is S29. **771 passed / 92.78s** is S31 after six memory search/layout cases. S32 adds five recovery cases: **775 passed, 1 failed / 94.66s**; not a passing baseline. S33 changes only pytest capture configuration: **776 passed / 105.35s**, with native teardown callback diagnostics retained. S34 adds two lifecycle regressions: **778 passed / 113.45s**; observed teardown errors resolved. December 10 S35 adds four source-launch cases: **782 passed / 94.07s**; application code unchanged. S39 adds three shutdown regressions: **785 passed / 97.40s**, fixing the subsequently discovered V38 early-window-close defect. Counts are not additive.
- The historical 20-fixture comparison completed 12/20 with qwen2.5:14b versus 8/20 with the coder model, before later code changes. The test-first and qwen3.5 pilots each completed 1/4; neither was adopted. An autonomous voice replay passed only 68/96 behavior cases. The later direct fix passed 96/96 and does not change that failed model outcome.
- Full details, negative results and limitations remain in the [dated development record](docs/dev-loop-current-status.md) and [model comparison](docs/development-model-comparison.md). They are history and supporting evidence, not alternate current-status ledgers.

## 5. Milestone execution and acceptance

The product sequence remains foundation → character → natural conversation → Twitch → creator workflows → cross-app autonomy → everyday release. Coding quality is a maintained capability track, not a prerequisite to all character/media progress. **No milestone is currently declared closed.**

Owners below are proposed responsibility assignments: the coding assistant implements and records technical evidence; Tyler makes product decisions, confirms physical experience and approves release/promotion. This document does not assert that a human test has been scheduled or performed. Later-stage choices and numeric targets are **proposed acceptance criteria awaiting agreement**, not silently approved configuration changes.

### M1: concrete close checklist

| Work item | Responsible owner | Current blocker | Measurable close evidence | Itemized signoff |
|---|---|---|---|---|
| F1 build and evidence identity | Coding assistant | Git/release lineage unavailable; live runtime configuration not captured | Named source/config/runtime inventory, verified evidence links and recovery snapshot for the exact release candidate; no contradictory current baseline | **OWNER APPROVAL PENDING** |
| F2 integrated regression and UX validation | Coding assistant; Tyler for physical confirmation | S39 suite and controlled slow voice shutdown passed; current hardware, original clipping scenario and itemized flow checks pending | Same candidate passes fixed full suite plus launch/chat/full reply/context/archive/memory/desktop-action/edit-test-recovery checklist; zero open crash, lost-data, false-success or authority-boundary failures | **OWNER APPROVAL PENDING** |
| F3 promotion and rollback | Coding assistant prepares; Tyler approves concrete diff | Staging is not live; no reviewed promotion package yet | Reviewed file list/diff and backup hashes; apply only approved changes; live smoke test and demonstrated restore on a disposable copy; acceptance record tied to resulting live identity | **OWNER APPROVAL PENDING** |
| F4 source-install usability | Coding assistant | S39/V40/V41 shutdown checks passed for installed engines and default-device streams; I36/V37/V38 remain historical S35 evidence; server cancellation, broader device scenarios and owner acceptance open | Three launch/close cycles; stopped Ollama/missing model/missing dependency yield usable diagnostics; shutdown leaves no owned task process; first-run instructions exercised on a clean test environment | **OWNER APPROVAL PENDING** |
| F5 acceptance ledger | Tyler accepts; coding assistant records | H17 broad confirmation cannot stand in for S29 feature signoff | Itemized accepted/deferred/rejected entries with build/date and evidence; any excluded feature explicitly removed from this checkpoint's release claim, not silently marked passed | **OWNER APPROVAL PENDING** |

**Every F1–F5 criterion has OWNER APPROVAL PENDING; H17 general acceptance is not itemized signoff. M1 closes only when F1–F5 have evidence and approval on one named release candidate.** A new test count, general “features tested” statement or archived failed benchmark cannot close it. Reliable unattended coding is an open capability gate; M1 may ship reviewed coding only if that limitation is explicitly accepted.

### Product-ready exits for later milestones

| Milestone | Proposed minimum exit | Blocking decision / owner |
|---|---|---|
| M2 character | Six states match real events; 20 show/hide/resize/move/restart cycles preserve chat/drafts; physical two-monitor move/unplug/reconnect and available mixed-DPI combinations keep controls reachable; 10 interruption/close trials have no late speech or stranded animation; meet P1–P4 | Coding assistant measures; Tyler confirms display/interaction. Unsupported monitor configurations must be listed, not inferred as passing  **OWNER APPROVAL PENDING**; itemized criteria below |
| M3 conversation | Approved mode completes 30 fixed spoken turns; at least 27 transcripts preserve intended meaning; 10 stop/mute/interruption cases and all retention checks pass; meet P2/P5 on named devices; no unapproved tool action | C1/C4; coding assistant + Tyler physical acceptance  **OWNER APPROVAL PENDING**; itemized criteria below |
| M4 Twitch | One approved test channel/session: 30 scripted chat events including untrusted instructions and moderation cases; zero PC actions from chat, zero duplicate/stale sends across 3 reconnects; pacing and mute conform to C2 | C2; Tyler selects identity/channel and authorizes any public send |
| M5 creator workflows | In each chosen editor, 3 representative tasks produce reopenable editable projects and reviewed exports, unchanged original media hashes and recoverable failures; supported versions and output checks recorded | C3; Tyler supplies success brief, coding assistant verifies artifacts |
| M6 cross-app autonomy | 10 bounded representative tasks in the approved app matrix: all effects logged, at least 9 correct task outcomes, zero unauthorized effects; pause/cancel/restart tests prevent automatic replay and show unresolved effects honestly | C5; authorize scope before implementation, then owner accepts evidence |
| M7 everyday release | Clean install, update and rollback pass on named Windows/runtime versions; 3 consecutive one-hour normal-use sessions meet approved budgets, with no crash/data loss or unreported failure; support matrix and onboarding match reality | All core exits; owner approves release candidate |

### Itemized M2/M3 acceptance markers

Each row is a separate acceptance item. **OWNER APPROVAL PENDING** means the criterion
and its candidate-specific signoff have not been approved; H17 artwork/general-feature
acceptance cannot fill either field. Record an explicit approver/date/build/evidence
reference for each item before changing its marker. Proposed numerical targets also
require criterion-version approval before becoming gates.

| Item | Criterion | Itemized signoff |
|---|---|---|
| M2.1 | Six character states match actual events; no fabricated listening, speech or success state | **OWNER APPROVAL PENDING** |
| M2.2 | 20 show/hide/resize/move/restart cycles retain chat/drafts and reachable controls | **OWNER APPROVAL PENDING** |
| M2.3 | Physical two-monitor move/unplug/reconnect and available mixed-DPI configurations pass; unsupported configurations listed | **OWNER APPROVAL PENDING** |
| M2.4 | 10 interruption/close trials show no late speech or stranded animation | **OWNER APPROVAL PENDING** |
| M2.5 | P1, P2, P3 and P4 meet their approved profile-specific thresholds | **OWNER APPROVAL PENDING** |
| M3.1 | C1 mode/data-flow scope approved and implemented on the named candidate | **OWNER APPROVAL PENDING** |
| M3.2 | Per quiet/noisy condition, 30 fixed turns complete and at least 27 preserve intended meaning | **OWNER APPROVAL PENDING** |
| M3.3 | 10 stop/mute/interruption trials, all retention checks and zero unauthorized actions pass | **OWNER APPROVAL PENDING** |
| M3.4 | P2/P5 meet approved latency thresholds on the named physical devices | **OWNER APPROVAL PENDING** |
| M3.5 | Owner confirms physical conversation experience with dated, itemized build-specific evidence | **OWNER APPROVAL PENDING** |

### Proposed performance/resource budgets (not measured results)

Approve or adjust these on the owner's actual PC before treating them as release gates. Record hardware, Windows/audio/monitor configuration, model and quantization, context, app hashes, warm/cold state, workload and raw samples. Report median/p95 and sample count; do not replace physical observations with fixtures.

| ID | Measurement / proposed threshold | Test procedure |
|---|---|---|
| P1 startup / idle character | Warm launch to interactive controls ≤5s; cold ≤10s; idle character incremental CPU ≤2% of one core and RAM ≤150 MiB | 5 warm + 3 cold launches; paired 30-minute visible/hidden samples at each size; app process memory separate from model runtime |
| P2 controls / interruption | UI acknowledgement p95 ≤200ms; speech stop p95 ≤500ms; capture-stop acknowledgement ≤500ms | At least 30 actions; 10 active-speech/capture trials, including immediately after start; log actual device stop separately from acknowledgement |
| P3 background stability | No crash or stranded callbacks; app RSS growth after warm-up ≤50 MiB over 30 minutes; no continuing character-animation callbacks while hidden | 30-minute idle and 30-minute active sessions with show/hide and size changes; exclude intentional retained conversation data from leak interpretation |
| P4 concurrent resources | During the chosen editor/stream workload: no OOM; highest sampled total physical RAM and dedicated VRAM use ≤90%; companion increases measured foreground p95 interaction latency by ≤10% | Paired runs with/without companion, same model/context and workload; keep model CPU/RAM/VRAM separate; if hardware cannot satisfy, revise supported workload before release |
| P5 voice latency | Capture end → draft p95 ≤3s; warm submitted turn → first audible response p95 ≤10s; no queued late response after mute | 30 fixed turns per condition on selected input/output, quiet and representative background-noise conditions; break down transcription, model, synthesis and playback |

### P1–P5 execution contract — release gates blocked until completed

**OWNER APPROVAL PENDING for P1, P2, P3, P4 and P5 individually.** The [draft qualification
protocol](docs/performance-qualification/PROTOCOL.md) defines exact timing events,
fixtures, conditions, units, p95 calculation, failure/timeout handling and a recording
contract. It is a specification, not a running measurement harness or test result.

Read-only observation on December 9: **Windows 11 Home 64-bit, build 26300.9974
(DisplayVersion 26H2); Python 3.13.15; CustomTkinter 6.0.0; Ollama client 0.40.13;
numpy 2.5.3; sounddevice 0.5.6.** The inspecting process resolves chat config to
llama3.2:latest, 30-second HTTP timeout, context/keep-alive unset. The protocol pins
the local model manifest and existing voice artifact hashes; this does not select
or load a model. Ollama server version, active model digest/effective context,
selected audio devices, voice executable versions and the exact foreground app/project
are **UNKNOWN or unselected**, so the profile is not eligible for release qualification.
Runtime and device identities must come from the actual test launch, not this observation.

Provided inputs include 30 exact utterances (run once per quiet/noisy condition),
a deterministic character-state schedule, a foreground-workload template, raw-sample
CSV headers and a result JSON template. Missing WAV/noise assets, response template,
foreground app steps or resource collectors are explicit blockers. Finish and hash
them before any gate run; do not silently replace them with an easier workload.

Every run must record environment/source/fixture hashes, criterion revision and
owner approval, raw sample/event paths and hashes, exact comparisons, sample counts,
failures and physical signoff. Measurement status is NOT_RUN/BLOCKED/INCOMPLETE/PASS/FAIL;
release_gate_result stays BLOCKED without required approval or evidence. A measured
PASS does not imply owner acceptance. Retain timeouts/invalid runs; no cherry-picking
or automatic rerun-until-pass. The evidence bundle includes the protocol and fixture/
record templates; no performance or physical test was executed for this update.

### Supported application/workflow matrix

This lists actual support scope, not universal compatibility. Versions/hardware not evidenced below are UNKNOWN until F1 records them.

| Application / surface | Existing tested scope | Not currently supported / next qualification |
|---|---|---|
| Windows desktop / CustomTkinter | Local source UI, automated widget and process-lifetime tests | No general Windows-version, mixed-DPI or clean-install certification |
| Ollama | Local chat/model list and bounded coding requests | Model-specific task quality remains limited; no default switch from unsuccessful pilots |
| Whisper.cpp / Piper | Manual voice adapters, historical physical smoke test | No current measured conversational latency or passive conversation mode |
| Notepad | Allowlisted launch/decline and manual daily-summary flow | No general editor automation; exact installed version not recorded in H09 |
| File/process/service interfaces | Approved read-only operations | No arbitrary OS mutation or unrestricted shell authority |
| Twitch | None implemented | One-channel controlled session after C2 approval |
| Video editor / audio editor | None implemented; products/versions unselected | Select existing installed tools and concrete tasks through C3; no assumed compatibility |

## 6. Architecture direction and reuse

The existing modular foundation should support the broader experience:

```text
Character + desktop controls + text/voice + Twitch events
                            |
                     Companion Core
       conversation/personality context, tasks, policy, activity
                 /             |              \
        Memory & retrieval   Typed tools    App/service adapters
                            |
                 Replaceable model runtime(s)
```

This is a responsibility map, not a claim that all components exist. Interfaces share the Core; an avatar, chat event or voice request must not bypass task policy. Separate conversational input from authority to act. Keep models, rendering, audio and application adapters replaceable.

Prefer supported application APIs or scripting when practical, with bounded accessibility/visual interaction where needed. Choose the technique per workflow after inspecting the actual application. The first character renderer uses native Tk under decision 0021; no universal computer-control engine or new model strategy is selected by this plan.

Prior projects such as AXO TV ASSISTANT, Multi Platform Assistant, Desktop Companion V1, Axo Engineer V1 and Sports Model V4 are possible references or integration sources. Availability and suitability must be checked before reuse; do not assume they are installed, merge them blindly or let their separate roadmaps redefine this product. See the [project inventory](docs/project-inventory.md) and [architecture](docs/architecture.md).

## 7. Decision templates before new capability work

These are proposals, not requests to approve everything now. Each decision record must capture selected option, scope, exclusions, identity/files/devices, acceptance targets, approver/date and governing build. Existing manual retention and authority choices remain effective until explicitly changed.

| ID / decision | Options and proposed default | Safeguards / required details | Explicit approval point |
|---|---|---|---|
| C1 listening and spoken turns | Keep manual draft/send/speak (current default); optional session-only click-to-talk auto-submit/auto-speak (proposed next slice); passive listening deferred | Off each launch; mic/mute/stop distinct; temporary audio deleted; no speaker identification or new authority; choose devices/voice and P2/P5 targets | Tyler approves changed submission/playback behavior before implementation; physical session acceptance before claiming delivery. [Existing proposal](docs/natural-conversation-milestone.md) |
| C2 Twitch participation | Read-only observation first (proposed default); reviewed replies next; bounded autonomous replies only after acceptance | Choose account/channel and test vs public audience; propose ≤1 reply/20s with no delayed backlog, discard pending sends on disconnect/mute, reconnect without duplicates; chat cannot grant PC access; choose retention/moderation rules | Approve account connection and data retention before connecting; separately authorize reviewed or autonomous public sends and pacing before enabling them |
| C3 creator workflow | Use already-installed editor with supported API/script path first (proposed default); accessibility control if no suitable API; installing/selecting a new product is a separate choice | Select one video and one audio app/version. Initial proposed briefs: a 30–60s clip with 3 cuts and captions; a 30s audio trim/fade export. Confirm exact brief, originals/output folders, formats and quality criteria; work on copies, hash originals, no overwrite/publication by default | Tyler selects applications and briefs before integration; approve write scope for copies/exports before execution and review artifacts before any publishing |
| C4 continuity / memory | Keep manual archives and explicit memory approval (current default); optionally restore a selected saved conversation at startup; automatic archival deferred | Preview what is restored; never restore an execution grant or replay an interrupted action; choose retention/deletion and private-versus-stream data boundaries | Approve any automatic persistence or restoration before implementation; verify deletion/restart behavior before acceptance |
| C5 initiative / broader autonomy | User-started bounded work remains default; propose one-app, one-task grants before any multi-app initiative | Existing coding limit remains 3 rounds/20 minutes. Proposed new-app pilot: ≤10 actions/10 minutes, named app and files, pause/cancel and stop-on-uncertainty; credentials, destructive actions and publishing excluded; interrupted effects require reconciliation | Approve grant design and specific scope before new action capability; accept isolated pilot evidence before expanding authority. Sandbox/isolation design remains separately undecided |
| C6 personality / release budgets | Keep approved axolotl art and existing manual voice; select name/personality/voice later; use P1–P5 as draft targets | No implied emotional inference or sentience claim; choose supported hardware/workload and packaging/update approach; measure before changing runtime/models | Tyler approves character identity changes and performance/support targets; any model/security/architecture change gets its own concrete decision |

## 8. Definition of a finished product

The end goal is reached when the owner can use the companion as an everyday desktop presence and assistant, with these observable outcomes:

- The 2D character is expressive, stable and unobtrusive, with a recognizable personality across interactions.
- Text and voice conversations feel coherent and responsive; listening, interruptions and quiet mode work predictably.
- Approved memory improves continuity and remains understandable, correctable and removable.
- Twitch participation works in the configured setting without flooding chat or confusing audience messages with user authority.
- Representative video and audio tasks produce useful, reviewable results in supported software.
- Coding and other declared application capabilities pass realistic task checks; unsupported work is described honestly.
- Authorized multi-step tasks proceed with limited supervision, verified outcomes, visible progress and effective stop/takeover/recovery controls.
- Setup, routine operation, errors, updates and data management are usable without a developer standing by.
- Performance is acceptable during the owner's real workflows, and the supported feature/application matrix matches tested behavior.

A successful chat demo, a high test count or a polished window alone does not establish this outcome. “Finished” means a dependable version of the core experience with explicit supported workflows; expanding to more programs can continue afterward.

Training a foundation model, proving sentience, universal compatibility on day one, automatic ingestion of the whole PC and an initial public multi-user service are outside this delivery scope.

## 9. Keeping this plan authoritative

[Decision 0020](docs/decisions/0020-autonomous-desktop-character-vision.md) preserves the wider vision. The approved bounded coding workflow remains governed by 0019/0023; this revision changes documentation structure, not runtime permissions or implementation scope.

- Update section 4 for current state; put dated run narratives in the supporting development record. Never leave a second “latest” suite count elsewhere in this file.
- Every verification/acceptance/promotion claim needs scope, date, build identity and evidence. Unknown source revisions remain UNKNOWN, not inferred from a nearby test count.
- Change the build manifest after implementation changes; do not silently attach new results to S29. Keep model-task success separate from unit tests and direct coding-assistant fixes.
- Close milestones only against the selected checklist; list exclusions and blockers explicitly. Owner confirmation is limited to the features actually reviewed.
- Record numeric threshold and future-mode approvals before treating the draft proposals as committed release gates or permissions. No future capture, posting, persistence or application control is activated by this document.

### Evidence access and portability

Essential outcomes, limits, dates and acceptance gaps are included above so this master can be read alone. A standalone master cannot independently prove a test run or decision; hashes identify content, not a signed release or proof of execution.

The [revision manifest](docs/master-evidence-20261209/revision-manifest.json) identifies source snapshots and the two historical handoffs copied verbatim from the live project's notes. Selected primary evidence: [default-device shutdown qualification](docs/decisions/0041-default-audio-device-shutdown.md), [device identities](var/audio-device-shutdown-20261210/devices.json), [installed-engine qualification](docs/decisions/0040-installed-voice-engine-shutdown.md), [engine identities](var/voice-engine-qualification-20261210/assets.json), [S39 full suite](var/voice-shutdown-fix-20261210/full-suite.txt), [voice-shutdown fix](docs/decisions/0039-wait-for-voice-shutdown.md), [V38 shutdown failures](var/remaining-shutdown-20261210/checks-verified.txt), [shutdown findings](docs/decisions/0038-remaining-shutdown-findings.md), [real-model/shutdown decision](docs/decisions/0037-real-model-and-active-shutdown.md), [real chat results](var/real-model-shutdown-20261210/real-chat-results.json), [active-work checks](var/real-model-shutdown-20261210/active-work-final.txt), [fresh installation decision](docs/decisions/0036-fresh-install-launcher-qualification.md), [fresh-environment checks](var/install-qualification-20261210/fresh-environment-tests.txt), [VBS/shortcut results](var/install-qualification-20261210/launcher-results.json), [S35 full suite](var/startup-qualification-20261210/full-suite.txt), [source-launch qualification](docs/decisions/0035-source-launch-qualification.md), [launcher identities](var/startup-qualification-20261210/launch-identities.json), [S34 full suite](var/widget-teardown-20261209/full-suite-final.txt), [S34 UI cases](var/widget-teardown-20261209/ui-subprocess-cases.txt), [callback cleanup decision](docs/decisions/0034-widget-callback-teardown.md), [S33 full suite](var/tcl-startup-investigation-20261209/full-suite.txt), [capture decision](docs/decisions/0033-tcl-test-capture.md), [S32 full suite](var/memory-worker-recovery-20261209/full-suite-after-mapping.txt), [S32 focused checks](var/memory-worker-recovery-20261209/focused-after-mapping.txt), [recovery decision](docs/decisions/0032-memory-worker-recovery.md), [S31 full suite](var/memory-page-search-20261209/full-suite.txt), [page-search decision](docs/decisions/0031-memory-page-search.md), [S29 full suite](var/voice-command-fix-20261209/full-suite.txt), [96-case voice acceptance](var/voice-command-fix-20261209/acceptance.json), [diagnostics suite](var/developer-reliability-three-20261207/full-suite.txt), [voice fix decision](docs/decisions/0029-exact-voice-command-matching.md), [diagnostic fixes decision](docs/decisions/0028-developer-diagnostics.md).

[Documentation reconciliation decision](docs/decisions/0030-master-status-reconciliation.md) records this restructuring. A companion evidence ZIP beside the master includes this master and its directly linked local evidence/documents with a checksum manifest. It is a selected evidence bundle, not the whole repository; nested links inside copied reports can still refer to files outside that bundle. When sharing only this file, attach the bundle if independent inspection is required.

**Next execution direction:** prioritize the project handing ongoing construction to its own bounded development loop. The requirement-ledger and independent-verification path is now connected and fixture-verified in S44; initial real-task evidence is in decision 0045. S46 adds bounded repair reads and exception-first feedback; S47 removes schema-validated unchanged edits. Reruns are recorded in 0046/0047. V48 also found failures with source supplied directly. V49 now demonstrates small-function capability, with wrong test expectations a major blocker. V50 additional test-generation guidance did not improve completion and was withdrawn; staging remains S47. V51 completed that controlled retry replay: both attempts changed correct source to follow wrong tests, and one review-ready candidate failed hidden preservation checks. Next evaluate explicit preservation requirements with independently authored behavior checks before changing the retry/verifier workflow or increasing task size. Failure feedback delivery alone is insufficient; keep the existing gates and reviewed-promotion boundary. Address remaining observed failures while preserving repository scope, permissions, model, command profile, limits and reviewed-promotion boundary. Require repeated real task evidence—including candidate diffs, test and requirement results, retained recovery artifacts and independent human review—before describing autonomous construction as working. The existing loop's historical one-task evidence is incomplete and is not sufficient. No live promotion is part of this direction. F2/F4, F1–F5 and the broader product roadmap remain active but lower priority. Natural conversation, Twitch and creator workflows remain in scope and are not activated by this reprioritization.
