Monoblogger uses a file-based view system to compose Blogger templates from reusable HTML partials.

## Referencing views

Views are included using custom `<m-*>` tags. As an example, you can find in the starter template the following views references in the `index.html` file.

```html
<m-header />
<m-landing />
<m-footer />
```

Each tag resolves to a file relative to `src/views`.

| View tag | Resolved file |
| --------- | ------------- |
| `<m-header />` | `src/views/header.html` |
| `<m-footer />` | `src/views/footer.html` |
| `<m-home.hero />` | `src/views/home/hero.html` |

Dots (`.`) in the tag name become directory separators, so:

```html
<m-home.hero />
```

resolves to:

```text
src/views/home/hero.html
```

View names may contain letters, numbers, hyphens (`-`), underscores (`_`), and dots (`.`).

## Nested views

Views can include other views. For example, `index.html` contains the `views/header.html` partial:

```html
<!-- index.html -->
<m-header />
```

The header partial can then further be expanded using views within:

```html
<!-- views/header.html -->
<header>
    <m-navigation />
</header>
```

During the build, Monoblogger recursively expands nested view tags until no matching tags remain.

Circular references are detected automatically to prevent infinite recursion.

## Supported syntax

The view loader supports both self-closing and paired tags.

Self-closing:

```html
<m-header />
```

Paired:

```html
<m-header></m-header>
```

The content inside paired tags is ignored:

```html
<m-header>
    This content is ignored.
</m-header>
```

For paired tags, any inner content is replaced with the contents of the referenced view.

Attributes are allowed on the opening tag but are ignored during view resolution. Place any attributes within the view itself.

## Example

Source template:

```html
<body>
    <m-header />
    <m-landing />
    <m-footer />
</body>
```

`src/views/header.html`

```html
<nav>
    <b:section id="header" name="Header" maxwidgets="2" showaddelement="no">
        ...
    </b:section>
</nav>
```

Generated output:

```html
<body>
    <nav>
        <b:section id="header" name="Header" maxwidgets="2" showaddelement="no">
            ...
        </b:section>
    </nav>

    ...

</body>
```

## Error handling

The build fails if:

- A referenced view file cannot be found.
- A circular dependency is detected while expanding nested views.

Missing view errors include both the unresolved tag and the path that was expected.

Circular dependency errors include the chain of included views to help identify the loop.

View files should contain valid Blogger template markup.

## Best practices

- Keep views small and focused.
- Split large views into nested partials instead of creating large files.
- Group related views into subdirectories when appropriate.
- Keep `src/index.html` as a high-level composition of your template. This is the entry file for the default build process.

For example:

```html
<m-header />
<m-home.hero />
<m-home.features />
<m-footer />
```

This keeps the main template easy to read while allowing individual sections to be developed independently.

---

<p align="center">
  <span><b>← [[Getting Started]]</b>
  &nbsp;&nbsp;·&nbsp;&nbsp;
 <b>[[...]] →</b></span>
</p>