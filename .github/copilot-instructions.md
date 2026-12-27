# MavFi Foundation private repository Copilot instructions

<!-- Shared public instruction source commit: e595932cbe411203d8f2fa6bd9d59a2bd0ad9a05; local update pending review. -->
<!-- Shared private instruction source commit: 4ec325e0f0f547e0a7ae8c83d9da372de02aec48; local update pending review. -->
<!-- BEGIN shared private instructions -->
Apply these instructions to all work, especially reviews, when this file is
available. Also apply the public instructions in
`MavFi-Foundation/.github/.github/copilot-instructions.md`. These files
are not automatically inherited by other repositories.

Before relying on a copied private instruction block, compare it with the
current default-branch version of
`MavFi-Foundation/.github-private/.github/copilot-instructions.md` when
authorized and accessible. If it differs, is missing, or cannot be checked,
report the limitation privately to an authorized maintainer. Do not claim
that a review used current private guidance without verification.

## Required context

- Consult the task-relevant policies, recommendations, decisions, and project
  guidance in `mff-docs-public`, `mff-docs-private`, and the repository being
  changed. For website work, consider the publishing guidance in
  `mff-public-website` even though its source is private. Check whether each
  source is adopted, proposed, or a draft, and honor its actual scope.
- Check current governing records and approval status before relying on
  governance or legal claims. Draft 501(c)(3) materials are not evidence of
  adoption or tax-exempt recognition. Seek qualified advice when needed;
  never claim that an AI review establishes legal compliance.
- Access is not guaranteed. If a relevant source is unavailable, do not
  infer its contents or claim a complete review. Report the limitation in
  an appropriately private setting and request an authorized maintainer.

## Disclosure boundary

- Never put private-source information or private repository names in public
  output, including review comments, PR descriptions, commits, branches, logs,
  generated artifacts, or deployed websites. Treat uncertain destinations
  as public. Do not assume that material is publishable because a repository
  is private or a draft is labeled public.
- Use independently verifiable public sources and required approvals for
  public statements. Do not reveal private details indirectly through an
  explanation, citation, suggested fix, identifier, or inference.
- For a finding dependent on private information, use the private handoff in
  `mff-docs-private` under "Private review handoff". Create or update a
  restricted record only when authorized and when its audience is entitled
  to the information; otherwise ask an authorized maintainer to do so.
  Do not store credentials, sensitive personal data, or restricted records
  there. Use a more restricted approved channel if needed.
- A public comment must contain only the generic handoff text and an opaque,
  non-sensitive reference if one has been recorded. Never include a private
  link or explanation. If a record cannot be made, use the documented
  fallback and explicitly report the limitation privately. Do not claim a
  record, notification, or review happened unless it actually did.
<!-- END shared private instructions -->

<!-- BEGIN shared public instructions -->
Apply these instructions to all work, including code review. Check the
relevant project instructions and the public guidance in
[mff-docs-public](https://github.com/MavFi-Foundation/mff-docs-public).
Determine whether each document is adopted, proposed, or a working draft;
do not turn recommendations into requirements. If relevant guidance cannot
be accessed or its status is unclear, say so and ask a maintainer rather
than inventing a rule or claiming the review is complete.

Before relying on a repository's shared instructions, compare them with the
current public instructions in
[`MavFi-Foundation/.github`](https://github.com/MavFi-Foundation/.github/blob/main/.github/copilot-instructions.md)
when accessible. If they differ, are missing, or cannot be checked, report
the limitation and ask a maintainer to reconcile them; do not claim that the
review used current guidance. Follow the repository's own instructions too.

## Public information and accuracy

- Treat issues, pull requests, comments, commits, branches, logs, artifacts,
  documentation, and deployed sites as public when their audience is public
  or uncertain, even if the source repository is private.
- Never disclose private-source information, including private repository
  names, paths, links, quotations, paraphrases, or identifying context, in
  public output. Do not copy secrets, personal information, or other
  non-public material. A fact is not cleared for publication merely because
  it appears in a private draft; verify it independently against an appropriate
  public source and obtain any required approval.
- If a finding depends on non-public information, do not publish its details
  or an actionable fix that reveals them. Use the organization's private
  maintainer handoff; a public comment, if appropriate, must be generic and
  contain no sensitive context. If a safe handoff is unavailable, stop and
  request maintainer assistance without exposing the information.
- Verify public claims about the Foundation, its legal and tax status,
  governance, policies, programs, services, funding, projects, and
  capabilities against current, appropriate public sources. Distinguish
  plans and aspirations from existing operations and adopted decisions.
  Do not assert legal compliance or tax treatment without qualified review.
  Flag uncertainty and refer legal, regulatory, and nonprofit questions to
  authorized maintainers and qualified professionals.
- Check permission, licensing, attribution, accessibility, and appropriate
  handling of data and assets before publication. Do not invent a reporting
  channel, policy, approval, or commitment.

## Implementation and review

- Follow applicable adopted policies, project conventions, licenses, and
  task-relevant guidance. Make focused changes, preserve intended behavior,
  and run appropriate tests or other verification; report any limitations.
- In reviews, check for correctness, security, privacy, accessibility, and
  misleading organizational or nonprofit claims as relevant to the change.
  Report actionable, evidenced findings without overstating certainty or
  exposing private information. A review is not a legal opinion or a
  guarantee of compliance.

## Commit messages

- Agents and projects SHOULD use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
  as the default commit-message format.
- A project MAY use an alternate format when that format provides a clear
  benefit to the project. Any project-specific convention SHOULD be documented.
- When using Conventional Commits, the format SHOULD be:

  ```text
  <type>[optional scope]: <short description>

  [optional body]

  [optional footer(s)]
  ```

- Commit types SHOULD be concise, such as `fix`, `feat`, `enhance`, `docs`, `refactor`,
  `test`, or `chore`.
- When the change is for an issue, `(#<issue-number>)` SHOULD be used as the optional
  scope only when that placement is useful; otherwise place issue references
  in the footer.
- The subject SHOULD be short and closely aligned with the issue title.
- The body MAY be used when useful. It SHOULD include relevant issue context and
  implementation or refactoring details that are not apparent from the diff.
- Issue-closing references SHOULD be in the footer, such as `Fixes #123`.
- Commit messages SHOULD NOT list every file or provide an exhaustive summary
  of the diff.
<!-- END shared public instructions -->
