See diffs of .docx files with git `wdiff file.docx`.
====================================================

This section was inspired by Martin Fenner's ["Using Microsoft Word with git"](http://blog.martinfenner.org/2014/08/25/using-microsoft-word-with-git/).

To configure git diff:

1. [**Install pandoc**](http://pandoc.org/installing.html).

1. Tell git how to handle diffs of .docx files.
    1. Create or edit file ~/.gitconfig (linux, Mac) or "c:\Documents and Settings\user\.gitconfig" (Windows) to add

            [diff "pandoc"]
              textconv=pandoc --to=markdown
              prompt = false
            [alias]
              wdiff = diff --word-diff=color --unified=1

    1. In your paper directory, create or edit file .gitattributes (linux, Windows and Mac) to add

            *.docx diff=pandoc

    1.  You can commit .gitattributes so that it stays with your paper for use in other computers, but you'll need to edit ~/.gitconfig in every new computer you want to use.

Now you can see a pretty coloured diff with the changes you have made to your .docx file since the last commit

    git wdiff file.docx

To see all changes over time

    git log -p --word-diff=color file.docx

Get email diffs of Word (.docx) documents.
=========================================

Automatically when running `git commit`.
----------------------------------------

This is only going to work from linux/Mac or Windows running git from a bash shell.

1. [**Install pandoc**](http://pandoc.org/installing.html). Pandoc is a program to convert between different file formats. It's going to allow us to convert Word files (.docx) to Markdown (.md).
1. **Create git hook to enable automatic generation of Markdown copies of .docx files.** 

    You can copy the file [pre-commit-git-diff-docx](https://github.com/rcasero/gerardus/blob/master/shell-script/pre-commit-git-diff-docx) to `.git/hooks/pre-commit` in your paper top directory, or if you already have some code in your `.git/hooks/pre-commit`, you can add the code (it's code for bash).

1. Now every time you run `git commit`, this hook will automatically run before you see the window to enter the log message. The hook is a script that makes a copy in Markdown format (.md) of every .docx file you are committing, and adds the .md file to the commit.

Manually by creating a Markdown copy of the .docx file.
-------------------------------------------------------

This works in linux, Mac and Windows.

1. [**Install pandoc**](http://pandoc.org/installing.html).
1. **Edit your Word document** as needed.
1. **Run pandoc** from the linux or Windows command line. This will create a Markdown version of your file (without Figures, but with equations in latex format)

        pandoc -s file.docx -t markdown -o file.md
1. **Update the ChangeLog**
1. **Commit both files with git**

        git add file.docx file.md
        git commit