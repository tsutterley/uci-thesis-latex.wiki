#### latexdiff  
Determines and markups the differences between two latex files.  
Used to track changes in latex similar to standard word processors.  
	http://latexdiff.berlios.de/  
	http://mirrors.ibiblio.org/CTAN/support/latexdiff/doc/latexdiff-man.pdf  
```bash
sudo port install latexdiff
```  
Usage:   
```bash
latexdiff old.tex new.tex > diff.tex
```   
`--flatten` will instruct [latexdiff](http://manpages.ubuntu.com/manpages/natty/man1/latexdiff-vc.1.html) to follow `\include{}` commands.
```bash
latexdiff --flatten old.tex new.tex > diff.tex
```   
Note that latexdiff will only follow from the two documents being differentiated (not recursively)  

#### latexdiff-vc  
[latexdiff-vc](http://manpages.ubuntu.com/manpages/natty/man1/latexdiff-vc.1.html) uses version control (e.g. git) to calculate the diff document  
```bash
latexdiff-vc --git -r c88349e chapter1.tex
latexdiff-vc --git -r c88349e chapter2.tex
```
`c88349e` is the git commit tag to compare with the latest version    

`--pdf` will generate a pdf output from the difference file using `pdflatex`. Will run the sequence `pdflatex; pdflatex` or `pdflatex; bibtex; pdflatex; pdflatex` if requiring bibtex.  This is an option only for latexdiff-vc.  

`--force` will overwrite existing diff files without asking for confirmation.  This is an option only for latexdiff-vc.   
