# فخ صاحبك

لعبة رابط واحد: واحد كيخبي 3 فخاخ فمتاهة، كيصيفط الرابط لصاحبو، وصاحبو عندو 30 ثانية و3 محاولات باش يوصل للراية. كل طيحة كتتسجل وكتتصيفط رجعة لصاحب الفخاخ.

Static site, no backend, no build step. The trap layout and the fall replay are encoded in the URL fragment, so a shared link is the whole game state.

- `index.html` - the whole game (fonts embedded, no external requests)
- `og.png` - link preview card
- `404.html` - redirects unknown paths back to the game, keeping the URL fragment
