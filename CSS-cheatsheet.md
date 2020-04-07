While you can create style elements inside HTML tags (like the example below) in order to make inline changes, your document will have better consistency if you define your styles away from the HTML code, either in `<style>` `</style>` tags at the top of your HTML document, or in a separate CSS stylesheet that your HTML file can call on to read separately.

**Example of inline CSS change:**
```
<h2 style= "color: red;">Contents</h2>
```

A better way to accomplish this would be to either set all `<h2>` content to be red...

```
<style>
   h2 {color: red;}
</style>
```

... or to create a **class** for red text that you would then call in the `<h2>` tag:

```
<style>
   .red-text {color: red;}
</style>

<body>
   <h2 style="red-text">Contents</h2>
</body>
```
## CSS Attributes

`color: blue;` — set the color

`font-size: 12px;` — set the font size

`font-family: sans-serif;` — set the font family



