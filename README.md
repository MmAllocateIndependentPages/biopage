# bio page

a simple one page bio site. dark card with your avatar, name, pronouns, a badge, location, social links and a discord profile box. the card tilts when you move your mouse over it, there's a music button in the corner and the tab title types itself out.

no frameworks, no build step. just html, css and a bit of js.

**live example:** https://mmallocateindependentpages.github.io/websiteexample/

![preview](preview.png)

## how to use

1. download or clone the repo
2. open `index.html` in a text editor and change the stuff below
3. open `index.html` in your browser to check it
4. upload it somewhere (github pages works, see below)

## what to change

all of it is in `index.html` unless it says otherwise

- **name** – `nickname` in `.nick` and `.discord-nick`
- **pronouns** – `.pronouns`
- **badge** – the `developer` text in `.badge`
- **location** – `.location-text`
- **socials** – the `href` links for github, instagram and linkedin. delete a whole `<a>` line to remove one
- **discord** – put your user id in `https://discord.com/users/your_discord_id` (discord settings → advanced → developer mode, then right click yourself → copy user id)
- **avatar** – replace `other/imgs/avatar.jpg` (square images look best)
- **music** – replace `other/music/music.mp3`
- **tab title** – the text in `js/typewriter.js`
- **tilt** – `max` and `speed` in the script at the bottom of `index.html`. set `max: 0` to turn it off

## putting it online with github pages

1. make a new public repo and upload the files
2. go to settings → pages
3. source: deploy from a branch, branch `main`, folder `/ (root)`, save
4. after a minute it's live at `https://yourname.github.io/reponame/`

## files

```
index.html          the page
css/style.css       the look
js/tilt.js          card tilt effect (vanilla-tilt.js, MIT)
js/music.js         play / pause button
js/typewriter.js    animated tab title
other/              fonts, images, music
```

## credits

tilt effect is [vanilla-tilt.js](https://github.com/micku7zu/vanilla-tilt.js) by micku7zu (MIT). icons in the html are from [svg repo](https://www.svgrepo.com/).
