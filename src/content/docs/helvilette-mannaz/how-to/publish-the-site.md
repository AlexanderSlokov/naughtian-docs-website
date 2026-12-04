---
title: Publish the site
description: Copy user pages from each project repository into the site repository in one commit.
---

This page shows how to publish user pages from every project in `mannaz.yaml` into
`naughtian-website`.
The `mannaz publish` command builds one fast-forward commit on the site branch, so
Vercel builds the updated site after one push.
The task is done when `mannaz status` reports every project `up to date`.

## Before you begin

You need the following tools:

- Go 1.27 or later, to build `mannaz`.
- `git`, with push access to `naughtian-website`.

You also need two local clones:

- A clone of `naughtian-website`, the site repository.
- A clone of `helvilette-mannaz`, to build the tool.

To build the tool, run the following command in the `helvilette-mannaz` clone:

```shell
make build
```

The command writes the binary to `bin/mannaz`.

## Steps

1. Add each project to `mannaz.yaml` (version 2) at the root of `naughtian-website`.
   The following entry is the one for Helvilette Mannaz itself:

    ```yaml
    version: 2
    projects:
      - name: helvilette-mannaz
        repository: https://github.com/AlexanderSlokov/helvilette-mannaz.git
        branch: main
        source: docs
        target: src/content/docs/helvilette-mannaz
        exclude:
          - plans/**
          - references/ADRs/**
    ```

    The fields mean the following:

    - `branch` is the project branch that Mannaz reads.
    - `source` is the folder in the project that holds its documentation.
    - `target` is the folder in `naughtian-website` that receives user pages.
    - `exclude` lists paths under `source` that stay in the project only, such as plans
      and decision records.

1. Run `pnpm build` in `naughtian-website` when you change `mannaz.yaml` or sidebar
   entries, and push `main` to GitHub.

1. Run `mannaz publish` with the path to the site clone:

    ```shell
    bin/mannaz publish --site ../naughtian-website
    ```

    The output is similar to this:

    ```console
    helvilette-mannaz: published (project 729922b4d0a1)
    site: pushed 4a1b9c2d3e4f to main
    ```

1. Run `mannaz status` to confirm that every project matches the site:

    ```shell
    bin/mannaz status --site ../naughtian-website
    ```

    The output is similar to this:

    ```console
    helvilette-mannaz: up to date (project 729922b4d0a1)
    ```

## Discussion

### Adopting an existing site folder

Before a project's first publish, its `target` folder in `naughtian-website` may already
hold differing pages.
Without `--adopt`, Mannaz reports drift so it does not overwrite site pages by mistake.
Run `mannaz publish --adopt <project>` once to replace that folder and write the first
`Mannaz-Project-Rev` trailer:

```shell
bin/mannaz publish --site ../naughtian-website --adopt helvilette-mannaz
```

After a project has a `Mannaz-Project-Rev` trailer on the site branch, `--adopt` fails
and changes nothing.

### Fixing drift in the site

When someone edits a file under `target` directly in `naughtian-website`, the next
`mannaz publish` stops for that project, prints the differing files to stderr, and goes
on with the other projects.
To fix drift, move any needed edits into the project's `docs/` folder, revert the direct
edits in `naughtian-website`, and run `mannaz publish` again.

## What's next

- [Helvilette Mannaz](/helvilette-mannaz/) gives an overview of the one-way model.
