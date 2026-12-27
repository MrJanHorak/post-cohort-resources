# Post-Cohort Survival Guide

## So, you've graduated. Now what?

Congratulations! You made it through twelve weeks of drinking from a firehose. You built applications, learned a couple of languages and probably questioned your life choices somewhere around the time you first encountered asynchronous JavaScript.

Now here's a very long list of links. Please don't try to work through all of them.

Pick one thing that gave you trouble in your last project. Open that project, find the section below that fits and give yourself something small to fix. If you miss having homework, I've got you covered with an [eight-week challenge](#eight-week-challenge).

| If you're thinking… | Start here |
| --- | --- |
| “I still get stuck on arrays and objects.” | [JavaScript fundamentals](#documentation) and [coding practice](#coding-practice) |
| “It worked yesterday.” | [Debugging](#debugging) |
| “I keep fixing the same bug.” | [Testing](#testing) |
| “My portfolio looks like everyone else's.” | [Design and CSS](#design-and-css) and [accessibility](#accessibility) |
| “I want to work on the frontend.” | [TypeScript](#typescript) and [React testing](#testing) |
| “I'd rather work on the backend.” | [SQL](#sql), [security](#security) and [system design](#system-design-and-refactoring) |
| “It works on my machine!” | [Deployment](#deployment) and [delivery and monitoring](#delivery-and-monitoring) |
| “AI wrote it. Now I have to explain it.” | [Code review and AI](#code-review-and-ai) |
| “How do I get experience working with other developers?” | [Open source](#open-source) and [Git](#git) |
| “I need a job.” | [Interview prep](#interview-prep), [job search](#job-search) or [freelancing](#freelancing-and-licensing) |

## Contents

**Practice on a project** · [Debugging](#debugging) · [Testing](#testing) · [TypeScript](#typescript) · [Accessibility](#accessibility) · [Security](#security) · [Delivery and monitoring](#delivery-and-monitoring) · [System design and refactoring](#system-design-and-refactoring) · [Code review and AI](#code-review-and-ai) · [Freelancing and licensing](#freelancing-and-licensing)

**Learn and build** · [Documentation](#documentation) · [Coding practice](#coding-practice) · [Design and CSS](#design-and-css) · [Git](#git) · [SQL](#sql) · [Deployment](#deployment) · [Open source](#open-source) · [YouTube](#youtube)

**Courses, tools and careers** · [Udemy](#udemy) · [AI tools](#ai-tools) · [Developer tools](#developer-tools) · [Icons and images](#icons-and-images) · [APIs](#apis) · [Interview prep](#interview-prep) · [Job search](#job-search) · [More resources](#more-resources)

[Suggest a resource or report a broken link](CONTRIBUTING.md)

## Eight-week challenge

Choose a cohort project you can still run. Make one small pull request each week, even if you're the only person on the team. Include what changed, how you tested it and one decision you had to make.

| Week | What to try | What to keep for your portfolio |
| --- | --- | --- |
| 1 | [Track down three bugs](#debugging). Start with the one you hoped nobody would notice during demo day. | Steps to reproduce each bug and a short explanation of its cause. |
| 2 | [Use your app](#accessibility) on a phone and with just a keyboard. Fix the first two obstacles. | Before and after screenshots and a keyboard walkthrough. |
| 3 | [Write two unit tests and one end-to-end test](#testing) for an important feature. | A test that catches a regression from week one. |
| 4 | [Review sign-in, permissions and secrets](#security). For a public site, check what the browser receives. | A checklist of what you verified, with no credentials or personal data. |
| 5 | [Refactor](#system-design-and-refactoring) a function you dread opening. | A small diff and passing tests showing the behavior stayed the same. |
| 6 | [Run tests automatically](#delivery-and-monitoring) on pull requests. | A failed check and the change that made it pass. |
| 7 | [Deploy](#deployment) and try a failed request in a test environment. | A helpful message for the user and a log that helps you diagnose the failure. |
| 8 | Hand your README to a classmate. Let them try the setup while you resist the urge to help. | Revised setup instructions, a short demo and one design trade-off you can explain in an interview. |

## Practice on a project

Each section suggests a starting level. **Free** means you can read the linked lesson or reference without paying or signing in. **Mixed** means some material or features cost money or require an account. **Paid** means you should expect to purchase access. Hosting, APIs and tools may have separate usage costs.

### Debugging

**Beginner** · Find a bug you can reproduce. Write down what you expected, what happened and the first line where the two disagree. Don't forget to take out the 47 console.log statements.

- [Chrome breakpoints](https://developer.chrome.com/docs/devtools/javascript) — Pause inside a function and inspect its arguments. *Free*
- [Network panel](https://developer.chrome.com/docs/devtools/network/) — Compare the request body with the actual response. *Free*
- [VS Code debugger](https://code.visualstudio.com/docs/editor/debugging) — Step through a server route. *Free*

### Testing

**Beginner** · Pick a bug you've already fixed. Can you write a test that fails when you put the bug back?

- [Vitest](https://vitest.dev/guide/) — Test a JavaScript or TypeScript function. *Free*
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) — Find a form field by its label and check the result of submitting it. *Free*
- [Playwright](https://playwright.dev/docs/writing-tests) — Run a user journey in a real browser. *Free*
- [pytest](https://docs.pytest.org/en/stable/getting-started.html) — Test the Python function behind a view. *Free*

### TypeScript

**Beginner** · Start with one JavaScript function. What happens if the API sends null instead of a string?

- [TypeScript for JavaScript programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html) — Get comfortable with types and unions. *Free*
- [TypeScript Playground](https://www.typescriptlang.org/play) — Experiment without changing your project. *Free*
- [Total TypeScript](https://www.totaltypescript.com/) — Work through practical exercises. *Mixed*

### Accessibility

**Beginner** · Put your mouse aside and try to sign up, correct a mistake and sign out. Can you always tell where you are?

- [W3C Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/) — Review headings, labels and keyboard focus. *Free*
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) — Check the colors of your text and background. *Free*
- [The A11Y Project](https://www.a11yproject.com/checklist/) — Work through a broader accessibility review. *Free*

### Security

**Intermediate** · In your own local app, create two test accounts. Write a test that confirms one user can't edit the other's private records. Check the server's response as well as the buttons on screen.

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Get familiar with common web application risks. *Free*
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — Look up authorization and secrets management. *Free*
- [Django deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/) — Review your production settings before deploying. *Free*

### Delivery and monitoring

**Intermediate** · Ask someone to run your app from a fresh clone using only your README. Every time you say “Oh, I forgot to mention…” add the missing step.

- [GitHub Actions for Node.js](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs) — Run tests on pull requests. Running workflows requires a GitHub account and usage limits apply. *Free*
- [Docker Getting Started](https://docs.docker.com/get-started/) — Package the app with its dependencies. *Free*
- [The Twelve-Factor App](https://12factor.net/) — Compare configuration and logging practices with your app. *Free*
- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/) — Learn when logs, metrics and traces can help explain a slow request. *Free*

### System design and refactoring

**Intermediate** · Draw the path from clicking Save to seeing the updated record. Mark every database query. Which part would you measure first if the page became slow?

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — Explore caching and scaling. *Advanced · Free*
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) — Review joins, foreign keys and transactions. *Free*
- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — Read a query plan before adding an index. *Free*
- [Refactoring Guru](https://refactoring.guru/refactoring) — Find a small change that makes a function easier to read. *Mixed*
- [Patterns.dev](https://www.patterns.dev/) — Compare approaches to organizing frontend code. *Free*

### Code review and AI

**Intermediate** · Open a small pull request. Explain each change to a classmate, including anything an AI suggested. Ask them to find a case you missed. Add a test for it.

- [Read a Git diff](https://github.com/MrJanHorak/vibe-coding-toolkit/blob/main/guides/git-and-diffs.md) — Review changes one chunk at a time. *Free*
- [Technical debt](https://github.com/MrJanHorak/vibe-coding-toolkit/blob/main/guides/technical-debt.md) — Decide what to clean up in a working video upload feature. *Free*
- [Evaluate a park assistant](https://github.com/MrJanHorak/vibe-coding-toolkit/blob/main/examples/park-assistant-evals.md) — Score AI responses against expected behavior. *Free*
- [Localhost and deployment](https://github.com/MrJanHorak/vibe-coding-toolkit/blob/main/guides/localhost-and-deployment.md) — Explain why your classmate can't open your localhost link. *Free*

### Freelancing and licensing

**Intermediate** · Ask a local organization about one repetitive task. Draft a one-page proposal with a deliverable, price, hosting costs, maintenance responsibilities and a clear definition of done.

- [Choose a License](https://choosealicense.com/) — Compare software licenses and review what your dependencies allow. *Free*
- [Creative Commons licenses](https://creativecommons.org/share-your-work/cclicenses/) — Check reuse and attribution terms for images and audio. *Free*

[Back to contents](#contents)

## Documentation

- [MDN Web Docs](https://developer.mozilla.org/) (JavaScript, HTML, CSS)
- [JavaScript Info](https://javascript.info/) (A deep dive into core JavaScript concepts)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/) (A great resource to go to when you start using TypeScript with React)
- [Python Documentation](https://docs.python.org/3/)
- [React Docs](https://react.dev/)
- [Django Documentation](https://docs.djangoproject.com/en/stable/)
- [W3Schools](https://www.w3schools.com/) (Great for quick reference)
- [freeCodeCamp](https://www.freecodecamp.org/) (A non-profit with a full curriculum and thousands of tutorials)
- [MDN HTTP Status Code Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) (Official documentation)
- [HTTP Status Codes](https://httpstatuses.io/) (A quick reference)
- [HTTP Cats](https://http.cat/) (A fun way to learn HTTP status codes)
- [HTTP Status Dogs](https://httpstatusdogs.com/) (Another fun way to learn HTTP status codes)
- [Automate the Boring Stuff](https://automatetheboringstuff.com/) (Free Python resource for learning)
- [The Hitchhiker’s Guide to Python!](https://docs.python-guide.org/) (Another great free resource for Python!)
- [Invent With Python](https://inventwithpython.com/) (More free Python resources!)

## Coding practice

- [LeetCode](https://leetcode.com/) (Focus on data structures and algorithms)
- [HackerRank – JavaScript Day 0](https://www.hackerrank.com/challenges/js10-hello-world/problem)
- [Codewars](https://www.codewars.com/) (Solve coding problems with community feedback)
- [Exercism](https://exercism.org/) (Language-specific coding challenges)
- [Daily Coding Problem](https://www.dailycodingproblem.com/) (Arrives daily in your email)
- [100 JavaScript Functions](https://www.100jsfunctions.com/) (100 interactive exercises for beginner and advanced developers)
- [Regex Learn](https://regexlearn.com/learn/regex101) (A tutorial to learn the basics of Regex)
- [The 75 Most Important LeetCode Questions](https://www.youtube.com/watch?v=SVvr3ZjtjI8)
- ["Famous" Spreadsheet of 75 Important LeetCode Questions](https://docs.google.com/spreadsheets/d/1A2PaQKcdwO_lwxz9bAnxXnIQayCouZP6d-ENrBz_NXc/edit#gid=0) (Organized by technique/pattern)
- [Grind75](https://www.techinterviewhandbook.org/grind75/) (Customize LeetCode study plans according to your needs)
- [Interview Prep Toolkit](https://github.com/theamazingmrb/interview-prep-toolkit) (A comprehensive, open-source interview preparation resource)

## Design and CSS

- [CSS-Tricks](https://css-tricks.com/) (A classic site for all things CSS)
- [Mobbin](https://mobbin.com/) (A library of 300,000+ mobile and web app screenshots for UI/UX research)
- [Stack Sorted](https://stacksorted.com/) (Find inspiration in design elements)
- [Tailwind CSS](https://tailwindcss.com/) (A utility-first CSS framework)
- [Uiverse](https://uiverse.io/) (A community-made library of free UI elements made with CSS or Tailwind)
- [Favicon.io](https://favicon.io/emoji-favicons/) (Generate a favicon for your website for free)
- [Color Space](https://mycolor.space/) (A color palette generator)
- [Become a Killer Designer in 70 Days](https://www.radnolan.com/70rad) (Daily email with frontend/UI tasks)
- [daisyUI](https://daisyui.com/) (The most popular component library for Tailwind CSS)
- [FloatUI](https://floatui.com/) (A collection of modern UI components and website templates built with React/Next.js and Tailwind CSS)
- [shadcn/ui](https://ui.shadcn.com) (Considered by some as the "GOAT" of copy-and-paste UI libraries)
- [AceternityUI](https://ui.aceternity.com/) (Free animated components built with React, TypeScript, Tailwind CSS, and Framer Motion)
- [Magic UI](https://magicui.design/) (Animated UI components for modern React apps)
- [HeroUI (formerly NextUI)](https://www.heroui.com/) (A React UI library)
- [Tailwind CSS Templates](https://github.com/rosstopping/tailwindcss-templates) (Free templates with [samples to admire here](https://templates.digizu.co.uk/))
- [Pattern CSS](https://bansal.io/pattern-css) (A collection of CSS patterns)
- [Gradihunt](https://gradihunt.bansal.io/) (A gradient collection for designers and developers)
- [Neumorphism.io](https://neumorphism.io/#e0e0e0) (A tool to generate Neumorphism CSS)
- [Animista](https://animista.net/) (A CSS animation library)
- [CSS Gradient](https://cssgradient.io/) (A CSS gradient generator)
- [CSS Grid Generator](https://cssgrid-generator.netlify.app/) (A tool to generate CSS grid layouts)
- [Flexbox Zombies](https://flexboxzombies.com/) (Learn flexbox by playing a game)
- [Flex Box Adventure](https://codingfantasy.com/games/flexboxadventure) (Learn flexbox by playing a game)
- [Flexbox Froggy](https://flexboxfroggy.com/) (Learn flexbox by playing a game)
- [CSS Grid Garden](https://cssgridgarden.com/) (Learn CSS Grid by playing a game)
- [CSS Diner](https://cssdiner.com/) (Learn CSS while playing a game!)
- [Glassmorphism Generator](https://hype4.academy/tools/glassmorphism-generator) (From the person who coined the name)

## Git

- [GitHub Learn](https://learn.github.com/) (Learn GitHub from GitHub)
- [Pro Git Book](https://git-scm.com/book/en/v2) (A complete guide to Git)
- [Learn Git Branching](https://learngitbranching.js.org/?locale=en_US) (Learn how branching works with Git)
- [Oh My Git](https://ohmygit.org/) (Learn Git by playing a game)

## SQL

- [SQL Squid Game](https://datalemur.com/sql-game)
- [SQL Island](https://sql-island.informatik.uni-kl.de/) (You have to switch the language in the menu; it defaults to German)
- [Lost at SQL](https://lost-at-sql.therobinlord.com/)
- [SQL Murder Mystery](https://mystery.knightlab.com/)
- [SQL Police Department](https://sqlpd.com/)
- [Real Interview Questions](https://datalemur.com/blog/amazon-sql-interview-questions)
- [DataLemur Questions](https://datalemur.com/questions/sql-avg-review-ratings)
- [pgExercises](https://pgexercises.com/)

## Deployment

Check pricing, usage limits and database costs before choosing a host.

- [Vercel](https://vercel.com/) (Best for deploying React or Next.js projects)
- [Heroku](https://www.heroku.com/) (Great for full-stack applications with Node.js or Python)
- [Fly.io](https://docs.fly.io/) (Lightweight deployment for full-stack apps)
- [Netlify](https://netlify.com) (Deploy web projects and check current plan limits)
- [Surge](https://surge.sh) (A simple way to deploy Vanilla JavaScript apps)
- [Walk-Through Guides to Deploy](https://deployit.surge.sh/) (For various platforms)

## Open source

- [First Timers Only](https://www.firsttimersonly.com/) (Find beginner-friendly open-source projects)
- [GitHub's open good first issues](https://github.com/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) (Filter issues for beginners)

## YouTube

- [Alvin the Programmer](https://www.youtube.com/@AlvintheProgrammer) (Coding YouTube Channel)
- [Matt Berman](https://www.youtube.com/@matthew_berman) (Reviews anything AI)
- [Web Dev Simplified](https://www.youtube.com/@WebDevSimplified) (Short clips to learn WebDev)
- [Fireship](https://www.youtube.com/@Fireship) (High-intensity code tutorials and tech news)
- [Hyperplexed](https://www.youtube.com/@Hyperplexed) (Fun front-end development videos)
- [ByteGrad](https://www.youtube.com/@ByteGrad/videos) (React tutorials and lessons)
- [Alex Merced](https://www.youtube.com/@AlexMercedCoder) (Full-Stack videos)
- [TraversyMedia](https://www.youtube.com/@TraversyMedia)
- [FelixTechTips](https://www.youtube.com/user/FelixTechTips) (Coding tutorials and entertaining tech videos)

## Udemy

**Paid · Account required.** Check the syllabus, preview the instructor and wait for a sale if you can.

- [JavaScript Algorithms and Data Structures Masterclass](https://www.udemy.com/course/js-algorithms-and-data-structures-masterclass/)
- [Automate the Boring Stuff with Python Programming](https://www.udemy.com/course/automate/)
- [React Front to Back](https://www.udemy.com/course/react-front-to-back-2022/)
- [Mastering TypeScript](https://www.udemy.com/course/learn-typescript/)

## AI tools

Try [the Vibe Coding Toolkit](https://github.com/MrJanHorak/vibe-coding-toolkit) for a self-paced introduction to working with coding assistants. Check usage costs before calling a hosted API.

- [DeepLearning.AI](https://DeepLearning.AI) (AI courses and specializations)
- [Forward Future](https://forwardfuture.com/) (Matt Berman's newsletter on everything AI)
- [LM Studio](https://lmstudio.ai) (Run an LLM on your local computer)
- [Get started with the Gemini API](https://aistudio.google.com/docs/get-started) (Build a first request. Check API usage costs)
- [OpenAI Developer Platform](https://platform.openai.com)
- [Hugging Face](https://huggingface.co) (A community and platform for AI models)
- [Easy Diffusion](https://easydiffusion.github.io) (Easy-to-install Generative AI tool to create images on your own computer)

## Developer tools

- [ExplainShell](https://explainshell.com/) (Free reference for shell commands. Use examples without secrets.)
- [Responsively App](https://responsively.app/) (A developer tool for building responsive websites)
- [CodeSandbox](https://codesandbox.io/) (An online IDE for web development)
- [Playcode](https://playcode.io/) (An online JavaScript editor)
- [Postman](https://www.postman.com/) (The industry standard tool for testing APIs)
- [WebPageTest](https://webpagetest.org/) (A web performance testing tool)
- [Bun](https://bun.sh/) (A fast all-in-one JavaScript runtime, bundler, transpiler, and package manager)
- [SVGOMG](https://jakearchibald.github.io/svgomg/) (A web GUI for optimizing SVG files)

## Icons and images

- [Lucide](https://lucide.dev/) (A community-made, open-source icon library)
- [Heroicons](https://heroicons.com/) (A set of beautiful SVG icons by the creators of Tailwind CSS)
- [UI Avatars](https://ui-avatars.com/) (A service to generate avatars with initials)
- [Google Fonts](https://fonts.google.com) (Google's library of free and open-source fonts)
- [Unsplash](https://unsplash.com) (A website for high-quality, free-to-use stock photography)
- [Emoji Picker React](https://ealush.com/emoji-picker-react/) (A React component for an emoji picker)

## APIs

Check authentication, rate limits and terms before building a project around an API.

- [Public APIs](https://github.com/public-apis/public-apis) (A list of various public APIs)
- [RapidAPI](https://rapidapi.com/) (An API marketplace and discovery platform)
- [Public APIs Directory](https://publicapis.dev/) (A searchable web directory of public APIs)
- [Fan Art API](https://fanart.tv/get-an-api-key/) (An API to retrieve Art created for Movies, TV-shows and Music by fans)
- [The Audio DB](https://www.theaudiodb.com/) (Fan art API for music.)
- [The Movie DB](https://www.themoviedb.org/) (Get info for Movies, TV Shows and People)
- [The TV DB](https://thetvdb.com/) (An API to retrieve images and info about TV Shows)
- [Music Brainz](https://musicbrainz.org/doc/MusicBrainz_API) (MusicBrainz is a community-maintained, open source encyclopedia of music information)
- [Dog CEO API](https://dog.ceo/dog-api/) (The internet's biggest collection of open source dog pictures.)
- [Stoicism Quote API](https://github.com/tlcheah2/stoic-quote-lambda-public-api) (This API generates stoicism quotes to help you live a better life using Stoicism wisdom.)
- [Random Duck API](https://random-d.uk/api) (An API that returns the image of a random duck ... )
- [The Disney API](https://disneyapi.dev/) (A RESTful and GraphQL API based on Disney characters. Using this API you can get information on Disney characters.)
- [The Cat API](https://thecatapi.com/) (Cats so you can delight customers with ever changing content, facts and breed info.)

## Interview prep

- [Front End Interview Handbook](https://www.frontendinterviewhandbook.com/) (Front end interview preparation resources for busy engineers)
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/) (Free curated interview preparation materials for busy people)

## Job search

- [Resume Worded](https://resumeworded.com/) (AI-assisted resume and LinkedIn feedback)
- [Teal](https://www.tealhq.com/) (Job tracking and resume tailoring tools)
- [Aced Practice (formerly Pramp)](https://www.aced.io/practice) (Practice mock interviews with peers. Sign-in required)
- [Interviewing.io](https://interviewing.io/) (Anonymous technical mock interviews)
- [Levels.fyi](https://www.levels.fyi/) (Compensation benchmarks by role and region)
- [Welcome to the Jungle (formerly Otta)](https://www.welcometothejungle.com/en) (Browse jobs and company profiles)
- [LinkedIn Jobs](https://www.linkedin.com/jobs/) (Networking-driven job search platform)
- [Huntr](https://huntr.co/) (Simple application and networking tracker)

## More resources

- [Developer Roadmaps](https://roadmap.sh)
- [Learn X in Y Minutes](https://learnxinyminutes.com/)
- [The 10 Most Important Concepts for Coding Interviews](https://www.youtube.com/watch?v=Ge0Udbws1kc) by Clement of [AlgoExpert](https://www.algoexpert.io/)
- [Atomic Habits Summary](https://jamesclear.com/atomic-habits-summary) (How to build better habits through small changes)
- [CodePen](https://codepen.io) (A great source for inspiration)
- [AWS Training](https://aws.amazon.com/training/) (Learn anything AWS)
- [Firebase](https://firebase.google.com) (Google's backend-as-a-service platform)
- [Expo](https://expo.dev) (Develop in React for mobile devices)
- [Socket.io](https://socket.io) (Bidirectional, low-latency communication for real-time applications like chat)
- [Free Game Assets](https://itch.io/game-assets/free)
- [Freesound](https://freesound.org/) (A collaborative database of creative-commons licensed sound)
- [How to 'juice' your app](https://www.youtube.com/watch?v=Fy0aCDmgnxg)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Cat Collector Bonus Lesson](https://gist.github.com/jim-clark/4945b32b2f105c71ba03e29a42d05a42) (Using htmx for SPA-like features)
- [HTMX Crash Course from Traversy Media](https://www.youtube.com/watch?v=0UvA7zvwsmg)
- [Canada-Holiday.ca](https://canada-holidays.ca) (A resource for Canadian holidays)
- [Schema.org](https://schema.org/) (a community with a mission to create, maintain, and promote schemas for structured data)

[Back to contents](#contents)
