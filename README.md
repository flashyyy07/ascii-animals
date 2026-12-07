# ASCII Hometab

An animated ASCII hometab: ASCII animals drift across your screen behind a glass search box with Google suggestions, and a row of quick links to your favourite sites.

**Live:** https://yourname.netlify.app

## Animals

Butterfly, koi, jellyfish, dragonfly, frog, crane and crab, each with its own movement and colour. Pick one from the row at the top, click to startle them, and use the **Tweaks** panel (top right) to adjust movement and look. Your last pick is remembered.

Add `?animal=koi` or `?count=60` to the URL to choose an animal or how many appear.

## Set it up as your browser homepage

You need [Node.js](https://nodejs.org) (LTS version) installed.

### 1. Get the code

```
git clone https://github.com/YOUR-USERNAME/ascii-animals.git
cd ascii-animals
npm install
```

No Git? Click **Code → Download ZIP**, unzip it, and run `npm install` inside the folder.

### 2. Make it yours

- **Fav sites:** open `index.html`, find the `SITES` list, and edit, add or remove entries:
  ```js
  { name: "YouTube", url: "https://www.youtube.com", icon: "youtube.com" },
  ```
- **Greeting name:** search the project for `Hello,` and change the name.
- **Try it:** run `npm run dev` and open the address it prints.

### 3. Build it

```
npx vite build --base=./
```

This creates a `dist` folder, which is your finished site.

### 4. Put it online (free)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and sign up.
2. Drag the whole `dist` folder onto the page.
3. Copy the URL you get (something like `yourname.netlify.app`).

To update it later, edit, rebuild, then open your site on Netlify → **Deploys** and drag the new `dist` folder in. The URL stays the same.

### 5. Set it as your homepage

**Brave**
- `brave://settings/appearance` → turn on **Show home button** → **Enter custom web address** → paste your URL
- `brave://settings/newTab` → **New Tab Page shows** → **Homepage**
- `brave://settings/getStarted` → **On startup** → **Open the New Tab page**

**Chrome**
- Settings → Appearance → turn on **Show home button** → enter your URL
- Settings → On startup → **Open a specific page** → add your URL
- For new tabs, use an extension like *New Tab Redirect* (Chrome has no built-in option).

**Firefox**
- Settings → Home → **Homepage and new windows** and **New tabs** → **Custom URLs** → paste your URL

**Edge**
- Settings → Start, home, and new tabs → set **Home button** and **When Edge starts** to your URL.

## Notes

- Sites added with **+ Add site** are saved in that browser only, and clearing site data removes them. Sites in the `SITES` list are permanent.
- Search suggestions use Google's unofficial suggestion service. If it ever stops working, search still works.

## Credits

Forked from [ascii-animals](https://github.com/DesignerStephen1/ascii-animals) by [DesignerStephen1](https://github.com/DesignerStephen1) (MIT), which is built on the engine and renderer from [ascii-sharks](https://github.com/stackedlol/ascii-sharks) (MIT).

Changes: quick links, Google search with suggestions, simplified input bar.

## License

MIT. See [LICENSE](./LICENSE).
