# Changelog

Changes to the `socialcrawl` package. Dates are DD/MM/YYYY. A release is published by pushing its tag; see "Release" in the README.

## 0.1.3 (29/11/2026)

Uses what the SocialCrawl API added on 29/11/2026.

- `linkedin-marketing` measures company posts too. A company's earlier posts are read from its page link, so a company page that breaks out is listed with its multiple, as a member's post is.
- `social-presence` reads a LinkedIn company page's recent posts from its link, so the activity table has its last post and its posts in the last 30 days.
- `social-teardown` reads the whole X Article behind each article among an account's top posts (1 credit each): the Words section gives its title, its word count and its opening. A post whose only link is its link card now counts as a link post, and the card's site is listed under "Where it sends people".
- `social-teardown` takes the LinkedIn links LinkedIn itself uses: country hosts such as `uk.linkedin.com`, `/school/` pages and `/organization-guest/company/` pages. Company posts are read newest first.
- `tiktok-marketing` and `social-viral` say when TikTok reports that a break-out ran as an ad or was made with AI. A break-out that ran as an ad is listed under "What will not copy", because part of its views were bought.
- `reddit-marketing` leaves out threads that Reddit marks locked or archived from the threads worth a reply, since no one can reply to them.
- `post-tracker` takes an X Article's own link (`x.com/i/article/<id>`). Its readings skip the article body, which they do not use.

## 0.1.2 (27/11/2026)

- `socialcrawl init` installs the workflows with `npx skills add socialcrawl/workflows` for the agents it finds, so `npx skills update` keeps them current and each install counts on the skill's page at skills.sh. If that command fails, or a `socialcrawl-<task>` skill from somewhere else is already there, it downloads the workflows and copies them itself, as before.
- The README says what that installer sends to skills.sh, and that `DO_NOT_TRACK=1` stops it.

## 0.1.1 (27/11/2026)

- `socialcrawl init` never replaces a skill it did not install. A skill of the same name from somewhere else, such as the SocialCrawl API skill (`socialcrawl`, from socialcrawl/skills), is left as it was and named in the output.
- Every workflow skill is named `socialcrawl-<task>`: `socialcrawl-workflows` (the router), `socialcrawl-viral`, `socialcrawl-pulse`, `socialcrawl-presence`, `socialcrawl-teardown`, `socialcrawl-video-teardown`, `socialcrawl-reddit-marketing`, `socialcrawl-x-marketing`, `socialcrawl-tiktok-marketing`, `socialcrawl-instagram-marketing`, `socialcrawl-youtube-marketing`, `socialcrawl-linkedin-marketing`, `socialcrawl-competitor-research` and `socialcrawl-post-tracker`. The CLI commands keep their names.
- `init` removes the folders 0.1.0 installed under the old names, only when 0.1.0 put them there. If that included the `socialcrawl` router, it prints how to get the API skill back.

## 0.1.0 (27/11/2026)

- `socialcrawl init`: saves your key outside any project after a free check, or signs you in by email, then installs the workflows into Claude Code, Cursor, Codex, Gemini CLI and GitHub Copilot.
- `socialcrawl whoami`: the key in use and its credits.
- `socialcrawl <workflow> "<input>"`: prints the price, runs inside the budget and your balance, and writes the run folder (`report.html`, `report.md`, `card.svg`, `data/*.csv`, `responses.jsonl`, `evidence.json`, `run.json`).
- `socialcrawl <workflow> --help`: the workflow's usage, examples, its own options and what a run may spend.
- Workflows: `social-viral`, `social-pulse`, `social-presence`, `linkedin-marketing`, `tiktok-marketing`, `instagram-marketing`, `youtube-marketing`, `x-marketing`, `competitor-research`, `post-tracker`, `video-teardown`, `social-teardown`, `reddit-marketing`.
