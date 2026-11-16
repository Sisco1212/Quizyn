# Quizyn

Quizyn is a browser-based trivia quiz application. It lets visitors choose a category and difficulty, answer questions supplied by the Open Trivia Database (OpenTDB), see their score, and review the correct answers.

> Quizyn is a static front-end project. The repository does not include a server, database, build pipeline, or user account system.

## Features

- Fetches available trivia categories from OpenTDB and presents them with category groupings and emoji icons.
- Lets the user select a difficulty: easy, medium, or hard.
- Builds a quiz using questions for the selected category and difficulty. The requested question count varies according to the number available from the API.
- Provides previous/next question navigation and radio-button answers.
- Shuffles the answer choices for each question.
- Calculates and displays a score when the user submits.
- Offers an answer-review mode that highlights correct answers and the user's incorrect selection.
- Shows animated loading/error states and a confetti effect on submission.
- Uses responsive CSS layouts for the landing, category-selection, and quiz screens.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Front end | HTML5, CSS3, browser JavaScript |
| Data source | Open Trivia Database (OpenTDB) public API |
| Runtime dependencies | Google Fonts (Poppins), jsDelivr-hosted `@tsparticles/confetti` bundle |
| Hosting | Static hosting is sufficient; the repository homepage links to [quizyn.vercel.app](https://quizyn.vercel.app) |

There is no application backend, framework, package manager manifest, database, authentication provider, or build step in this repository.

## Application Architecture

Quizyn runs entirely in the browser. `index.html` is the landing page and links to `html/category.html`. The category page fetches categories from OpenTDB, lets the user make selections, stores the selected category name in `localStorage`, and navigates to `html/quiz.html` with the category ID and difficulty in the URL query string. The quiz page requests the available count and quiz questions directly from OpenTDB, renders and scores them in client-side JavaScript, and presents the result and answer review without a server-side component.

The application needs a network connection to load OpenTDB data and its externally hosted font and confetti script. No API credentials or environment-specific configuration are used by the source.

## Project Structure

```text
.
├── assets/
│   └── ings/             # Background image, favicon, and logo
├── css/
│   ├── category.css      # Category and difficulty selection styles
│   ├── quiz.css          # Quiz, loading, and results styles
│   └── style.css         # Landing page styles
├── html/
│   ├── category.html     # Category/difficulty selection and OpenTDB category request
│   └── quiz.html         # Quiz flow, OpenTDB requests, scoring, review, and confetti
├── index.html            # Landing page
└── .vscode/
    └── settings.json     # VS Code Live Server port setting (5501)
```

The page-specific JavaScript is embedded in the HTML files; there is no separate `src/` directory. There is also no `package.json` or other dependency manifest.

## Installation and Setup

### Requirements

- A web browser with JavaScript enabled.
- A local static HTTP server. Python 3 is one option; VS Code Live Server can also be used.
- Internet access for the OpenTDB API and external font/confetti resources.

### Run locally with Python

From the repository root, start a static server:

```bash
python3 -m http.server 8000
```

On Windows, if `python3` is not available, use:

```powershell
python -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/) in a browser. Use the landing page's **Start Quiz** button to begin.

Alternatively, open the repository in VS Code and start the Live Server extension. The checked-in `.vscode/settings.json` sets its port to `5501`.

No dependency installation, compilation, or database setup is required. Serving the files over HTTP is recommended rather than opening them directly with a `file://` URL, since the app fetches remote API data.

## Environment Variables

No environment variables are read by this project. The API base URLs and external asset URLs are currently specified in the HTML files, and no secret or credential is required.

| Variable | Required | Purpose |
| --- | --- | --- |
| — | No | The application does not define environment variables. |

## Running the Application

There are no npm scripts or application-specific CLI commands. Start a static server from the project root using one of the commands above, then browse to the server's root URL. For Python's server on port `8000`, that URL is `http://localhost:8000/`.

No automated test suite or test command is present in the repository.

## API Documentation

Quizyn has no API routes of its own. Its browser-side code makes `GET` requests to OpenTDB:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `https://opentdb.com/api_category.php` | Retrieves the available trivia categories for the selection screen. |
| `GET` | `https://opentdb.com/api_count.php?category={categoryId}` | Reads available question counts by difficulty for a category. Quizyn uses this to choose a question count. |
| `GET` | `https://opentdb.com/api.php?amount={amount}&category={categoryId}&difficulty={difficulty}` | Retrieves quiz questions and answer options for the selected category and difficulty. |

The `amount` value is selected from the count response: when at least 30 questions are available, the app requests a random count from 20–30; when 15–29 are available, it requests a random count from 15 through the available total; otherwise it requests the available total. The quiz page reads `id` and `difficulty` from its query string, for example `html/quiz.html?id=9&difficulty=easy`.

OpenTDB provides question content, including HTML-encoded strings; the client decodes answer text before comparing answers. API availability and returned question counts are controlled by OpenTDB.

## Authentication and Security

There is no login or authentication flow, and the application has no user accounts or protected server-side resources. Quiz answers and scoring are handled in the browser and are not submitted to a Quizyn backend. The selected category name and difficulty are written to browser `localStorage`; no database or remote user profile is used.

The app relies on direct browser requests to OpenTDB and loads Poppins from Google Fonts and the confetti library from jsDelivr. These external services must be reachable for their respective features to work. Since there is no backend configuration, there are no API keys or secrets to add.

## Database Structure

Quizyn does not include or connect to a database. Categories and questions are retrieved from OpenTDB at runtime. The in-progress answers and score exist in page JavaScript state; the category name and difficulty selection are stored in browser `localStorage`.

## Deployment

The project consists of static HTML, CSS, and browser JavaScript, so it can be served by a static web host without a build command or server runtime. The repository metadata lists [https://quizyn.vercel.app](https://quizyn.vercel.app) as the project homepage. No deployment configuration or workflow is included in the repository, so hosting-specific setup cannot be documented from the checked-in files.

When deploying, serve the repository's root so that the relative `css/`, `assets/`, and `html/` paths resolve, and ensure the host allows the landing page to load. The app also needs outbound access to OpenTDB, Google Fonts, and jsDelivr.

## Screenshots

Screenshots are not included in the repository yet. Add captures to an image directory and replace the placeholders below when available.

| Landing page | Category and difficulty selection | Quiz and results |
| --- | --- | --- |
| `<!-- Add landing-page screenshot here -->` | `<!-- Add selection-screen screenshot here -->` | `<!-- Add quiz/results screenshot here -->` |

## Possible Future Improvements

These are suggestions, not features currently implemented:

- Add automated tests for question navigation, answer evaluation, and API error states.
- Improve API failure handling with a user-facing retry action and clearer distinction between loading and errors.
- Add accessibility enhancements, including explicit focus management and keyboard-oriented interaction testing.
- Move inline JavaScript into separate modules to make the application easier to maintain and test.
- Add an optional local question set or caching strategy for use when the external API is unavailable.

## Author and Acknowledgements

- Repository owner: [Sisco1212](https://github.com/Sisco1212).
- Trivia categories and questions: [Open Trivia Database](https://opentdb.com/).
- Typeface: [Poppins](https://fonts.google.com/specimen/Poppins), loaded from Google Fonts.
- Confetti effect: [`@tsparticles/confetti`](https://www.npmjs.com/package/@tsparticles/confetti), loaded from jsDelivr.
