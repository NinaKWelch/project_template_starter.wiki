Creating a style guide for you website is a good way to ensure the look and feel of you site stays consistent. With a style guide you can create **predefined styles** for each element on your page, which makes the development process much faster. 

Style guide will evolve as your website grows, so start with the basic styles and add more as and when needed. 

[How to design a style guide for websites](https://uxdesign.cc/all-you-need-to-know-about-style-guide-9513ebf50b46) is a good introductory read.

# Creating a style guide

I have included a basic style guide in each of the project templates. You can use it as a starting point for your own style guide and modify it based on your own needs.

The basic principles for style guides are:

1. Create a class attribute for an element you want to style

```
.text-dark {
  color: #333;
}
```

2. Display that element in your style guide

```
<h3>Fonts</3>

<div>
  <p class="text-dark">Dark text</p>
</div>

```

3. Use the class you created on your website

```
<p class="text-dark">Some text you have on your website.</p>
```

## Colors

A good rule of thumb is to choose **one primary** and **one secondary** colour for your website. Then find a lighter and darker shade for each that you can use for button hover states or for a different shade of a background or text.

You should also use a **grayscale** to pick neutral background and text colors.

There are few tools you can use for colour exploration:

- [HTML Color Picker](https://www.w3schools.com/colors/colors_picker.asp) for light and dark colour shades 

- [HTML Color Shades](https://www.w3schools.com/colors/colors_shades.asp) for gray scale

- [Color Schemes](https://www.w3schools.com/colors/colors_schemes.asp) for colour scheme generators

Other handy alternatives are:

- [Colormind](http://colormind.io/) for generating colour schemes from images

- [Colorrrs](https://www.webfx.com/web-design/hex-to-rgb/) for converting **hex** to **rgb** and vice versa


Once you have decided what your chosen colors are, you can add classes for them. Here are some examples:

```
/* Background */
.bg-primary { background-color: #d81b60; } 

.bg-primary-light { background-color: #ff5c8d; }

.bg-light { background-color: #E8E8E8; }

/* Text */
.text-primary { color: #d81b60; } 

.text-primary-dark { color: #a00037; }

.text-dark { color: #101010; }

/* Buttons */
.btn-primary { background-color: #d81b60; } 

.btn-primary:hover,
.btn-primary:active { background-color: #a00037; }
```

## Typography


A good rule of thumb is to choose one font style for the text and another one for headers, but this is up to you. 

Use the [Web safe font combinations](https://www.w3schools.com/cssref/css_websafe_fonts.asp) as a starting point. Generally, Sans-serif](https://www.w3.org/Style/Examples/007/fonts.en.html) fonts work better online. 

Even if you use just one font for all your text, you should select a **distinct font** for your brand. [Google fonts](https://fonts.google.com/) is a good place to start looking for something more fancy.

You will have to **import** Google fonts to your project in order to use them. When importing Google fonts, you can choose to import all styles for the specific font (bold, italic, light, etc.) or only the ones you need. The less you import, the faster your page will load.

Once you have decided what fonts to use, add them to your stylesheet. 

1. Link the imported styles to the head element. Here is an example for importing [Lobster](https://fonts.google.com/specimen/Lobster?sidebar.open&selection.family=Lobster|Open+Sans) font and [Open Sans](https://fonts.google.com/specimen/Open+Sans?sidebar.open&selection.family=Lobster|Open+Sans:ital,wght@0,400;0,700;1,400) font with some styles (normal, bold, italic):

```
<head>
  //...
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lobster&family=Open+Sans:ital,wght@0,400;0,700;1,400&display=swap">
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

