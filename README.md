# Sade Sheikh | I build data tools for real operational problems.

Computer Science at the University of Southampton. I build tools across commodities, backend systems and operational data.

<br>

## Selected work

### FoodChainLens
**Flagship · live prototype**

Pick a UK food basket and trace each item upstream through its supply chain. Replay a supply shock such as a grain export disruption, an energy spike or avian flu. Then check the modelled pressure against published ONS and Defra series. It shows the direction and timing of pressure, not shelf prices.

Python · FastAPI · Pandas · SQLAlchemy · pytest

**Try it →** [foodchainlens.uk](https://foodchainlens.uk/)

<br>

### Shopify Operations
**Python CLI · catalogue and inventory checks**

Audits a Shopify catalogue for missing SKUs, unpriced or unpurchasable variants and stock problems, then writes text, JSON and CSV reports. The API client follows cursor pagination through the `Link` header, respects `Retry-After` on HTTP 429, backs off on server errors and timeouts, and is covered by unit tests on fake data with passing GitHub Actions CI. It is built on Shopify's REST Admin API, which Shopify now classes as legacy; new apps should use GraphQL.

Python · requests · unittest · GitHub Actions

**Read the client →** [shopify_client.py](https://github.com/Sade8899/Shopify-operations/blob/main/shopify_client.py)

<br>

### SafeX
**JavaFX team prototype · Solution Architect and Scrum Master**

A privacy focused academic prototype with separate user and clinic portals for booking tests, managing consent and controlling data access, built by Group 40 at Southampton. I organised the backlog, coordinated sprints and led integration of the final increment: merges, interface consistency and assembling the build. Built with Cameron Puaar, Joseph Butcher, Ryan Shino and William Greenfield. It's a university prototype, not a clinical system.

Java · JavaFX · SQLite · Scrum

**See the walkthrough →** [30 screens of the running app](https://github.com/Sade8899/safex_public#verified-application-walkthrough)

<br>

### TetrECS
**Earlier JavaFX project · block placement game**

<img src="https://raw.githubusercontent.com/Sade8899/TetrisJava/main/docs/screenshots/piece-placement.png" alt="TetrECS board with a piece being placed" width="420">

Place 3×3 pieces on a 5×5 grid before the turn timer runs out. Invalid or overlapping moves are rejected without touching the board, full rows and columns clear for points with a combo multiplier, and each level shortens the turn timer down to a 2.5 second floor. It has 54 JUnit tests across the grid, piece and game logic.

Java 21 · JavaFX · Maven · JUnit 5

**Run it locally →** [source and setup](https://github.com/Sade8899/TetrisJava)

<br>

---

[LinkedIn](https://www.linkedin.com/in/sade-sheikh) · [FoodChainLens](https://foodchainlens.uk/)
