# Embedded Wizardry Default Community Files

The default issue templates for every repository in the Embedded-Wizardry-LLC organization on
GitHub. A repository with no `.github/ISSUE_TEMPLATE` folder of its own offers the templates kept
here when someone opens an issue in it. Nothing here builds or runs.

## Requirements

- Write access to this repository, to change a template.
- None to use one: GitHub serves them on each repository's New issue page.

## Repository Name and Visibility

GitHub reads an organization's default community files only from a repository named `.github`, so
this repository keeps that name instead of the `emb_wiz_` name every other company repository
takes. GitHub's documentation says "The `.github` repository must be public", and its defaults then
apply to the organization's private repositories too. It holds templates only, and nothing that
names a client, a product, or a person.

## Changing a Template

Each template is the text the company's GitHub issue rules embed, kept word for word in step with
them. A change goes to those rules first and is copied here in a pull request into `dev`, which is
the only branch, since this repository never releases. A template takes effect once it is on `dev`.

## Documentation

| Document | What it holds |
|---|---|
| GitHub issue rules, `references/github-issues.md` in `emb_wiz_ai_standard` | How an issue is typed, titled, written, related, and closed, and the source text of each template |
| [GitHub's page on default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) | Which files GitHub serves from this repository and to which repositories |

## Project Structure

```
.github/
    README.md            What this repository is and why it is named as it is.
    .gitignore           Files kept out of the tree.
    .gitattributes       Line endings, set by the repository.
    .github/
        ISSUE_TEMPLATE/
            bug.md       Bug report: Problem, Steps, Where, Proposed Fix, Done When.
            feature.md   Feature request: Problem, Reference, Proposed Fix, Done When.
            task.md      Task: Problem, Proposed Fix, Done When.
            config.yml   Keeps a blank issue on offer beside the three templates.
```
