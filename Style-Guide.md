Creating a style guide for you website is a good way to ensure the look and feel of you site stays consistent. With a style guide you can create **predefined styles** for repeated element on your page, which makes the development process much faster. 

Style guide will evolve as your website grows, so start with the basic styles and add more as and when needed. 

[How to design a style guide for websites](https://uxdesign.cc/all-you-need-to-know-about-style-guide-9513ebf50b46) is a good introductory read.

# Creating a style guide

I have included a basic style guide in the project templates. You can use it as a starting point for your own style guide and modify it based on your own needs.

***
![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1590027402/_styleguide_1_flbqqf.png)
***

## Bootstrap

Bootstrap gives you many of the styles out of the box.

You can use [component classes](https://getbootstrap.com/docs/4.5/components/alerts/) for pre-styled elements or [utility classes](https://getbootstrap.com/docs/4.5/utilities/borders/) for spacing, colours and text (+ much more). 

For typography and responsive images, check the [content](https://getbootstrap.com/docs/4.5/content/) section.

## Flexbox

If you are not using Bootstrap, you have to create your own css class selectors with the properties and values you want to apply:

```
.text-dark {
  color: #333;
}
```

# Adding styles to your style guide

1. Display the style in your style guide

```
<h3>Fonts</3>

<div>
  <p class="text-dark">Dark text</p>
</div>

```

2. Use the style on your website

```
<p class="text-dark">Some text you have on your website.</p>
```

# Colors

A good rule of thumb is to choose **one primary** and **one secondary** colour for your website. Then find a lighter and darker shade for each that you can use for button hover states or for a different shade of a background or text.

You should also use a **grayscale** to pick neutral background and text colors.

There are many online tools you can use for colour exploration. Here are few examples:

- [HTML Color Picker](https://www.w3schools.com/colors/colors_picker.asp) for light and dark colour shades 

- [HTML Color Shades](https://www.w3schools.com/colors/colors_shades.asp) for gray scale

- [Color Schemes](https://www.w3schools.com/colors/colors_schemes.asp) for colour scheme generators

- [Colormind](http://colormind.io/) for generating colour schemes from images

- [Colorrrs](https://www.webfx.com/web-design/hex-to-rgb/) for converting **hex** to **rgb** and vice versa


Once you have decided what your chosen colours are, you can add classes for them. Here are some examples:

```
/* Background */
.bg-primary {
  background-color: #d81b60; 
} 

.bg-primary-light {
  background-color: #ff5c8d;
}

.bg-light {
  background-color: #e8e8e8;
}

/* Text */
.text-primary { 
  color: #d81b60; 
} 

.text-primary-dark { 
  color: #a00037; 
}

.text-dark { 
  color: #101010; 
}

/* Buttons */
.btn-primary { 
  background-color: #d81b60; 
} 

.btn-primary:hover,
.btn-primary:active { 
  background-color: #a00037; 
}
```

# Typography

A good rule of thumb is to choose one font style for the **text** and another one for **headers**, but this is up to you. 

Use the [web safe font combinations](https://www.w3schools.com/cssref/css_websafe_fonts.asp) as a starting point. Generally, [sans-serif](https://www.w3.org/Style/Examples/007/fonts.en.html) fonts work better online. 

Even if you use a single font for both the text and headers, you should select a **distinct font** for your brand. [Google fonts](https://fonts.google.com/) is a good place to start looking for something more fancy.

You will have to **import** Google fonts to your project in order to use them. When importing Google fonts, you can choose to import all styles for the specific font (bold, italic, light, etc.) or only the ones you need. The less you import, the faster your page will load.

Once you have decided what fonts to use, add them to your stylesheet. 

1. Link the imported styles to the `head` element. Here is an example for importing [Lobster](https://fonts.google.com/specimen/Lobster?sidebar.open&selection.family=Lobster|Open+Sans) font and [Open Sans](https://fonts.google.com/specimen/Open+Sans?sidebar.open&selection.family=Lobster|Open+Sans:ital,wght@0,400;0,700;1,400) font with some styles (normal, bold, italic):

```
<head>
  //...
  <link
    rel="stylesheet"
    href="https://fonts.googleapis.com/css2?family=Lobster&family=Open+Sans:ital,wght@0,400;0,700;1,400&display=swap"
    crossorigin="anonymous"
  >
</head>
```

2. Add the styles to your CSS. Here are some examples:

```
body {
  font: 16px 'Open Sans', Arial, Helvetica, sans-serif;
}

.brand-name {
  font-family: 'Lobster', cursive;
  font-size: 1.2em;
  color: #d81b60;
}

.text-bold {
   font-weight: 700;
}

.text-italic {
   font-style: italic;
}
```

For your **headers** I would recommend you use `h1` tag **only** for your brand, `h2` tag for page header or display and `h3`, `h4` and `h5` tags for other headers in the order of their importance.

This creates a semantic structure for your page, which is important. You can always style the headers as you like for the desired visual effect.

# Buttons

By using different styles for your buttons you can create a [hierarchy of importance](https://www.invisionapp.com/inside-design/comprehensive-guide-designing-ux-buttons/). 

## Call to Action

Your [call to action buttons](https://medium.com/deliveroo-design/lets-do-this-how-to-write-better-calls-to-action-ea534768b599) should be very clear and visible so the user will choose the desired action. Other buttons may have a more subtle colour scheme, so they do not attract attention unnecessarily. 

## Icons

Icon buttons are very effective in conveying meaning with images and are a very common feature in most websites. You could use [unicode symbols](https://www.w3schools.com/charsets/ref_utf_symbols.asp) as the basis for your icons, but most websites use open source icons like those available at [fontawesome.com](https://fontawesome.com/icons?d=gallery&m=free).

Start by linking FontAwesome styles to the `head` element.

```
<head>
  //...
  <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.13.0/css/all.min.css"
    crossorigin="anonymous"
  >
</head>
```

You can use the Font Awesome icons in two ways:

```
<button type="button" class="btn fas fa-search" aria-label="Search"></button>
<button type="button" class="btn" aria-label="Search"><i class="fas fa-search"></i></button>
```

Because these icon buttons have **no visible text**, you should add an [aria-label](https://www.w3.org/TR/WCAG20-TECHS/ARIA14.html) describing what the button does for [accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/) purposes.

## Button element vs. link element

You can make a link element (`a`) look like a button, but in order to do so, you need to [change it form an inline to a `block` or `inline-block` level element](https://www.w3schools.com/html/html_blocks.asp) for the top and bottom padding to be applied. The padding is important as it increases the clickable area. 

**Do not** do this by adding css properties to the link element directly (`a { display: block; }`). Instead, create a class selector that you use for all of your buttons (`btn`) and give any `a` element with that class the `display` property. 

```
.btn {
  padding: 0.5em 0.75em;
  ponter: cursor;
}

/* all a elements with a class of btn will be displayed as inline-block level elements */
a.btn {
  display: inline-block;
} 
```

As a rule of thumb for buttons, use the [a](https://www.w3schools.com/css/css_link.asp) element, if you need a `href` attribute and the [button](https://www.w3schools.com/css/css3_buttons.asp) element, if you are using javaScript events.

Event though your HTML will be different, the button can still look the same for the user:

```
<a href="#" class="btn btn-primary">Subscribe!</a>

<button type="button" onclick="doSomething()" class="btn btn-primary">
  Subscribe!
</button>
```

## Buttons in forms

Buttons inside a [form](https://www.w3schools.com/css/css_form.asp) element have a different syntax. For them, use `input` element and then, depending on the usage, add a `type` attribute of `button`, `reset` or `submit`.

```
<form>
  //..
  <input type="submit" value="Subscribe!" class="btn btn-primary">
</form>
```

If your project has forms, you could add form styles to your style guide as well.



