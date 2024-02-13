### Playlists

To make my site as accessible as possible I also have to make my site responsive. While developing I already noticed my playlists got in the way when scaling down the screen size so I started with fixing this. I created 2 media queries so the playlists would line up a little better.

```css
@media (max-width: 1126px){
    .playlistContainer article{
        width: 32%;
    }
}

@media (max-width: 1030px){
    .playlistContainer article{
        width: 45%;
        height: 20%;
    }
}
```

I remembered this could be done much easier with flex so I looked it up on [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Mastering_wrapping_of_flex_items) and changed it a little. I removed the media queries and added "flex: 1 1 20rem;" to the .playlist article. the first 2 values stand for flex shrink and flex grow and the last value (20em) is flex basis which means that is it's original size. If a article of 20em does not fit on the row it will create another row.

```css
/* playlist page */
.playlistContainer{
    display: flex;
    gap: 1em;
    flex-wrap: wrap;
    align-content: center;
}

.playlistContainer article{
    flex: 1 1 20rem;
}

.playlistContainer iframe{
    height: 100%;
    width: 100%;
}
```

### Sidebar

The second thing I wanted to fix was the side bar. When the screen gets to small the sidebar is to big so I wanted to move this to the top. I copied the elements of the aside and put this in a navbar that is on display: none on desktop size and when the screensize is smaller than 860px the navbar will show on top of the page.

```css
  @media (max-width: 860px){
    nav{
        display: flex;
        height: 100%;
    }

    aside{
        display: none;
    }

    header{
        width: 100%;
        height: 5em;
    }

    main{
        margin: 7em 2em 0 2em;
        padding-left: 0;
        max-width: 100vw;
    }

    main > section{
        padding-right: 0;
        min-width: 100vw;
        scroll-margin: 0;
    }
  }
```

## Sections

I still had a lot of issues with all the sections. But after a while of playing with margin, padding, width and max-width I finally managed to make it a lot better.

```css
    main{
        margin: 7em 2em 0 2em;
        padding-left: 0;
        max-width: 100vw;
    }

    main > section{
        padding-right: 0;
        min-width: 100vw;
        scroll-margin: 0;
        min-width: calc(100vw - 4em);
    }
```

