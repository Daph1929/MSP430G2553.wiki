# 1. Welcome

1. Welcome to your wiki! 
2. This is the default page we've installed for your _convenience_. 
3. **Go ahead and edit it.**

<!-- TOC -->

- [1. Welcome](#1-welcome)
    - [1.1. Wiki features](#11-wiki-features)
- [2. Syntax highlighting](#2-syntax-highlighting)
- [3. !python](#3-python)

<!-- /TOC -->
## 1.1. Wiki features

* _This wiki uses the_ [Markdown](http://daringfireball.net/projects/markdown/) syntax.
*  The [MarkDownDemo tutorial](https://bitbucket.org/tutorials/markdowndemo) shows how various elements are rendered. The [Bitbucket documentation](https://confluence.atlassian.com/x/FA4zDQ) has more information about using a wiki.

_The wiki itself is actually a git repository, which means you can [clone](https://marketplace.visualstudio.com/items?itemName=mdickin.markdown-shortcuts) it, edit it locally/offline, add images or any other file type, and push it back to us. `It will be live immediately`._

- [ ] **Go ahead and try:**

Column A | Column B | Column C
---------|----------|----------
A1       | B1       | C1
A2       | B2       | C2
A3       | B3       | C3

```

$ git clone https://bitbucket.org/daphne1929/libraries.git/wiki
```
Column A | Column B | Column C
---------|----------|----------
A1       | B1       | C1
A2       | B2       | C2
A3       | B3       | C3
**Wiki** pages are normal files, with the .md extension. You can edit them **locally**, as well as creating new ones.

# 2. Syntax highlighting



You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


```
Here's an example of some Python code:


``````

# 3. !python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```

Column A | Column B | Column C
---------|----------|----------
A1       | B1       | C1
A2       | B2       | C2
A3       | B3       | C3
```
* You can check out the source of this page to see how that's done, and make sure to ~~bookmark~~ [the vast **library** of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.




```[lexers]: http://pygments.org/docs/lexers/


Have fun!

