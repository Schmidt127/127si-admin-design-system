# Where form images go

Every full-page form (registration, daily submission) has two pictures that belong to the platform or
program, not to the shared design system:

| Slot | What it is | File name |
| --- | --- | --- |
| Background | The picture behind the deep-blue wash, seen faintly in grey | `background` |
| Header | The picture on the right side of the form header | `header` |

Logos, stamps, patterns and fonts are the same everywhere and live in this package (`brand/assets/`).
Form pictures are content: they stay in the platform that shows them.

## What the package supports today (checked 2026-12-02 against `main`, v1.9.1)

| Slot | `RegistrationShell` prop on `main` | Shown by the package |
| --- | --- | --- |
| Header | `formHeroSrc` (with `formHeroAlt`, and `ImageComponent` for `next/image`) | Yes, at the top right of the masthead |
| Background | None | No. The shell paints a plain deep-blue backdrop (`.si-reg-atmosphere`); it does not show a photo |

So a platform can hand the shell its `header` picture, but the shell has no way to show the `background`
picture. The folder convention below still covers both files, so nothing moves when a background slot ships.

**Pending owner decision: the v1.10.0 background slot.** A `formBackgroundSrc` prop ("v1.10.0", commit
`8768665`, PR [#39](https://github.com/Schmidt127/127si-admin-design-system/pull/39)) was written but never
reached `main`: PR #39 merged into the stacked branch `docs/changelog-and-releasing`, not `master`. The code
exists only on `origin/docs/changelog-and-releasing` (`34c350a`) and `origin/feat/form-shell-background`.
The owner decides whether to re-open it against `main` as v1.10.0 or drop it. Until then, do not pass
`formBackgroundSrc`; it is not part of the released package. See
[`BUILD-STATUS.md`](BUILD-STATUS.md) item 14.

## The one path, in every platform

```
<platform repo>/public/forms/<program>/background.<png|webp|jpg|svg>
<platform repo>/public/forms/<program>/header.<png|webp|jpg|svg>
```

- `<program>` is a short lowercase name with hyphens: `dribble`, `shooting`, `jr-ref`, `team`, `mentor`.
- `default` is the program name for "every form on this platform that has no folder of its own".
- One `background` and one `header` per folder. No dates, numbers or "(1)" in the name.

Examples:

```
127si-challenge-platform/public/forms/default/background.png
127si-challenge-platform/public/forms/dribble/header.webp
127si-referee-platform/public/forms/jr-ref/header.webp
```

## Replacing a picture

Save the new file over the old one, same folder, same name, same file type. Nothing else changes. It goes
live when that change is committed and deployed.

## Adding a picture for a new program, or a different file type

Save it in a new `public/forms/<program>/` folder, then ask an agent to register it. Each platform keeps a
short list of which programs have their own pictures (in Challenge: `src/lib/forms/form-images.ts`). A file
that is saved but not on that list is not shown.

## Picture guidance

- Background: a real program photo, landscape, at least 1600 px wide. It is shown in grey at low strength
  under the blue, so detail and colour do not matter; shape and contrast do.
- Header: about 4:3, at least 560 px wide. A transparent background works well on the blue header.
- Keep each file under about 500 KB; WebP is best for photos.
- Per [Brand System v4](../brand/BRAND-SYSTEM-V4.md) (Full-page forms), only the photo changes per program. The page colour, wash and texture are the same
  everywhere, and Team Shot Tracker keeps its Scoreboard palette.

## Status, 2026-11-11

| Platform | State |
| --- | --- |
| Challenge | Uses `public/forms/` |
| Referee | Still on `public/registration/intensity-v2/`; moves to `public/forms/` in its own PR |
| Others | No full-page forms on the shared look yet; they get `public/forms/` when their forms move to it |

The 2026-11-11 table above is kept as history. The shared form shell has since shipped
(`RegistrationShell`, v1.4.0), but it takes only the header picture as a prop (see "What the package
supports today"). The paths above do not change either way.

## Status, 2026-12-02

Read from each platform's `origin/main` after `git fetch`; deployed sites were not checked.

| Platform | State |
| --- | --- |
| Challenge | `public/forms/default/background.png` and `header.png`; also still has `public/registration/intensity-v2/` files |
| Referee | Uses `public/forms/` (`default/background.webp`, `jr-ref`, `mentor`, `team` headers) and passes `formHeroSrc="/forms/<program>/header.webp"` to `RegistrationShell`; `public/registration/intensity-v2/` still exists |
| Others | Not re-checked |

How each platform shows its `background` picture today (outside the package) was not checked.
