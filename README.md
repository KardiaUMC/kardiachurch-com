# kardiachurch.com

Sends visitors from kardiachurch.com and www.kardiachurch.com to the church website, https://www.kardiachurch.org, keeping the rest of the address (kardiachurch.com/contact goes to www.kardiachurch.org/contact).

GitHub Pages publishes this repository at www.kardiachurch.com. A Pages site can have only one domain, so this small site exists beside the main one in KardiaUMC/website.

- `index.html` and `404.html` are the same page: every address on kardiachurch.com gets it.
- DNS for kardiachurch.com stays at Namecheap: four A records on `@` pointing to GitHub Pages and a CNAME on `www` pointing to `kardiaumc.github.io`.
