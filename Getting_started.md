## Configuring Git to handle line endings

To avoid problems in your diffs, you can configure Git to properly handle line endings.

Automatically normalize line endings for all text-based files  

Example of file `.gitattributes`  

```bash
# * text=auto    
* text=auto eol=lf    
# For the following file types, normalize line endings to LF on  
# checkin and prevent conversion to CRLF when they are checked out  
# (this is required in order to prevent newline related issues)  
.*      text eol=lf  
*.css   text eol=lf  
*.html  text eol=lf  
*.js    text eol=lf  
*.json  text eol=lf  
*.md    text eol=lf  
*.php   text eol=lf  
*.sh    text eol=lf  
*.txt   text eol=lf  
*.xml   text eol=lf  
``` 

### About line endings - Linux, Mac, Windows  

[Git clone - line ending conversion](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings#platform-linux)

[GIT-SCM end of line conversion](http://git-scm.com/docs/gitattributes#_end_of_line_conversion  )