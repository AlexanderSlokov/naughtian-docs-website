---
title: Adopt a project
description: Bring a project that already has its own docs folder under Mannaz, so the origin and the project hold the same pages.
---

This page shows how to make an existing project a replica of the origin when the
project already has pages in its `docs/` folder.
Before the first sync, Mannaz treats every page in the project as an edit that the
origin does not have, and `mannaz push` stops.
Adoption merges the two sets of pages first, and then records the first sync with
`mannaz push --adopt`.
The task is done when `mannaz status` reports the project `up to date`.

The examples on this page come from the adoption of Kallisto on 2026-11-15.

## Before you begin

You need the tools and clones from
[Push a replica](/helvilette-mannaz/how-to/push-a-replica/), and a clone of the project
next to the origin clone.

During the adoption, nobody edits the project's `docs/` folder outside this work.

## Steps

1. Check the project for false drift.
   Mannaz compares Git blob IDs, so a file that Git converts on checkout looks like an
   edit.
   Run the following commands in the `helvilette-mannaz` clone:

    ```shell
    git -C ../naughtian-kallisto ls-files --eol docs | grep crlf
    grep filter=lfs ../naughtian-kallisto/.gitattributes
    ```

    Continue when both commands print nothing.
    A file with CRLF line endings or a Git Large File Storage (LFS) filter gives false
    drift.

1. In a branch of the project, merge the origin's pages with the project's pages.
   Copy the project's folder from the origin into `docs/`, and use the following
   rules:

    - When both versions cover the same topic, the project's facts win.
      When the origin's page is a later rewrite of the project's page, keep the
      origin's wording and add the facts that only the project has.
    - Each page that goes to the site has a `title` in its frontmatter, sits in one of
      the four Diátaxis folders, and links to other pages with site paths, such as
      `/kallisto/references/configuration/`.
    - A page stays in the project when a reader does not need it to understand and
      operate the project, such as decision records, plans, and benchmark data.
    - A `README.md` file that stays in the project needs its own `exclude` line.
      Starlight builds a `README.md` file in the origin as a page named `readme`.

    Merge the pull request in the project with a merge commit.

1. In a branch of the origin, copy the pages that go to the site over the project's
   folder, and add the project to `mannaz.yaml`.
   The `exclude` list names every page that stays in the project.
   The following entry is the one for Kallisto, with part of its `exclude` list:

    ```yaml
      - name: kallisto
        repository: https://github.com/AlexanderSlokov/Naughtian-Kallisto.git
        branch: main
        source: src/content/docs/kallisto
        target: docs
        exclude:
          - README.md
          - kallisto.png
          - explanation/how-to-create-naughtian-kallisto/**
          - operations/**
          - references/ADRs/**
          - references/benchmarks/**
    ```

    A pattern that ends in `/**` matches a folder and everything in it.
    Any other pattern matches one path, so `*/README.md` matches a `README.md` file
    one folder deep and no deeper.

1. Commit the change, and check it with `mannaz status` against the origin branch.
   The following command uses the branch `kallisto-replica`:

    ```shell
    bin/mannaz status --origin ../naughtian-website --origin-ref kallisto-replica
    ```

    The output is similar to this:

    ```console
    helvilette-mannaz: up to date (origin d368cbfd2d8a)
    kallisto: drift, 19 files differ from the origin (no earlier sync found)
    mannaz: 1 of 2 replicas failed: kallisto; expected each replica to match the origin, see the lines above
    ```

    This drift is expected before the first sync.
    The number of files is the number of pages that go to the site.
    A larger number means the `exclude` list misses a page that stays in the project.

    Run `pnpm build` in the origin, and merge the pull request.

1. Update the local `main` branch of the origin, and adopt the project:

    ```shell
    git -C ../naughtian-website fetch origin main:main
    bin/mannaz push --adopt kallisto --origin ../naughtian-website
    ```

    The output is similar to this:

    ```console
    kallisto: pull request opened (origin 5c910ec8a8be) https://github.com/AlexanderSlokov/Naughtian-Kallisto/pull/63
    ```

    The pull request changes no file.
    Its commit carries the `Mannaz-Origin-Rev` trailer, which is the baseline for every
    later drift check.
    A changed file means the project and the origin differ, so stop and find out why
    before the merge.

1. Merge the sync pull request in the project with a merge commit, and run
   `mannaz status`:

    ```shell
    bin/mannaz status --origin ../naughtian-website
    ```

    The output is similar to this:

    ```console
    helvilette-mannaz: up to date (origin 5c910ec8a8be)
    kallisto: up to date (origin 5c910ec8a8be)
    ```

## Discussion

Until the sync pull request is merged, `mannaz status` still reports drift for the
project, because the trailer is on the `mannaz/sync` branch and the project's `main`
branch has none.

`--adopt` works only before the first sync.
After the trailer is on the project's branch, the flag fails and writes nothing, so it
cannot hide drift.
The output is similar to this:

```console
mannaz: replica kallisto branch "main" already has a Mannaz-Origin-Rev trailer naming origin commit 5c910ec8a8be, expected --adopt only before the first sync, so run mannaz push without --adopt
```

After the adoption, the origin wins.
To change a page that goes to the site, change it in the origin and run `mannaz push`.

## What's next

- [Push a replica](/helvilette-mannaz/how-to/push-a-replica/) shows the sync after
  each change in the origin.
