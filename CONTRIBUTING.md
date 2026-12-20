# Contributing to Awesome Work IQ

Thanks for helping make Work IQ resources easier to discover.

## Suggest a resource

The easiest way is to [open a resource suggestion](https://github.com/janegilring/awesome-work-iq/issues/new?template=suggest-resource.yml). You can also open a pull request that adds the resource to the most relevant section of `README.md`. Either way, include:

- A descriptive name and a direct public URL to the original source.
- A brief, factual description of what it does or teaches.
- Why it's specifically relevant to Work IQ.
- Any significant prerequisites, such as a Microsoft 365 Copilot license, usage-based billing, preview access, or administrator consent.
- Whether you're the author or are otherwise affiliated with it. Self-submissions are welcome.

## What belongs here

A resource is a good fit when it:

- Uses, extends, explains, or evaluates Work IQ. Broader Microsoft IQ resources (Fabric IQ, Foundry IQ) belong in **Microsoft IQ context**, and only when they help explain Work IQ.
- Is publicly accessible without signing in to an organization.
- Has substantive technical content: documentation, source code, a complete example, a hands-on tutorial, or a technical talk.

We don't list:

- Promotional landing pages with little technical substance, link aggregators, or shortened URLs when the original source is available.
- Duplicates of resources that are already listed. Link a repository once and mention its notable parts in the description.
- Empty repositories, unmodified forks, or projects that don't work with Work IQ.
- Tenant data, secrets, internal-only documentation, non-public code, or details of unannounced features.

## Entry format

```markdown
- [Name](https://example.com/original-source) *(community)* - What it does, in one or two sentences.
```

- Unmarked entries are published by Microsoft. Mark every independently maintained resource with *(community)*, and don't describe it as an official Microsoft product.
- Add *(preview)* when Microsoft documents the feature as preview.
- Base descriptions on the resource's actual content. Avoid superlatives, and don't claim a project is production-ready or supported unless its source says so.
- Microsoft Learn links shouldn't include a locale (use `learn.microsoft.com/microsoft-365/...`, not `learn.microsoft.com/en-us/microsoft-365/...`).
- Within a section, list Microsoft resources first, then community resources.
- Note when a community project was last updated before a significant Work IQ change, such as general availability in June 2026.

## Maintenance

- A [link check](.github/workflows/link-check.yml) runs on pull requests that change Markdown and weekly on the default branch. The weekly run opens an issue when links break.
- Use [Report a problem](https://github.com/janegilring/awesome-work-iq/issues/new?template=report-problem.yml) for broken links, outdated descriptions, or projects that no longer fit.
- Entries may be removed when their links stay broken, the project is archived or clearly abandoned and no longer works with Work IQ, or a better resource replaces them.

## Pull requests

Keep changes focused and fill in the pull request checklist. Maintainers may edit descriptions, move entries between sections, or decline submissions that don't fit the list's scope.

## Code of conduct

Be respectful and constructive in issues and pull requests.
