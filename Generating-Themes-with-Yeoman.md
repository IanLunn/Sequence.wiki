## What is Yeoman?

[Yeoman](http://yeoman.io/) is a command line tool that quickly generates project templates for web and other technologies.

The [Sequence Generator](https://github.com/IanLunn/generator-sequence) can be used to generate -- or "scaffold" as it is sometimes known in the Yeoman world -- a Sequence theme. The benefit of doing this is you don't need to download multiple third-parties, the latest Sequence version, or set up a theme manually. Courtesy of Yeoman's functionality, the [Sequence Generator](https://github.com/IanLunn/generator-sequence) will do all of this for you, once you've answered some [simple questions](#sequence-generator-questions) about the type of Sequence theme you want to set up.

The Sequence Generator will set up your theme with:

- an HTML file where you can add content to your theme
- CSS and SCSS folders/files
- a README containing lots of useful information about working with your theme (this is good for both you starting work on the theme as well as anyone you may wish to distribute the theme to)
- a Grunt file which provides an optional development environment that automates many tasks, such as SCSS processing, automatic browser refreshing and so on (see the generated README.md file for instructions on using this) 

## Install Yeoman

Not every new computer comes with a [Yeoman](http://yeoman.io/) pre-installed. He lives in the [npm](https://npmjs.org) package repository. You only have to ask for him once, then he packs up and moves into your hard drive.

```bash
$ npm install -g yo
```

## Install Sequence Generator

To install generator-sequence from npm, run:

```bash
$ npm install -g generator-sequence
```

Finally, once you've navigated to the directory you'd like to add the Sequence theme to, initiate the generator:

```bash
$ yo sequence
```

## Sequence Generator Questions

When you run `yo sequence`, Yeoman will greet you and begin asking questions about the type of Sequence theme you'd like to create. Answer each question and hit return for the next. You can skip a question simply by hitting return.

**`What do you want to call your Sequence theme? (My Theme)`**  
Enter the name of your theme. The suggestion in brackets is a capitalized and spaced version of the name of the directory you are working in. In the above example, `My Theme` is taken from a directory name of `my-theme`.

**`Is your theme available for others to use?`**  
Here you have the choice of making the theme public or private. A private theme will be set up to ensure it can't be published to NPM or Bower.

**`What base theme would you like to begin with?`**  
Here you can choose a simple theme to start with. This will give you the basic CSS necessary for Sequence.

- `Basic`: A theme that animates the canvas from side-to-side like a traditional slider
- `Layered (Absolute)`: All steps are placed (layered) on top of each other
- `None`: Start with empty CSS files

**`Briefly describe your theme`**  
Enter a description for your theme. This will be placed in a `README.md` file and at the top of sequence related files.

**`Theme URL`**  
Enter a URL that has more information about your theme.

**`Author Name`**  
Enter your name. This will be placed in a `README.md` file and at the top of sequence related files.

**`Author Email`**  
Enter your email address. This will be placed in a `README.md` file and at the top of sequence related files.

**`Author Website`**  
Enter your personal or company website. This will be placed in a `README.md` file and at the top of sequence related files.

**`Twitter Username`**  
Enter your Twitter username. This will be placed in a `README.md` file.

**`Github Username`**  
Enter your Github username. This will be placed in a `README.md` file.

**`License`**  
Choose the type of license your theme will use:

- `Apache 2.0`
- `GNU (GPL)`
- `GNU (LGPL)`
- `MIT`
- `Other`: Choose this if you want to use a license but it isn't listed above
- `None`: Don't use a license (for private use for example)

**`License URL`**  
If you choose `Other` to the `License` question about, you will be asked to specify a link to the page that holds the license.


