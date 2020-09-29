# Building a tribute page

Building a tribute page is the very first freeCodeCamp challenge and can be completed using just the most basic HTML/CSS skills. It's entirely possible to build a tribute page that fulfills all of the challenge's test requirements without actually finishing the Responsive Web Design curriculum. I would recommend at least starting it before you finish the curriculum, otherwise it can be a bit boring going through all the lessons without having an actual project to work on.

[Here are the full requirements for the project](https://www.freecodecamp.org/learn/responsive-web-design/responsive-web-design-projects/build-a-tribute-page), but to summarize, you essentially need to code a page that has:
* a title element
* an `<img>` element that resizes responsively
* at least one link to an outside site
* several `<div>` elements

For my tribute page, I chose to write about author Ursula K. Le Guin. It was easy finding plenty of information and photographs of her to use for this page, and her estate even maintains an active author website that I was able to use for the outside link. The main challenge of this page arose when I realized: [Ursula K. Le Guin was an astoundingly prolific author](https://en.wikipedia.org/wiki/Ursula_K._Le_Guin_bibliography).

This was trouble for me because I had already decided I wanted to be an overachiever and create some kind of method for presenting all of her works on the tribute page, despite that not technically being one of the requirements. I had looked at [freeCodeCamp's example page](https://codepen.io/freeCodeCamp/full/zNqgVx), which included a timeline of its subject's life, and originally I had wanted to do something similar except with Le Guin's books. However, there were way too many works to cover; it wouldn't have made for a good-looking interface.

I decided to present her bibliography in a three-column grid format sorted by type of work, then by year of publication. Wikipedia helpfully had a table of her works which included publication years and publication types, but I soon ran into another issue: it was taking far too long typing every single title and publication year into my HTML document. Even just copy/pasting from the Wikipedia page still meant I had to format *hundreds* of lines with HTML tags.

The method I used to drastically speed things up is based on a trick I've used many times while working on drafts and manuscripts as an editor. The method takes advantage of _regular expressions_, or sequences of characters that define a searchable pattern. Once you've identified a pattern, you can use find/replace to make useful changes. In this particular use case, I was able to identify regular expressions for the end of each table row of data (i.e., the bibliography entries) and then add HTML tags in that location.

***

### Here's a step-by-step guide to my method.

**Step 1:** Open a Word document. You will need to make use of Word's Find/Replace functions.

**Step 2:** Sort Wikipedia's table of Le Guin's bibliography first by publication _year_, then by publication _type_.
* It's important to sort by year first; doing it in this order will assure that the publications are in order of publication before they get sorted by type. Doing it the other way around will put all the publication types out of order. Because I was sorting my page primarily by publication type, I needed all the works of the same type to be next to each other in my HTML document.

**Step 3:** Copy/paste all of the properly sorted table data into your Word document.

**Step 4:** Open the Find/Replace menu and type `^p` into the "Find" box. This is the signifier for a paragraph break.

**Step 5:** Put your HTML tags in the "Replace" box in closing-opening order (e.g., `</p><p>` instead of `<p></p>`).
* I wrote my tribute page code to display the bibliography in a three-column grid format, so the tags I needed to separate each bibliography entry were just simple `<p></p>` tags. However, if you'd prefer to format your entries in another format, such as a list, simply use `<ul></ul>` tags instead. 
* You want to replace the tags in reverse order because paragraph returns happen at the **end** of a line, where you would first stick a closing `</p>` tag to end the line, *then* a `<p>` tag to start a new line after that.

**Step 6:** Hit "Replace all."

**Step 7:** Manually add just a single opening `<p>` (or opening tag of your chosen format) to the very beginning of all the text. 
* This is necessary because there was no paragraph return that came before this first line of text, so there was nothing there to be replaced with `<p>` to begin a new line when you used Find/Replace.

**Step 8:** Copy the text into your HTML document where you want your bibliography to appear. If you followed all of these directions and the rest of your HTML code is correctly formatted, your entries should display properly on your webpage.

***

The only other design problem I came across that took some consideration was how to present smaller text on my site that had enough contrast to be accessible. I was using black text over a fixed black-and-white photograph of Le Guin, so anytime black text scrolled over a darker region of the photo, legibility decreased. I was quite attached to my chosen fonts ([Gotu](https://fonts.googleapis.com/css2?family=Gotu&display=swap) and [Quicksand](https://fonts.googleapis.com/css2?family=Quicksand:wght@400&display=swap)), the photo, and the simple color scheme — otherwise, I might have just tried using a bolder font in a different color. It ended up being a simple fix to put all of my smaller-sized body text into a separate `<div>` container, then apply a slightly translucent pale background color to with CSS, which improved contrast quite a bit.

I find data problems like the one I ran into while building this page interesting to engage with, and in the end I was really satisfied with the simple yet classy design of my site, so this challenge ended up being one of the more enjoyable ones for me.

[See my site.](https://emnharris.github.io/FreeCodeCampChallenges/responsive-web-design/tribute-page/UKLG.html)

***


![CC BY-SA](https://github.com/emnharris/FreeCodeCampChallenges/blob/master/wiki/CC-BY-SA_icon_white.png)