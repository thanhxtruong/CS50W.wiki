* Use `<link rel="stylesheet" href="<filename.css">>` to link `.css` file to HTML.<br/>
* Pseudo class: [hover.html]( https://github.com/thanhxtruong/CS50W/blob/master/src/src1/hover.html)
A pseudo-class is used to define a special state of an element.
For example, it can be used to:
    * Style an element when a user mouses over it
    * Style visited and unvisited links differently
    * Style an element when it gets focus
* [Medial Queries](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/print.html)
    * Style property to make the display invisible
* [Responsive Display](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/responsive0.html)
  Adjust display based on screen size (view port) [Screen Size](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/responsive1.html)
  Move items appeared in multiple rows/columns based on screen size using [Flexbox](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/flexbox.html)
  Auto shrink grid/table [grid](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/grid.html)
* Use [boostrap](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/bootstrap.html) to style html.
* CSS doesn't support variable but [SCSS](https://github.com/thanhxtruong/CS50W/blob/master/src/src1/variables/variables.scss), an extension of CSS does. However, SCSS files will need to be converted into CSS files using the command below in case browser doesn't support SCSS:<br/>
    `sass variables.scss variables.css`
  Use the command below to tell 'sass' to "watch" and auto-compile .scss file every time a change is made:<br/>
    `sass --watch variables.scss variables.css`
* CSS Syntax: `<selector> {<property>:<value>;<property>:<value>}`
* CSS Selector: used to find or select HTML elements based on their element name, id, class, attribute, etc.
    * [Element Selector](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_element)<br/>
    * [id Selector:](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_id) use the id attribute of an HTML element to select specific element<br/>
    * Class selector can be used to apply the same style to [different HTML elements](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_class) or only [specific HTML elements](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_element_class) or apply [more than one class to HTML elements](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_element_class2)

