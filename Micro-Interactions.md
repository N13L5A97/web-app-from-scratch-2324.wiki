## Menu

To begin with I needed some hover state interactions for the menu buttons and footer links. I wanted to scale the items a little bit and display the name below so the user knows what the buttons are for.

<img src="" alt="sketch of micro interaction">

When I added the box shadow styling something weird happened but I actually liked it so I wanted to leave it like this and add some other micro interactions instead.

```css
  nav li:hover, aside li:hover{
    box-shadow: 6px 6px var(--text-color-primary);
    transform: scale(1.1);

    transition: transform .3s;
}

footer a:hover{
    transform: scale(1.1);
    transition: transform .3s;
}
```

<img src="./docs/assets/navButtons.png" alt="image of nav buttons on hover" height="200">

## DarkMode Switch

I wanted to implement a dark mode switch with a checkbox input. I have styled checkboxes before but this was a long time ago so I struggled a lot. I managed to create a switch but the animation ended up not working. I finally gave up when it took me to much time.

```html
  <label for="darkmode-toggle">
    <input type="checkbox" id="darkmode-toggle">
  </label>
```

```css
label {
    position: absolute;
    right: 10px;
    top: 10px;
    z-index: 5;
    margin: 1em;
    width: 3em;
    height: 1.5em;
    border-radius: 10em;
    background-color: var(--text-color-primary);
    box-shadow: inset 0 5px 15px rgba(0, 0, 0, 0.4), inset 0 -5px 15px rgba(255, 255, 255, 0.4);
    cursor: pointer;
    transition: .3s;
}

label:after {
    content: '';
    position: absolute;
    left: 1.5px;
    top: 1.5px;
    width: 1.3em;
    height: 1.3em;
    border-radius: 50%;
    background: linear-gradient(180deg, var(--accent-color), var(--secondary-accent-color));
    box-shadow: 0px 5px 10px rgba(0, 0, 0, 0.2);
    transition: transform .3s; /* Include the transition property here */
}

input:checked + label {
    background-color: var(--accent-color);
}

input:checked + label:after {
    right: 1.5px; 
    left: auto;
    transform: translateX(100%); 
}
```