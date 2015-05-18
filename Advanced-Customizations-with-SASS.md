This theme compiles multiple SASS files into a single minified CSS file that gets used by the theme. If you've tried overwriting this CSS, and are frustrated by the many, many, selectors that are involved, SASS is the easier way to change things. 

## Bootstrap SASS

This is the first thing to check. This site uses Bootstrap, but actually compiles it's own version. This allows us to alter everything from base typography sizes to border radius, color schemes, and grid gutters, but without having to overwrite 1000 bootstrap styles. By changing the values of different variables *before* the bootstrap sass compiles, we generate an entirely new version of bootstrap. 

If you need to alter anything that involves bootstrap in any way, think about using this method first. In the theme folder, look at the file:

`vendor > bootstrap-sass-3.3.2 > assets > stylesheets > bootstrap > _variables.scss`

This file contains hundreds of variables that control the design of bootstrap. However, **do not alter this file** or you will be condemned to a lifetime of painful development, not being able to easily update Bootstrap ever again. 

Instead, you can alter the values of any bootstrap variable using this file in the theme folder:

`sass > override-bootstrap-variables.scss`

It'll also be much easier to keep track of changes over time. 

## Commonplace SASS

Our SASS is pretty straightforward, there are interesting things happening in the _article.scss file, all of that is to accommodate some controlled layout changes of the articles. 