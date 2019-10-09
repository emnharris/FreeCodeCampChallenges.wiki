## Meta Elements
`<h1>` — opening tag

`</h1>` — closing tag

`<!--` `-->` — comments out code

## HTML5 Descriptive Tags
*Useful for making HTML code easier to read, SEO, and accessibility.*

`main` — helps search engines find main content of a page

`header`

`footer`

`nav`

`video`

`article`

`section`


## Text Formatting
### Headings
`<h1>` `</h1>` — first mag heading

`<h2>` `</h2>` — second mag heading

`<h3>` `</h3>` — third mag heading

`<h4>` `</h5>` — fourth mag heading

`<h5>` `</h5>` — fifth mag heading

`<h6>` `</h6>` — sixth mag heading

### Paragraph Elements

`<p>` `</p>` — paragraph


## Adding Linked Content
### Images

`<img>` — image element

`src` — source attribute

`alt` — alternative text attribute (in case image does not load, good for accessibility)

`<img src="https://imagesource.com/image.jpg" alt="A picture of a cat sleeping">`

### Links

`<a>` `</a>` — anchor element (to an external link)

`href` — http attribute

```
<!-- an example of an external link -->

<a href="https://imagesource.com/image.jpg">`This is a link to a cat picture.`</a>
``` 

`#id` — tag to link to internal content (e.g., farther down the same page)

```
<!-- an example of an internal link
note the use of a tag must be assigned an id -->

<a href="#contents">Contents</a>
<h2 id="contents">Contents</h2>
```