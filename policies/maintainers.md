# Accord Project Maintainers

This document sets out the requirements, responsibilities and process for
becoming, and remaining, an Accord Project maintainer.

The Technical Steering Committee (TSC) adopts it under section 2(i) of the
[Technical Charter](../accord-project-technical-charter.md),
which lets the TSC "set requirements for the promotion of Contributors to
Maintainer status" and publicly document project roles. Changes to this document
need a TSC decision under section 3 of the Charter.

## Where maintainers are recorded

[`maintainers.yaml`](https://github.com/accordproject/technical-steering-committee/blob/main/maintainers.yaml) in the
[technical-steering-committee](https://github.com/accordproject/technical-steering-committee) repository is the single source of
truth for who maintains what. Everything else follows it:

| Record | Role | Kept in step by |
| --- | --- | --- |
| [`maintainers.yaml`](https://github.com/accordproject/technical-steering-committee/blob/main/maintainers.yaml) | **Source of truth.** Each project area, its repositories, its GitHub team and its maintainers. | A pull request to the technical-steering-committee repository, linked to the approving issue. |
| GitHub teams (`@accordproject/maintainers-<area>`, each a child of `@accordproject/maintainers`) | Grants write access and review rights. Mentioning `@accordproject/maintainers` reaches every maintainer. | An org owner, when the registry pull request merges. |
| `CODEOWNERS` in each repository | Requests reviews from the area's team, never from named people. | Set once per repository; rarely changes. |
| `MAINTAINERS.md` in each repository | A pointer for contributors browsing that repository. | Links to this file and the area's entry; lists no names, so it cannot drift. |
| Tooling, such as `config/people.yaml` in [virtual-agent-org](https://github.com/accordproject/virtual-agent-org) | Reads the registry. | Keeps only tool-specific fields, such as chat ids; never a second list of who maintains what. |

## Roles

**Contributor.** Anyone who contributes code, documentation, reviews, issues,
designs or community support. No approval is needed.

**Maintainer.** A contributor trusted to review and merge changes, cut releases
and steer the technical direction of one or more *project areas* (for example
Concerto, or Templates). Maintainers hold write access to the repositories in
their area through its GitHub team.

**Emeritus maintainer.** A former maintainer who has stepped back. We list them to
credit their work; they hold no write access and can return through a short
re-activation (see below).

**TSC member.** Elected under section 5 of the Charter. Every TSC member is a
maintainer of the `community` area (governance, docs and project tooling) for
their term, without a nomination; membership of any other area follows the
process below. A maintainer is not a TSC member unless elected.

Earlier documents in the technical-steering-committee repository used the term *Committer*. This policy
replaces it with *Maintainer*.

## Requirements

A nominee should show all of the following, normally over at least three months
of activity in the area. The numbers are guidance for the approvers, not a quota.

1. **Sustained, substantive contribution.** Typically five or more merged pull
   requests of substance (features, fixes, significant docs) in the area.
2. **Review track record.** Typically ten or more pull request reviews in the
   area that other maintainers found useful.
3. **Technical judgement.** Understands the area's design, its compatibility
   promises and its release process, and has shown it in discussion.
4. **Conduct.** Follows the [LF Projects Code of Conduct](https://lfprojects.org/policies/code-of-conduct/),
   the [AI Usage Policy](ai-usage.md)
   and the DCO sign-off rules, and treats contributors with care.
5. **Sponsorship.** At least one existing maintainer of the area supports the
   nomination. Where an area has no active maintainer, a TSC member may sponsor.
6. **Account security.** Two-factor authentication is on for the nominee's GitHub
   account.

## Responsibilities

Maintainers of an area:

- Triage new issues and pull requests, and aim to give a first response within
  five working days.
- Review and merge pull requests. A change needs approval from a maintainer who
  is not its author before it merges.
- Keep the default branch releasable: CI passing, dependencies current.
- Cut releases and publish release notes, following the area's release process.
- Handle security reports privately, following the repository's `SECURITY.md`.
- Mentor contributors, and look out for the next maintainers.
- Join the Technology Working Group call when their area is on the agenda, and
  bring decisions that cross areas, or change compatibility, to the TSC.
- Tell the other maintainers of the area when they will be unavailable for an
  extended period.

## Becoming a maintainer

1. **Nominate.** Anyone, including the nominee, opens a
   [Maintainer nomination](https://github.com/accordproject/technical-steering-committee/issues/new?template=maintainer-nomination.md)
   issue in the technical-steering-committee repository. It names the area, links evidence for each
   requirement, and names the sponsoring maintainer.
2. **Accept.** The nominee confirms on the issue that they accept the
   responsibilities above.
3. **Decide.** The existing maintainers of the area vote on the issue (👍 / 👎
   or a comment). The nomination passes when a majority of them approve and no
   TSC member objects within **7 days**. An objection, or an area with fewer than
   two active maintainers, sends the decision to the next TSC meeting, decided
   under section 3 of the Charter.
4. **Record.** The sponsor opens a pull request adding the nominee to
   `maintainers.yaml`, linking the issue. A TSC member merges it.
5. **Onboard.** An org owner then:
   - adds the new maintainer to the area's GitHub team, by running
     `ruby Tools/maintainers/sync-teams.rb` from the technical-steering-committee
     repository;
   - adds them to the maintainer roles in Discord;
   - updates any tooling that reads the registry;
   - announces the new maintainer in Discord `#announcements`.

The nomination issue closes once onboarding is done.

## Stepping back and removal

- **Stepping back.** A maintainer may move to emeritus at any time by opening a
  pull request to `maintainers.yaml`.
- **Inactivity.** A maintainer with no reviews, merges or releases in their area
  for six months is asked by the TSC Chair whether they wish to continue. With no
  reply within 30 days, they move to emeritus.
- **Re-activation.** An emeritus maintainer may return with the approval of one
  current maintainer of the area, recorded in a pull request to `maintainers.yaml`.
- **Removal.** The TSC may remove a maintainer for a breach of the Code of
  Conduct or of this policy, by a TSC decision under section 3 of the Charter.

When someone leaves an area, an org owner removes them from its GitHub team and
Discord roles in the same week.

## Reviewing this list

The TSC reviews `maintainers.yaml` against GitHub team membership and recent
activity once a year, and after each TSC election.
