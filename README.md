# Moving a brokerage account between two firms, end to end

I spent two months on a financial services operations team at a large enterprise software company, and the thing I was asked to build at the end of it was an application from scratch, running on a live instance, for ACATS, which is the industry process for moving a customer's brokerage account from one firm to another.

The deadlines in it are real. FINRA Rule 11870 gives the delivering firm one business day to validate or reject, and about three to complete it once validated, so a transfer that fails validation has to stop dead at that point and the case has to close as rejected with a reason attached, which means the workflow needs a genuine branch rather than a happy path with a form on the end.

That branch is where most of my time went.

I came in with no strong TypeScript and two months to work with, where the usual internship there runs six, and I had spent the first few weeks building AI agents on the platform the older way, by hand in the low-code designer, right up until the team changed how it builds software underneath me.

Company, product and internal identifiers are out of this, and so are people's names. The engineering is as it happened.

![Architecture of the account transfer app](./account-transfer-architecture.png)

## What was changing

Features now get written as declarative TypeScript in a repo, compiled to the platform's metadata format and installed onto an instance, and the markdown design docs in the repo, requirements and data model and security and architecture, are supposed to be the source of truth rather than the screens you click through. A coding agent with the platform's skills loaded does most of the typing.

I was the human in that loop. Someone had to decide what it should build, catch it when it built something plausible and wrong, and prove the result on a running system instead of in a file diff.

## What was built

I picked ACATS because the regulation's lifecycle maps almost one to one onto the platform's case model, and because the financial services core shipped the investment tables underneath it but no servicing app for transfers, so there was a real gap rather than a demo to rebuild.

| Piece | What it is |
|---|---|
| Case table | Account Transfer Case, extending the platform's base case table. Control number, delivering firm, receiving firm, total transfer amount |
| Task table | Account Transfer Task, extending the base task table. `validation_decision`, validated or rejected, and `rejection_reason` with four values that are mandatory only when rejected |
| Script includes | The platform's three-layer pattern, data access and service and action utility, once for the case and once for the task, plus a constants include |
| Roles and ACLs | Five scoped roles, admin and agent and viewer and connector and contributor |
| SLAs | Two, validation within one business day and settlement within three, both riding the platform's holiday-aware business-day schedule instead of wall-clock time |
| Service definitions | One customer-facing request for a full account transfer, and three hidden task-level definitions underneath it |
| Playbook | Four lanes, Initiation, Validation and Review, Settlement, Completion, with a branch that closes the case as rejected and skips the last two |

## Why it was hard

Four things, and they got worse in this order.

The process has a real branch. Any workflow engine will do the linear version, and making the negative case correct is the actual work, which is why most of the debugging happened there.

The deadlines are business days. Finding the holiday-aware schedule, and working out which of the out-of-the-box schedules was the right one, took longer than the SLAs themselves took to build.

The toolchain was new for everyone. Deploy semantics are not documented where you would look, the older layers have thin support in the AI-facing skill set, and the people who own the toolchain are learning it at the same time as the interns, so some of my debugging was really archaeology.

And the platform's access model. Cross-scope table access, conditions that only accept one query syntax, case-versus-task field inheritance. Each one is reasonable on its own and together they will eat a day.

## How it was built

Two sessions, deliberately apart. One is the coding agent, with the platform and domain skills loaded, editing the TypeScript source, and the other is me reviewing, which meant deploying what it produced, looking at the live instance, checking it against the runbook and the domain standard, and then letting it go further or sending it back.

```
build -> deploy -> verify on the live instance -> review -> proceed
```

The verify step is not ceremony. Almost every bug below only exists at deploy time or in the platform's behaviour, and the source looked correct every single time.

Order mattered, because the playbook depends on everything else existing first, so it went tables, then roles and ACLs, then script includes, then SLAs, then service definitions, then form views, and the playbook last and in phases.

### The first pass was eighty percent right, in a specific direction

Competent and consistently wrong the same way. It named the case table as though it held a case record rather than a service record, it extended the task table from the wrong parent, it modelled the delivering and receiving firm as references to a financial institution table when they are plain strings holding a firm name or a clearing number, it named the script includes after the domain and dropped the action utility layer entirely, and it put the validation decision and the rejection reason on the case instead of the task.

None of that crashes. Each one produces an app that is subtly not this platform's app, and every one of them is the same error, which is that it did not check the domain standard or the dependency tables before generating, and instead read the requirement shallowly and filled the gaps plausibly.

Which is the argument for the reviewer seat, and also the argument for giving the agent better context, because it had the requirement and it did not have the house style.

## The five bugs

Each one: what I saw, what I thought, what it actually was.

### Edits that deployed and never landed

I corrected an SLA's schedule reference in the source and redeployed, and the instance still showed the old placeholder with a banner saying the schedule had no active entries.

I decided this was an API limitation, that the record-creation call only inserts and never updates, which was half true and useless.

The normal deploy is a delta install. It skips records that already exist on the instance, so any field change after the first deploy of that record silently never lands and nothing warns you.

The fix is to deploy with the SDK's full-reinstall flag, which uninstalls the app and reinstalls from the build package so the instance is guaranteed to match the source.

This is the most broadly useful thing I found and it is not in the docs where you would look for it. It caused one bug outright and hid two others, so I spent real time debugging code that was never on the instance in the first place.

### "Missing required fields" on a mapping that was plainly there

The designer showed "Missing required fields" and an empty field mapping on several create-record and update-record activities, even though the mappings were written in the source.

Because the mapping read correctly in the source, I went looking for a deploy problem instead of a content problem.

