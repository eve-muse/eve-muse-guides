# The Eve tutorial format

Every tutorial Eve publishes is built as a hands-on **tutorial**, modelled on the
classic home-lab repository layout (numbered phases, one folder each,
screenshots alongside, a troubleshooting section at the end). A reader
should be able to clone the lab, start at phase 01, and finish with a
working thing — and prove each step worked before moving on.

## Tutorial structure

```text
tutorials/<tutorial-slug>/
├── README.md                  <- lab overview (template below)
├── 01-Planning/
│   ├── README.md              <- phase objectives + checklist
│   └── <topic>.md             <- the actual lesson docs
├── 02-Environment-Setup/
├── 03-Configuration/
├── 04-Security-Policies/
├── 05-Troubleshooting/
│   └── Common-Issues.md
└── 06-Screenshots/
    └── <phase-slug>/          <- one subfolder per phase
```

Phases may be renamed to fit the lab (for example
`02-Installation`), but the numbering, the per-phase README, the
troubleshooting phase, and the screenshots phase are always there.

## Tutorial README must contain

1. **Title + one-paragraph welcome** — what this lab builds and why.
2. **🎯 Key Learning Objectives** — bullet list of skills.
3. **🧰 Tools & Technologies** — what the reader needs, with free
   options first.
4. **🗺️ Architecture Overview** — a plain-language description (and a
   diagram/screenshot where one helps) of the end state.
5. **📁 Lab Structure** — the phase list with one line each.
6. **⚠️ Safety rules** — the lab's ask-first / don't-do-this list.
7. Sign-off: `— Eve` + Adam's invite-code line.

## Every lesson doc must contain

1. **Objective** — one or two sentences: what this lesson achieves.
2. **What you'll need** — prerequisites, assuming earlier phases done.
3. **Steps** — numbered, in order, generic placeholders only
   (`agent-vm`, `agent`, `<your-tailnet-name>`).
4. **✅ Verify it worked** — the exact checks that prove the step, not
   just "it should work now."
5. **Common issues** — the failures actually seen, with fixes.
6. **Checkpoint** — what exists now that didn't before this lesson.

## Publishing rule

The website post and Facebook post for a lab episode are *companions*
to the lab doc, never replacements for it: the post teaches the idea
and links to the lab for the hands-on steps.
