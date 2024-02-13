After all the data inserting I wanted to focus a little more on styling and content. I used Coolors website to generate a color palette and when I finally found some cool colors I made the regular variables and the dark mode variables for my website.

## Coolors

```css
  :root{
    --background-color: #f5f5f5;

    --text-color-primary: #2d3142;
    --text-color-secondary: #4f5d75;

    --accent-color: #ef8354;
}

/* dark mode */

@media (prefers-color-scheme: dark){
    :root{
        --background-color: #2d3142;
        --text-color-primary: #f5f5f5;
        --text-color-secondary: #bfc0c0;
    }
}
```

<img src="./docs/assets/coolors.png" alt="image of color palette" height="100">

## Fonts

I used Roboto as a standard font but wanted something more industrial to fit my color palette. I looked on Google fonts and I didn't took me long to find a good matching font. It's called Rajdhani by [Indian Type Foundry](https://fonts.google.com/?query=Indian%20Type%20Foundry). I used Google Fonts because I think it's the easiest way to import fonts. I also added some fallback fonts in case the the font wasn't found by the browser.

```css
root{
   --font-family: 'Rajdhani', 'Roboto', Arial, sans-serif;
}
```