The designer validates every field name in a mapping against the target table, and one invalid name makes it reject the whole block, show it empty and never say which name. Mine were a case-only field mapped onto a task, where the task inherits a differently named field from the base task table, a whole record passed to a reference field that wants only the record's id, and a value string ending `state=4` where the action wants `field=value` pairs terminated with `^`.

The fix is to correct each name and format, and the durable part is the rule itself, because one bad field name blanks the entire mapping, and once I knew that, later occurrences took seconds instead of minutes.

### Cross-scope create refused

Creating a transfer case from the customer-facing workspace was refused, a write to one of my tables from another application's scope, refused under the table's cross-scope access policy. One early sighting of that error was a red herring, because I had forgotten to activate the playbook, and with the playbook active the real refusal appeared.

Three fixes went in, all deployed with confidence, none of them the mechanism. Cross-scope privilege records, which govern scripted API calls between scopes and have nothing to do with table create. The agent then generated eighteen of those records across three scopes and I approved every one of them, with no effect. Then setting the table definitions to be publicly accessible, which deployed after a full reinstall because of the delta-install bug and did nothing, because the SDK already defaults table access to public.

The table definition's `actions` array decides the create, read and update access flags the platform stores on the table metadata, so with no `create` in that array the SDK emits a create-access flag of false, and that flag is the gate.

One line per table:

```ts
actions: ['create', 'read', 'update']
```

Then a full reinstall. Cross-scope creation worked immediately, and I deleted the eighteen privilege records and the public-access property, because both were the wrong mechanism and would have been permanent noise in the codebase.

This was the most expensive bug in the project and almost all of the cost was the confidently wrong fixes, mine included.

### Playbook conditions that were never evaluated

On the happy path the case walked all four lanes but its state stayed "New", and Settlement was skipped entirely, so it went Initiation, Validation, straight to Completion.

I added routing activities to set the state explicitly, one to work-in-progress on approval and one to closed-complete at the end, with conditions written as small JavaScript expressions. The happy path worked, which looked like success, and the rejection path still fell through to closed-complete.

A playbook activity's run condition only evaluates the platform's encoded query syntax. It does not support a JavaScript prefix, and when you give it one it does not error, so the condition never matches and the activity is skipped, which meant every state gate I had written was dead code.

Three parts to the fix. Stop asking the playbook to compute state, so an after-trigger business rule on the task table fires when `validation_decision` changes, calls the task's action utility and sets the parent case state, validated to 2 and rejected to 4, and the after-trigger timing guarantees the state is committed before the playbook evaluates the next activity. Rewrite every activity condition as an encoded query. And tighten the lane conditions from "not rejected" to "state is 2", so Settlement and Completion block both on a rejection and on no decision yet.

### `getPreviousValue()` inside an after business rule

With that fixed, the rejection branch correctly skipped Settlement and Completion, but the case still showed "New" instead of closed-rejected, and the business rule was firing, so the case was simply never touched.

I do not have an interesting false start for this one. The code looks reasonable on review, which is exactly why it took a while to see.

In an after-trigger rule the previous value of a field is the value already committed, so `getPreviousValue()` returns the same thing as `getValue()`. My method opened with a guard that returned early if the decision equalled its previous value, which was therefore always true, so the method returned on its first line and the update at the bottom never ran.

Delete the guard. The rule's filter condition already guarantees the field changed.

After that the rejection path closed the case correctly and both paths were verified end to end.

### The state machine, as built

| Code | State | Meaning |
|---|---|---|
| 1 | New | Case created |
| 2 | Work in progress | Validation passed, the last two lanes are allowed |
| 3 | Closed complete | Settled and completed |
| 4 | Closed rejected | Validation failed, the last two lanes never run |
| 7 | Cancelled | Terminal |
| 10 | Open | Validation and review, where the validation SLA clock starts |

Only one actor moves a case between 2 and 4, which is the business rule, and the playbook only reads state. Splitting it that way is what made the branch debuggable.

## Steering the agent

My early prompts asserted a theory and an instruction, the fix is X, and the agent implemented X correctly even when X was wrong. Eighteen privilege records are what that looks like.

When I switched to describing the symptom, what I had already ruled out and where to look, it diagnosed the real cause more reliably than I did, because prescribing turns a good diagnostician into a fast typist.

What I report is a symptom rather than the bug. An editable state dropdown, a stray Skip button, a raw field showing on a form, each one was a visible edge of a structural choice and each was tempting to patch directly, and patching the symptom leaves the structure wrong and the next symptom arrives a day later.

For structural problems one overview prompt beats five narrow ones, because narrow prompts get narrow fixes that re-entrench the same flaw from five directions.

And false confidence is symmetric. The agent deployed eighteen useless records without doubting itself, and I asserted a table-access theory and a deploy-API theory with equal confidence and both were wrong. The only discipline that worked was the same on both sides, which is to check against the running system and say "I think" when you mean it, and every platform fact I took from memory instead of probing for was a fact I had to check anyway.

A coding agent is only as good as the context you give it. Its first pass was eighty percent right because it had the requirement and not the house style, and the gap between a plausible app and this platform's app is the domain standard, which has to live in the prompt or the skill rather than in the reviewer's head.

## Where it ended

The app builds from source and installs onto a clean instance. The playbook is active, four lanes, no designer errors, a full transfer walks all four and closes as closed-complete, and a transfer rejected at validation skips Settlement and Completion and closes as rejected. Both SLAs are live, there are no privilege records and no public-access properties, and one line of table configuration is doing the work.

If I were handing this to the next intern, the three things I would want changed in the toolchain are a warning when a delta deploy skips a changed record, a loud failure on an unsupported playbook condition instead of a silent skip, and a pre-deploy check that every mapped field exists on the target table.
