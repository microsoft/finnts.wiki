For manually pushing code changes to ```gh-pages``` branch. Please do the following:
1. Create and checkout a ```gh-pages``` branch based out of main branch (if ```gh-pages``` exists, simply checkout and run ```git merge origin/main``` and go to step 4)
3. Go to the line that has ```#docs``` in the ```.gitignore``` file and uncomment the last line
4. Set working directory in R Studio as ```setwd('~\YOUR_DIR\finnts')``` 
5. Run ```usethis::use_pkgdown()``` and ```options(rmarkdown.html_vignette.check_title = FALSE)```
6. Run ```pkgdown::build_site(pkg = '.',install = TRUE,preview = FALSE,lazy=FALSE,new_process = FALSE)```
7. Push changes to ```gh-pages``` branch 