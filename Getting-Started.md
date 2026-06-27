## Introduction

Monoblogger is a framework for building custom Blogger (Blogspot) templates with a modern developer workflow. Instead of editing one large XML file by hand, you work with smaller and more modular views. It also plugs in by default TailwindCSS to streamline your styling, and helps you maintain your blog, or even translate it more easily, using a JSON file for static values.

Once everything is put together, a single `npm run build` step compiles everything into `dist/index.xml` file, ready to upload as your blog theme.

## Quickstart

### Prerequisites

Before creating your first Monoblogger application, make sure that your local machine has [npm](https://docs.npmjs.com/) and [node](https://nodejs.org/en) installed. In addition, we recommend that you use an IDE like [Visual Studio Code](https://code.visualstudio.com/) to simplify development, benefit from syntax highlighting and debugging tools, and improve your overall development experience.

If you don't have `npm` and `node` installed, head to the [npm Docs](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) and follow the guide to get started. Once everything is set up, you can run the following commands to check everything is working:

```bash
# These commands will show the version you are running
npm -v
# For example: 11.2.0
node -v
# For example: v22.13.1
```

### Creating a new project

After you have installed `npm` and `node`, you're ready to create a new blogger template using Monoblogger. A new Monoblogger project can be started just by running the following command:

```bash
npm create monoblogger example-blog
```

> [!NOTE]
> You can also use `npx @monoblogger/cli init my-blog`.

### Building your template

Once the project has been created, you can build the default page that Monoblogger ships with the framework to check everything works correctly. For that, just run the following commands:

```bash
cd my-blog
npm install && npm run build
```

The `npm run build` command writes `dist/index.xml`, a single file containing your assembled template with Tailwind CSS inlined. A scaffolded project looks like this:

```
my-blog/                        # Root of your scaffolded project
├── .gitignore                     
├── build.mjs                   # Build.mjs is the script in charge of building your template
├── package.json                   
├── package-lock.json              
├── src/                        # Source files you edit, all your work goes in this folder
│   ├── index.html              # index.html is the entry point of your template
│   ├── data.json               # data.json will contain static data values
│   ├── input.css               # input.css will contain custom styles
│   └── views/                  # The views folder contains your reusable HTML partials
│       ├── header.html         # Sample views. Head to the [[Views]] docs to learn more
│       ├── landing.html              
│       └── footer.html               
└── dist/                       # Build output directory (created on first build)
    └── index.xml               # Upload this file to Blogger
```

### Deploy to Blogger

Once you have built your template, you are ready to deploy it to your blogger page. The process is very simple, just so as you would if you were to upload a custom template to blogger:

1. Open your blog in [Blogger](https://www.blogger.com/)
2. In the left hand navigation select the **Theme** tab
3. Click on the downward arrow right next to the **CUSTOMIZE** button
4. Select **Restore** and upload the generated `index.xml` file in the `dist` folder.

> [!IMPORTANT]
> Remember that the `index.xml` file you have to upload is the one inside the `dist` folder!

At this point you should see the following blog:

<p align="center">
<img width="400" height="400" alt="blog michimono" src="https://github.com/user-attachments/assets/70613624-6e20-4854-9060-d3c0cfc9d432" />
</p>

At the bottom you will see a section where all orphaned widgets are placed together. Before continuing, we recommend you delete them by going to the `Layout` tab in the left-hand side. Just delete all widgets inside the `Cleanup` section.

---

Hooray, everything is working! But that's just the essentials. When you're ready to dig deeper, jump into the next section.

<p align="center">
  <span><b>← [[Home]]</b>
  &nbsp;&nbsp;·&nbsp;&nbsp;
 <b>[[Views]] →</b></span>
</p>

