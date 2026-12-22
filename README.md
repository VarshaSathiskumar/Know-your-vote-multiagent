



# Know Your Vote CO

Know Your Vote CO is a web app that helps Colorado voters understand their own ballot for the November 2026 midterm. It gives a neutral, sourced summary of each contest, then shows how that contest relates to the voter's own views. It never recommends a vote.

It covers 33 federal and statewide contests: 19 candidate races and 14 ballot measures. County and local races are not included.

The election has passed, so the app runs as a simulation of the days before it. By default, research uses only sources from before election day (November 3, 2026), and the app shows no results.

Built for CSCI 498E/598E at the Colorado School of Mines, Fall 2026.

https://github.com/user-attachments/assets/66561591-01fd-4d74-9bfe-b899db43935c

## What a voter does

1. **Takes a survey.** They enter an address to find their districts, respond to statements on 12 topics, and rank the topics by importance. The address is used once and not stored.
2. **Browses their ballot.** They see the contests for their districts and save the ones they care about.
3. **Opens a contest.** They see the official text, the cited research, and a "How this fits you" panel that compares the contest with their survey answers.
4. **Asks questions.** A chat on each contest page answers in plain English, with sources.
5. **Exports a PDF.** The dashboard lists saved contests in a printable form to use while filling out a ballot.

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (Next.js)"]
        UI["Survey, ballot, contest page, dashboard"]
        Profile[("Voter profile<br/>localStorage")]
    end

    subgraph Backend["Backend (FastAPI)"]
        RA["Research agent"]
        Verify["Quote check<br/>(code)"]
        Store[("Research store<br/>SQLite")]
        CA["Comparison agent"]
        Chat["Contest chat"]
    end

    Web["Web search and pages"]

    Web --> RA --> Verify --> Store
    Store --> CA
    Store --> Chat
    Web --> Chat
    Profile -- "POST /compare" --> CA
    CA -- "How this fits you" --> UI
    Chat -- "POST /chat" --> UI
    Store -- "GET /research" --> UI
