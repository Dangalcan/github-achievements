# The GitHub achievements album 🏆

[Español](README.md) · **English**

[![Guide cover with illustrations of six achievements](docs/en/og.png)](https://achievements.dangalcan.com/en/)

A guide to GitHub profile achievements: which ones you can earn today, the tiers of each one, the risks, and the ones that are never coming back.

**[Open the web version](https://achievements.dangalcan.com/en/)**, with illustrations and a progress checker.

*Last reviewed: December 27, 2026.*

> [!WARNING]
> **Achievements are arriving late.** In September 2026 GitHub [acknowledged delays](https://github.com/orgs/community/discussions/203416) of several days in awarding and showing them, with no date for a fix. The notice was still open at the last review. If you meet the requirements and don't see the achievement, don't repeat the action: wait.

## Contents

- [Summary and tiers](#summary-and-tiers)
- [Achievements you can earn](#achievements-you-can-earn)
- [Achievements you can no longer earn](#achievements-you-can-no-longer-earn)
- [Risks and warnings](#risks-and-warnings)
- [Why your achievement isn't showing up](#why-your-achievement-isnt-showing-up)
- [Privacy and visibility](#privacy-and-visibility)
- [Badges that aren't achievements](#badges-that-arent-achievements)
- [Where the facts come from](#where-the-facts-come-from)
- [Contributing](#contributing)

## Summary and tiers

Some achievements have tiers. The first is the base one, with no label. The next ones add `x2` (bronze), `x3` (silver) and `x4` (gold) to the badge.

| Achievement | What counts | Base | Bronze x2 | Silver x3 | Gold x4 |
| --- | --- | ---: | ---: | ---: | ---: |
| [Pull Shark](#pull-shark) | Your merged pull requests | 2 | 16 | 128 | 1024 |
| [Pair Extraordinaire](#pair-extraordinaire) | Merged pull requests with co-authored commits | 1 | 10 | 24 | 48 |
| [Galaxy Brain](#galaxy-brain) | Accepted answers in Discussions | 2 | 8 | 16 | 32 |
| [Starstruck](#starstruck) | Stars on a repository you created | 16 | 128 | 512 | 4096 |
| [Finishing Touch](#finishing-touch) | Pull requests that improve GitHub's interface | 1 | 4 | 16 | 32 |
| [Quickdraw](#quickdraw) | Closing an issue or pull request in under 5 minutes | 1 | – | – | – |
| [YOLO](#yolo) | Merging a pull request without review | 1 | – | – | – |
| [Public Sponsor](#public-sponsor) | Sponsoring someone on GitHub Sponsors | 1 | – | – | – |

## Achievements you can earn

### Pull Shark

**Tiers:** 2 · 16 · 128 · 1024 merged pull requests.

**How to earn it**

1. Pick a project you already use: you know its bugs and its docs.
2. Look for issues labeled [`good first issue`](https://github.com/search?q=label%3A%22good+first+issue%22+state%3Aopen&type=issues).
3. Read `CONTRIBUTING.md` and comment on the issue before you start.
4. Open a small pull request that solves one thing.

**Good to know**

- Pull requests count, not commits. One with 50 commits counts as one.
- Pushing straight to `main` doesn't count.
- Work that stays in a fork doesn't count: it has to be merged into the original repository.
- Reports conflict on whether pull requests in your own repositories count. GitHub doesn't say.

**Risk:** sending trivial changes in bulk wastes maintainers' time and can be treated as spam.

### Pair Extraordinaire

**Tiers:** 1 · 10 · 24 · 48 merged pull requests with co-authors.

**How to earn it**

If you wrote something with another person, add them at the end of the commit message, after a blank line:

```text
Fix the cart total

Co-authored-by: Name <email@example.com>
```

**Good to know**

- The email must be linked to that person's GitHub account. If they keep it private, they can give you their `noreply` address. See the [official docs](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors) for details.
- The line goes in the commit message. It does nothing in the pull request description.
- Since October 2026 [several people report](https://github.com/orgs/community/discussions/210202) that this achievement isn't updating.

**Risk:** adding someone who didn't take part misstates who wrote the code, and it stays in the Git history.

### Galaxy Brain

**Tiers:** 2 · 8 · 16 · 32 accepted answers.

**How to earn it**

1. Find projects you know well that have the **Discussions** tab turned on.
2. Reply in question-and-answer categories, the ones where an answer can be accepted.
3. Include a working example and link to the docs.

**Good to know**

- According to the community, answers to your own questions don't count.
- Answers in [GitHub Community](https://github.com/orgs/community/discussions) don't count: GitHub [turned achievements off there](https://github.com/orgs/community/discussions/106536) because of spam.

**Risk:** this one carries the most explicit warning. GitHub mentions blocks, suspension and account termination for anyone who spams its community to get it.

### Starstruck

**Tiers:** 16 · 128 · 512 · 4096 stars on a single repository.

**How to earn it**

1. Solve a specific problem, even a small one.
2. Use the first lines of the README to say what it does and how to use it.
3. Add a screenshot or an example.
4. Share it where the people who need it are.

**Good to know**

- Stars on different repositories don't add up.
- The repository must have been created by your account.

**Risk:** buying or trading stars. GitHub's policies ban rank abuse and secondary markets for inauthentic activity. A [study on fake stars](https://arxiv.org/abs/2412.13459) also finds that the boost lasts less than two months and then backfires.

### Quickdraw

**Tiers:** none. You earn it once.

**How to earn it:** close an issue or a pull request within 5 minutes of opening it. It usually comes on its own: you open something by mistake, notice it's a duplicate and close it.

**Risk:** opening fake issues in other people's projects. Each one sends notifications to the maintainers.

### YOLO

**Tiers:** none. You earn it once.

**How to earn it:** merge a pull request of yours that nobody reviewed. It's what normally happens if you work alone and use pull requests in your own repositories.

**Good to know:** at first it seemed you had to assign someone as a reviewer. According to the community, [that stopped being necessary in 2022](https://github.com/Schweinepriester/github-profile-achievements/discussions/6).

**Risk:** skipping review in a shared project or removing a branch's protection. A bug in production costs more than a badge.

### Public Sponsor

**Tiers:** none. Sponsoring more people doesn't upgrade it.

**How to earn it**

1. Think about which projects you use often. [Explore GitHub Sponsors](https://github.com/sponsors/explore) shows who maintains your dependencies.
2. Go to their profile and click **Sponsor**.
3. Choose a tier or an amount, and whether to pay once or monthly.
4. Decide who can see the sponsorship and confirm.

**Good to know**

- You need a verified email address and a payment method.
- GitHub doesn't document a minimum for the achievement. In the community [people say](https://github.com/Schweinepriester/github-profile-achievements/discussions/628) 1 USD is enough.
- It isn't confirmed that a private sponsorship counts.

**Risk:** **monthly** payments renew until you cancel them. To pay just once, choose **One-time**. GitHub awards the achievement, not the person you sponsor: be wary of anyone selling it.

### Finishing Touch

**Tiers:** 1 · 4 · 16 · 32 merged pull requests.

**How to earn it:** GitHub awards it for pull requests that improve the quality of its own interface. In practice it seems reserved for people who work on GitHub's code: on the profile we checked, every pull request that counted was inaccessible.

**Risk:** none, but it isn't a realistic goal unless you work there.

## Achievements you can no longer earn

If you see one of these on a profile, it's genuine and has a date. Nobody can get it today, so any tutorial that promises it is outdated or lying.

| Achievement | What it rewarded | Why it isn't available |
| --- | --- | --- |
| **Arctic Code Vault Contributor** | Having contributed to repositories in the [GitHub Archive Program](https://archiveprogram.github.com/) | The code snapshot for the Arctic vault was taken on February 2, 2020 |
| **Mars 2020 Contributor** | Having contributed to repositories used by the Mars 2020 mission's helicopter | It was awarded in April 2021 to people who had already contributed |
| **Heart On Your Sleeve** | Reacting with ❤️ on GitHub | It was an experiment. It came back by mistake on March 27, 2026, and GitHub [confirmed it is no longer available](https://github.com/orgs/community/discussions/190842) |
| **Open Sourcerer** | Pull requests merged in several public repositories | Same as above: a retired experiment |

The community documented tiers for the two experimental ones: 16 and 128 reactions for Heart On Your Sleeve (gold is unknown), and 8, 16 and 64 pull requests for Open Sourcerer.

There are also three internal achievements for GitHub staff: **Proxima Pioneer**, **Proxima Staffshipper** and **Proxima Staffuser**.

## Risks and warnings

| Practice | What can happen |
| --- | --- |
| Buying, selling or trading stars | The [acceptable use policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies) ban rank abuse and markets for inauthentic activity. GitHub can remove content, and suspend or terminate the account |
| Spamming GitHub Community | [Removed content, blocks, suspension or account termination](https://github.com/orgs/community/discussions/106536) |
| Using a second account to accept your answers or star yourself | Fake accounts are banned by the same policies |
| Giving your password or a token to a script that "unlocks" achievements | Whoever controls it can act as you and read your private repositories |
| Paying someone to give you an achievement | You lose the money: only GitHub awards them |
| Filling your profile with test repositories | Anyone who looks at your profile will notice. An achievement can link to the activity that earned it |

> [!TIP]
> Achievements are a souvenir of what you've done, not proof of skill. One well-kept project says more about you than any badge.

## Why your achievement isn't showing up

Go through the list in order:

1. **Delay.** Up to 24 hours is normal, but with the [current incident](https://github.com/orgs/community/discussions/203416) it can be several days.
2. **Hidden achievements.** Check that **Show Achievements on my profile** is selected in your [settings](https://github.com/settings/profile).
3. **Private activity.** It only counts if you have private contributions turned on.
4. **Unverified email.** Use `git config user.email` to check that the email on your commits is on your account.
5. **Work in a fork.** It has to be merged into the original repository.
6. **Wrong branch.** The changes must reach the default branch.

If everything is right and days keep passing, contact [GitHub Support](https://support.github.com/).

**Can you lose an achievement?** The [guide posted in GitHub's community](https://github.com/orgs/community/discussions/176080) says most are permanent. Even so, some users say they dropped a tier after deleting the repositories that counted or making them private. It isn't confirmed; if in doubt, archive them instead of deleting them.

## Privacy and visibility

- **Hide them all:** in [Settings](https://github.com/settings/profile), under *Profile settings*, deselect **Show Achievements on my profile** and click **Update preferences**.
- **Hide just one:** open your profile, click the achievement and then the eye icon. You will still see it, but nobody else will.
- **What others see:** opening an achievement shows the date and, sometimes, the pull request or issue that earned it. If it's in a repository they can't access, they see *inaccessible*.

More in the [official docs](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/manage-visibility-settings-for-private-contributions-and-achievements).

## Badges that aren't achievements

Profiles can also show **highlights**, which depend on your account or on a program: GitHub Pro, Developer Program Member, Security Bug Bounty Hunter, GitHub Campus Expert and Security Advisory Credit. Some, like GitHub Pro, disappear when the subscription ends.

## Where the facts come from

GitHub doesn't keep an official page with all the criteria. That's why we say how far you can trust each fact:

| Reliability | What it covers | Source |
| --- | --- | --- |
| **High** | What each achievement rewards, the tiers of Pull Shark, Galaxy Brain, Starstruck and Finishing Touch, and the 5-minute Quickdraw limit | Text GitHub shows when you open the achievement on public profiles |
| **High** | Retired experimental achievements, delays, penalties for spam | Notices from the GitHub team in its community |
| **Medium** | Pair Extraordinaire tiers, reasons an achievement doesn't show up | [GitHub community guide](https://github.com/orgs/community/discussions/176080) and [github-profile-achievements](https://github.com/Schweinepriester/github-profile-achievements) |
| **Low** | The 1 USD minimum, private sponsorships, pull requests in your own repositories, losing tiers | Reports from users |

## Contributing

Is something outdated or missing? Open an issue or a pull request with a link that proves it, such as a public profile, the docs or a GitHub announcement. English and Spanish are both welcome.

The guide lives in four files: `README.md` and `docs/index.html` in Spanish, `README.en.md` and `docs/en/index.html` in English. If you change a fact, update all four. If you only speak one of the languages, say so in the pull request and we'll translate the rest.

<!-- Uncomment once GitHub approves the account on GitHub Sponsors (see the note in README.md).

## Support this guide

The guide is free and always will be. If it helped you, you can [support it on GitHub Sponsors](https://github.com/sponsors/Dangalcan) to help keep it up to date. If you're only going to sponsor one project, choose the one you use most first.

-->

## License

[MIT](LICENSE). Independent project, not affiliated with GitHub. GitHub and the achievement names are trademarks of their owners. The illustrations on the website are original.
