# Alperen Tekin

### QA Engineer / SDET · ~5 years in test automation · Based in the US

AI now writes much of the code. Knowing whether that code actually works is the part that still needs an engineer, and that is the work I have done for about five years: UI and API test automation, test design, and finding the cases a happy-path demo misses.

I also build my own products end to end. That keeps my engineering skills current, and it means I test software the way its builders and users experience it, not only from the outside.

**Open to QA Engineer and SDET roles.**

**Testing:** Java · Selenium WebDriver · REST Assured · TestNG · JUnit  
**Building:** Python · React · PostgreSQL · Docker

## Recent projects

### Chess Coach
**A chess analysis application that highlights recurring mistakes and areas for improvement.**

Imports games from Chess.com, with optional Lichess support, and analyzes them with Stockfish to help players understand what to work on.

- Daily game synchronization and analysis
- Mistake classification covering missed tactics, overlooked threats, and phases of play
- Tracking changes in recurring mistake types over time
- Configurable analysis depth and synchronization schedule

**Technologies:** Python · FastAPI · Stockfish · PostgreSQL · Docker · Railway  
**Quality:** Unit and integration tests run in CI; Stockfish and the Chess.com/Lichess APIs are faked, so tests need no network. The public demo runs in a read-only mode.  
**Stage:** In daily use on my own games. Mistake classification uses rules and provides approximate assessments.

[Live demo](https://chess-coach-production-6768fc09.up.railway.app/) · [Source code](https://github.com/tekin-alperen/chess-coach)

### Happy Pad
**A mobile-first companion for in-person collectible trading.**

A product prototype for managing collections, inviting friends, and coordinating trades through a shared confirmation flow.

- Both participants confirm before a trade completes
- Atomic ownership transfers and checks against stale actions
- Collection limits, referrals, and an administrator-reviewed catalog workflow

**Technologies:** React · Vite · Express · SQLite  
**Stage:** Product-testing prototype, with further work required before broad release.  
**Source code:** Private.

### Product Intelligence Lab
**A research project for exploring product ideas through data.**

Examines recurring problems in public consumer complaints to develop product hypotheses worth investigating. Combines AI-assisted research with reproducible data processing and review steps.

- Data normalization, duplicate detection, and personal-information filtering
- Traceable reports and a separate evidence-verification step
- Tools for recording customer conversations and evaluating product experiments

**Technologies:** Python · Data pipelines · Automated tests  
**Stage:** Research and engineering prototype. Product hypotheses remain subject to customer validation.  
**Source code:** Private.

## How I build

- Translate user needs into clear features and practical implementation steps
- Use AI tools to accelerate development while reviewing the resulting solution
- Evaluate failure cases alongside the main user journey
- Document current capabilities, limitations, and next steps

## Earlier public work

[Store Age](https://github.com/tekin-alperen/store-age) · [API testing with Java](https://github.com/tekin-alperen/RickAndMortyApi) · [WordPress plugin](https://github.com/tekin-alperen/floating-chat-button)

## Connect

[LinkedIn](https://www.linkedin.com/in/alprntekin/) · [Medium](https://medium.com/@alperen-tekin)
