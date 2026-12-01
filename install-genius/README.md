# Install Genius

A ready-built version of the Install Genius system: eight people's documented expertise, researched and written up as knowledge bases, each with a Skill your Grok Bots can call by name. It also includes the process itself as a Skill, so you can add anyone else with one instruction.

**Start with [IMPORT-TO-GROK.md](IMPORT-TO-GROK.md).** It gets all of this into Grok in about ten minutes.

## Who is installed

| Skill | Use it for | Research folder |
|---|---|---|
| Elon Musk | First principles and engineering | [`elon-musk/`](elon-musk/) |
| Steve Jobs | Product and design | [`steve-jobs/`](steve-jobs/) |
| Rory Sutherland | Marketing and consumer behaviour | [`rory-sutherland/`](rory-sutherland/) |
| Chris Voss | Negotiation | [`chris-voss/`](chris-voss/) |
| Warren Buffett | Evaluating businesses | [`warren-buffett/`](warren-buffett/) |
| David Ogilvy | Advertising | [`david-ogilvy/`](david-ogilvy/) |
| Richard Feynman | Understanding complicated subjects | [`richard-feynman/`](richard-feynman/) |
| James Clear | Building habits | [`james-clear/`](james-clear/) |

[INDEX.md](INDEX.md) has the full register: expertise, Skill name, location, research date, source counts and test results.

## What is in this folder

```
install-genius/
├── README.md               this file
├── IMPORT-TO-GROK.md       step-by-step import, with the prompts to paste
├── INDEX.md                everyone researched
├── prompts/                the eleven prompts from the original article, one file each
├── skills/                 ten Skills: install-genius, genius-panel and one per person
├── templates/              the file specification and the person-Skill template
├── bundles/                one Markdown file per person (Skill + all research), for single-file upload
├── <person>/               eight research folders
└── build-bundles.sh        rebuilds bundles/ and the zip after you edit anything
```

Each person's folder has the same eight files:

| File | Holds |
|---|---|
| `PROFILE.md` | Background, experience, areas of expertise, and what lies outside them |
| `PRINCIPLES.md` | Twelve recurring ideas (`P1`–`P12`), each with what it is, why and when they use it, what information they consider, which assumptions they challenge, how they weigh options, examples, and when it does not apply |
| `METHODS.md` | Nine or ten working methods (`M1`…) written as steps you can run on your own problem |
| `DECISIONS.md` | Documented decisions (`D1`…) with circumstances, reasoning and outcomes, including the ones that went badly |
| `CASE_STUDIES.md` | Their methods applied in practice (`C1`…), including unsuccessful and contested cases |
| `LIMITATIONS.md` | Exceptions, contradictions, changes of mind, criticism, misattributed quotes and "techniques", thin evidence |
| `SOURCES.md` | Every source (`S1`…) with link, date, how it was accessed and what it contributed, plus the research log |
| `TESTS.md` | How the Skill did in testing, what was corrected, and what it still does poorly |

A `_tests/` folder beside them keeps the test problems, the answer key, and the raw answers with and without the Skill.

## How to read the evidence

Everything is traceable. A principle cites the sources behind it (`S…`), and a decision or case study cites both its sources and the principles and methods it illustrates.

- **`READ`** means the full text was read during research. **`SEARCH`** means the source is known only through a search result. **`NOT ACCESSED`** means an important source could not be opened.
- **`Documented:`** marks what the person said or did. **`Interpretation:`** marks a conclusion drawn from it.
- Direct quotations appear only where the exact words were seen in a `READ` source. Everything else is paraphrased.
- Methods are labelled *Named by them*, *Named by others* or *Reconstructed by us from repeated behaviour*, so you can tell a published framework from a pattern inferred from their record.

## How far to trust it

The research was done by AI agents on 30 November 2026. Know these limits before you rely on it:

- **The books were mostly not read.** Full texts of the major books (*Alchemy*, *Never Split the Difference*, *Atomic Habits*, the Isaacson biographies, Ogilvy's and Feynman's books) were not available. Their content comes from excerpts, the authors' own articles and talks, and summaries. Each `SOURCES.md` lists what was not accessed.
- **Primary sources that were read in full** include Berkshire Hathaway shareholder letters, TED talk transcripts, James Clear's articles, Black Swan Group posts by Chris Voss, Lex Fridman interview transcripts, Caltech's Feynman archive and interview transcripts of Steve Jobs.
- **Web search ran short.** A shared search quota ran out partway through, so several people have fewer searches behind them than planned and lean more on Wikipedia and the sites that could be read directly. Each research log says exactly where it stopped.
- **Many results are self-reported.** Sales figures, campaign results and negotiation outcomes often come from the person or their company. The files flag these.
- **The tests were not run in Grok.** They were run by AI agents while this pack was built. `IMPORT-TO-GROK.md` Step 7 has the prompt to repeat them inside your own Bots.
- **No test shows we can predict what any of these people would decide.** The Skills apply documented methods to your work. They do not speak for the person.

## Adding more people

After importing, say:

```text
Use Install Genius to add <name>.
```

The Bot follows `skills/install-genius/SKILL.md`: it confirms who you mean, researches them, builds the same eight files, drafts and tests a Skill, shows you the results, and saves it once you approve. Start with a few people you are actually interested in. Deep research on many people at once uses a lot of your allowance.

## Editing and rebuilding

The Markdown files are the source of truth. If you change any of them, run:

```bash
./build-bundles.sh                      # rebuild bundles/
./build-bundles.sh ../install-genius.zip   # also write a fresh zip
```