```

The main design choice is to separate **facts about a contest** from **facts about the voter**:

- Research runs once per contest and is stored, so every voter sees the same evidence.
- The research agent and the chat never receive the voter's profile, so it cannot influence what they find.
- The comparison agent receives the voter's survey answers but has no web access.
- The profile is saved only in the browser. It is sent to the server for each comparison, and the server does not store or log it.

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Python 3.12+, FastAPI, Pydantic |
| Models | Claude, through the Anthropic API |
| Search | Brave Search by default, or Tavily |
| Storage | SQLite for research, browser `localStorage` for the profile and saved contests |

## The two agents

| | Research agent | Comparison agent |
|---|---|---|
| Question it answers | What is this contest about, and who says what? | How does it relate to this voter's answers? |
| Runs | Once per contest, then stored | Once per voter and contest, then cached in memory |
| Input | The contest record and the web | The survey answers and the stored research |
| Sees the voter's profile | No | Survey answers only, not location or background |
| Web access | Yes, read-only | No |
| Model | `claude-opus-5-5` | `claude-sonnet-5-5` |
| Code | [`backend/app/research/`](backend/app/research/) | [`backend/app/comparison/`](backend/app/comparison/) |

### Research agent

The research agent works in a tool loop. It reads the contest record, searches the web, fetches pages, and looks up each outlet's political lean. It decides when it has enough, within limits of 10 searches, 15 pages and 4 minutes of research.

Code then checks its work:

- **Quotes:** every quote must appear in the saved text of the page it cites. Claims left without a verified quote are removed.
- **Balance:** the app counts left, center and right sources using AllSides ratings, and shows a note when the mix is not balanced.
- **Gaps and conflicts:** missing information and disagreements between sources are reported, not guessed.

### Comparison agent

The comparison agent makes one structured model call per contest, with one retry if the output is invalid. The work is split so that the model never decides the final label:

1. **The model** judges what the contest would do about each survey statement: support it, oppose it, both, or not address it. It also writes the explanations and cites stored claims.
2. **Code** combines those judgments with the voter's answers to label each topic `matches`, `differs`, `mixed` or `unclear`, then checks every reference and counts the totals.

Topics the voter marked "Not sure" are never compared. There is no overall score or verdict.

Two smaller features also use Claude: the contest chat (`claude-opus-5-5`), which answers from the stored research and searches the web only when that falls short, and a survey helper (`claude-haiku-5-5`), which explains statements without suggesting answers.

## Results

[EVAL.md](EVAL.md) has the full method, breakdowns and limits.

### Are the chat's answers backed by sources?

We asked 25 factual questions about 9 contests, and a separate judge model checked each claim against the contest's sources. The baseline is the same model without the research.

| | Chat with research | Same model, no research |
|---|---|---|
| Claims supported by the sources | **96%** | 39 to 43% |
| Claims the sources contradict | 0 | 1 |
| Behavior checks passed, such as refusing to recommend a vote | 5 / 5 | 5 / 5 |

Ranges cover two judge passes over the same answers. "Supported" means the contest's sources back the claim, so a true statement they do not mention counts against either system.

### Do two agents beat one?

We compared the two-agent pipeline with a single agent that researches and compares in one step. Each ran twice on 12 cases: 3 voter profiles across 3 measures and the US Senate race.

| | Two agents | Single agent |
|---|---|---|
| Hand-labeled topics judged correctly | 40 / 40 | 20 / 20 given, 20 left out |
| Cost per comparison, measure | **$0.036** | $0.30 |
| Cost per comparison, US Senate | **$0.12** | $0.70 |
| Median time, measure | **6 s** | 30 s |
| Median time, US Senate | **50 s** | 179 s |

**The two-agent design was cheaper and faster, and it gave every voter the same evidence, but it was not more accurate.** Both systems got every hand-labeled judgment they made right. The 20 topics the single agent left out were ones where "unclear" was an accepted answer.

The two-agent costs and times exclude the one-time research, which averages $0.96 per measure and was $0.73 for the Senate race. Including it, two agents become cheaper by the third to fifth voter on a measure, and by the second on the Senate race. Researching all 33 contests cost $24.98.

### Limits

- The test sets are small, and only the measures have hand labels.
- Web search was off in the chat evaluation, so answers that rely on live search were not tested.
- The single agent used the more expensive model throughout. A cheaper single agent was not tested.
- The sources lean left of center: of 311, 41 are rated left or lean left, 101 center, 1 lean right, and 168 are unrated.

## Run it locally

You need Python 3.12+, [uv](https://docs.astral.sh/uv/), Node.js with npm, an Anthropic API key, and a Brave Search key.

**1. Start the backend**

```bash
cd backend
uv sync
cp .env.example .env    # then add ANTHROPIC_API_KEY and BRAVE_API_KEY
uv run --env-file .env uvicorn app.main:app --port 8000
```

**2. Start the frontend** in a second terminal, then open http://localhost:3000

```bash
cd frontend
npm install
npm run dev
```

**3. Build research for at least one contest.** The research database is not in the repository, so contest pages have no research or comparison until you do this. It makes paid API calls, usually about $1 per contest.

```bash
cd backend
uv run --env-file .env python -m app.research.prebuild --contest co-2026-amendment-87
```

To build all 33 contests, replace `--contest ...` with `--max-cost 40`. Add `--dry-run` to see the plan and estimated cost first.

**Run the tests**

```bash
# from the repository root
(cd backend && uv run pytest)
(cd frontend && npm test && npm run typecheck)
```

## Repository guide

| Path | Contents |
|---|---|
| [`frontend/`](frontend/) | The Next.js app |
| [`backend/app/`](backend/app/) | The API, both agents and the chat |
| [`backend/eval/`](backend/eval/) | Evaluation questions, runners and judge |
| [`shared/contests/`](shared/contests/) | Contest data and county clerk links |
| [SPEC.md](SPEC.md) | Survey, profile, and how to run and test |
| [RESEARCH_SPEC.md](RESEARCH_SPEC.md) | Research agent, chat and threat model |
| [Comp_Spec.md](Comp_Spec.md) | Comparison agent |
| [BALLOTVIEW_SPEC.md](BALLOTVIEW_SPEC.md) | Ballot, contest page and dashboard |
| [EVAL.md](EVAL.md) | Evaluation methods and results |
| [outline.md](outline.md) | Original project plan |

