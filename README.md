# EMDA course website (Quarto)

Source for <https://ropes-lab.github.io/emda>, built with [Quarto](https://quarto.org).
It mirrors the earlier Just the Class (Jekyll) site.

## Where to edit what

| To change…                          | Edit                                   |
|:------------------------------------|:---------------------------------------|
| Course info (landing page)          | `index.qmd`                            |
| Policies and grading                | `policies.qmd`                         |
| Weekly schedule                     | `schedule.qmd`                         |
| Instructors and TAs                 | `team.yml` (photos go in `images/`)    |
| Sidebar order, top links, footer    | `_quarto.yml`                          |
| Colors and layout                   | `styles.scss`                          |

All pages are plain Markdown. You do not need to touch `_staffer.ejs`.

### Schedule entries

Each module is a heading followed by a card (`::: module` … `:::`). A session is a date,
a line starting with `:   `, and content indented by four spaces:

```markdown
## Module I: Resource Adequacy and Capacity Markets

::: module
Feb 1
:   [Lecture]{.label .label-blue}

    - Resource adequacy, reliability metrics
    - [Slides](materials/module1-slides.pdf)

Feb 8
:   [Workshop]{.label .label-green}
    [Quiz]{.label .label-red}

    - Guided workshop
:::
```

Label colors: `.label-blue`, `.label-green`, `.label-red`, `.label-purple`,
`.label-yellow`, `.label-grey`.

### Staff

Add a block to `team.yml`:

```yaml
- name: Jane Doe
  role: Teaching Assistant   # Professor | Instructor | Teaching Assistant
  email: jane.doe@rutgers.edu
  photo: images/jane.jpeg
  meta:
    Office Hours: Wed 2–3 pm, CoRE 701
  description: Workshops
```

The "Teaching Assistants" section appears automatically once someone has that role.

### Adding a page

Create `newpage.qmd` with a `title:` and add it under `sidebar: contents:` in `_quarto.yml`.

### Callouts

```markdown
::: {.callout-note appearance="simple"}
Text of the note.
:::
```

Also available: `callout-tip`, `callout-warning`, `callout-important`.

## Preview locally

```bash
quarto preview
```

## Publishing

Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site and
deploys it to GitHub Pages. In the repository settings, set
**Pages → Build and deployment → Source** to **GitHub Actions**.
