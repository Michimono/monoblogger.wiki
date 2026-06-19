# Home

## Introduction

monoblogger is a framework for building custom Blogger (Blogspot) templates with a modern developer workflow. Instead of editing one large XML file by hand, you work in a small project: split HTML views, a Tailwind stylesheet, and a JSON file for static values. A single build step compiles everything into `dist/index.xml`, ready to upload as your blog theme.

> [!NOTE]
> The [repository README](https://github.com/Michimono/monoblogger#readme) is a short overview for visitors and package discovery. **This wiki** is the full documentation for building and deploying templates with monoblogger.

## Quickstart

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- npm (included with Node.js)

### 1. Create a project

```bash
npm create monoblogger my-blog
cd my-blog
npm install
```

You can also use `npx @monoblogger/cli init my-blog`.

### 2. Build

```bash
npm run build
```

This writes `dist/index.xml`, a single file containing your assembled template with Tailwind CSS inlined.

### 3. Deploy to Blogger

1. Open your blog in [Blogger](https://www.blogger.com/) and head to the **Theme** tab on the left-hand menu.
2. Click on the downward arrow right next to the **Customize** button.
3. Select **Restore** and upload the generated `dist/index.xml` file.

At this point you should see the following blog:

<p align="center">
<img width="400" height="400" alt="blog michimono" src="https://github.com/user-attachments/assets/70613624-6e20-4854-9060-d3c0cfc9d432" />
</p>

Hooray, everything is working! But that's just the essentials. When you're ready to go deeper, jump into the [[Getting Started]] guide to learn how monoblogger helps you build more advanced, maintainable Blogger templates with split views, shared data, and a proper CSS workflow.

