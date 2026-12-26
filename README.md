**Inverted Sweets website**

A static website for Inverted Sweets, a small-batch caramel business. It is plain HTML, CSS and JavaScript, with no build step, server or database.

**Files**
index.html    All pages, styles and scripts
logo.png      Logo and browser tab icon
ig/           Caramel photos
fonts/        Fraunces and Nunito Sans, with their licences
README.md     This file

**Keep these together. **The page loads the images and fonts from these folders.

Preview
Double-click index.html.

Put it online
Upload everything in this folder to any static web host, keeping the folder structure. index.html must be at the top level.

Pages
All pages are in index.html and are reached by the part of the address after #:

#home, #flavors, #gift-boxes, #order, #science, #story, #good-to-know

**How ordering works**
Customers add boxes to their order and fill in the form. The site then drafts an email to invertedsweets@gmail.com, which the customer sends from their own mail app, or copies and sends by hand.

**Nothing is sent or stored by the site.**
**There is no online payment.**
The cart is saved only in the customer's browser.

**Editing**
Open index.html in a text editor. Save a backup copy first.

**Add or change a flavour**
Find an existing card (search for <h3>Coffee</h3>) and copy its whole <li class="card"> block.
Change the name, description, ingredients, allergens, and the aria-label and data-item text.
In the script, add the flavour to its colour group in const cats.
Add its two-letter twist code in marks.
For a photo, put a square image in ig/ and point the card's <img> at it. Without a photo, remove the <img> and the card shows the drawn candy twist.

For a flavour still in development, copy a card from the "On the Bench" section instead. Those have no order button.

Change a price

Each order button has the price twice: in data-price and in its visible label. Change both. Prices also appear in page text, so search for $12, $23 and $42.

**Change the featured or seasonal flavour**
Gingerbread is named on the home page and in the gift box descriptions. Search for Gingerbread and gingerbread.jpg.

**Before publishing changes**
Check ingredients and allergens against the labels of what you actually use.
If nuts or other new allergens enter the kitchen, update the cross-contact wording.
Send a test order from a phone and a computer.
