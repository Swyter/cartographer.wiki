# Mount&Blade Cartographer documentation

Welcome to the online manual for *cartographer*, a strategic map and party editor for the *Mount&Blade* game series. It is mean to work as lean reference and quick start guide. Feedback and pull request with enhancements are appreciated.

## Downloading and first steps

Get the [latest version of the tool at this page](./../downloads). Download the most recent *zip* and extract it wherever you want, it doesn't require any kind of installing or prerequisites.

![carto_wiki_startup.png](https://bitbucket.org/repo/oLe686/images/2677256590-carto_wiki_startup.png)

To start the software, double-click in `cartographer.cmd`, a command-line window will appear spitting the inner workings of the program, and from it the proper 3D editor window will spawn. The first time you start it without configuring it will use the example assets included in the package. To use it with your own mod you will have to point it to your own module system instead.

![carto_wiki_a.png](https://bitbucket.org/repo/oLe686/images/4149295533-carto_wiki_a.png)

## Configuring the software

The configuration is done by the means of a tiny text file called `cartographer.conf.ini`, which you can open with any decent editor. By default it looks more or less like this:

```
#!lua

-- swyter's cartographer
-- for those entertaining moments when you have to configure something, oh, so l33t!

cartographer.conf =
{
  --# use \\ or / for path separators but don't even thing about single backlashes like this one: \
  msysparties = "res\\msys\\module_parties.py",
  
  --# set to false if the extra comment at the right when saving parties bothers you, in case you're a neat freak
  sprevcoords = true
}
```



This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax.

The wiki itself is actually a mercurial repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ hg clone https://Swyter@bitbucket.org/Swyter/cartographer/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

## Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/


Have fun!
