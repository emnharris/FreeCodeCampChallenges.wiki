## Setting up a page
Always remember to define the docutype and set up the open and close `<html> tags. These tags should encompass all the HTML code in your document.

`<!DOCUTYPE html>` — sets up the docutype

`<html>` `</html>` — html tags

## Meta elements
`<>` — opening tag

`</>` — closing tag

`<!--` `-->` — comments out code

## HTML5 descriptive tags
Useful for making HTML code easier to read, SEO, and accessibility. These tags essentially clearly label all the pieces of a page so whoever is reading the page knows what is what.

`main` — helps search engines find main content of a page

`head`

`header`

`footer`

`nav`

`video`

`article`

`section`


## Text formatting

### Characters

`<b>` `</b>` — bold

`<i>` `</i>` — italic

### Headings
`<h1>` `</h1>` — first mag heading

`<h2>` `</h2>` — second mag heading

`<h3>` `</h3>` — third mag heading

`<h4>` `</h5>` — fourth mag heading

`<h5>` `</h5>` — fifth mag heading

`<h6>` `</h6>` — sixth mag heading

### Paragraph elements

`<p>` `</p>` — paragraph

`<ol>` `</ol>` — ordered list (numbers)

`<ul>` `</ul>` — unordered list (bullets)

`<li>` `</li>` — list item

## External/linked content
### Images

`<img>` — image element

`src` — source attribute

`alt` — alternative text attribute (in case image does not load, good for accessibility)

`target=""` — where the linked content opens (use "_blank" to open a new tab)

**Example:**

`<img src="https://imagesource.com/image.jpg" alt="A picture of a cat sleeping">`

### Links

`<a>` `</a>` — anchor element (to a location, either internal or external)

`href` — http attribute


**Example:**
```
<!-- An example of an external link -->

<a href="https://imagesource.com/image.jpg">`This is a link to a cat picture.`</a>
``` 

`#` — use to tag an internal location on your page

**Example:**
```
<!-- An example of an internal link
Note you must have an anchor location or tag id set up to link to -->

<a href="#contents">Contents</a>
<h2 id="contents">Contents</h2>
```

## Input

`<form>` `</form>` — send input to a page for your server to keep submitted user data

`action=""` — use to define a page for the data (e.g., "/search")

`<input>` — where you add details of the input element on your page; no close tag; text to appear to user goes outside of tag

`required` — add to the `<input>` tag to make a field required

`id=""` — best practice is to identify what the input element is for

`value=""` — set the input data with a value or else its default value will be "on"

`name=""` — give a name to the input data to associate it with a single question; use the same name for every input option to make them part of the same question

### Text box

`type=""` — defines the input type (e.g., `<input type="text">)

`placeholder=""` — adds placeholder text to the input field (e.g, writes "search" in a search box)

### Button

`<button>` `</button>` — adds a button element; use `type=""` to specify what kind of button; text between tags is the text on the button itself

### Radio

`checked` — add this to the input element for any answer to have it appear already checked as an example for users

`<label>` `</label>` — surround an `<input>` line with these tags to make it a multiple choice question option

`type="radio"` — set to multiple choice question option inside `<input>` tag

`for=""` — best practice is to define what answer choice the label is for

### Checkboxes

`<label>` `</label>` — surround an `<input>` line with these tags to make it a checkbox option

`type="checkbox"` — set to checkbox inside `<input>` tag
***
![CC BY SA](https://github.com/emnharris/FreeCodeCampChallenges/blob/master/wiki/CC-BY-SA_icon_white.png)

