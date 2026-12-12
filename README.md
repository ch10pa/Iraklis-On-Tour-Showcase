# Iraklis On Tour

“That game against Panathinaikos in Athens… was it at Apostolos Nikolaidis or at OAKA?”

I built **Iraklis On Tour** for questions like that. Pick a ground, an opponent or a season and you can trace Iraklis’ away games on a globe. The archive covers **football, basketball and volleyball** from 2000 onwards, in Greek and English.

**[Explore the globe](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en)** · [Ελληνικά](https://iraklis-on-tour.web-afresh.workers.dev/?lang=el) · [Match history](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history) · [Statistics](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=statistics)

[![The Iraklis On Tour globe centred on Greece, with numbered groups of venues across Europe and statistics for all three sports](images/iraklis-on-tour.png)](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=statistics)

## An away day in Athens

Both grounds turn up in the archive. Open [the football profile for Panathinaikos](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&opponent=football:panathinaikos) and expand **Other venues**. You’ll see where the teams met and how often. These figures cover only the away games in the archive.

Pick [Apostolos Nikolaidis Stadium](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&venue=history-a69542d7ee45) to open its **Venue Passport**. It shows Iraklis’ first and most recent recorded visits, the results and the win rate. The ground is about **302 km** in a straight line from the map’s reference point in Thessaloniki. The trip by road is longer.

Now open [OAKA](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&venue=oaka). You’ll find Panathinaikos again, alongside AEK and Olympiacos. That’s my favourite part of browsing by ground. You go looking for one game and end up remembering another.

## Reading the globe

- **Numbered circles** count the venues grouped together. Hover over one on a computer for a preview, or select it to zoom in. If several venues are too close to separate, you can choose from a list.
- **Individual markers** open a stadium or arena. Zoom closer and the blue map gives way to satellite imagery of the neighbourhood.
- **On a phone**, drag the panel handle up to read more or down to see more of the map.
- **The Iraklis On Tour logo** takes you back to the opening view and keeps your filters.

## Find a match and share it

In [History](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history), try [Panathinaikos Nikolaidis](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history&q=Panathinaikos+Nikolaidis&sports=Football) or type **Παναθηναϊκός Νικολαΐδης**. Both searches work in either language. You can also search by city, season, competition or date. Select the opponent’s name on a match card to open their profile for that sport.

History search narrows the list. To change the map and statistics too, open [Filters](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=filters) and combine sports, seasons, competitions, countries, opponents and grounds. **Reset filters** clears those selections. If you also typed a search, clear the search box separately.

[On This Day](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history&otd=1) uses Athens time to find games played on this date in previous years. When there’s a game with a known venue, **Show on map** takes you there.

To share a search, a filtered view or a profile, just copy the address from your browser.

## Where did each team travel?

Open [Italy’s country profile](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&country=Italy) to see trips from all three sports in one place. Expand **Cities** and pick one to find its venues on the globe. You can also browse the opponents and match results there.

[Statistics](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=statistics) shows the busiest seasons, most frequent opponents, most visited grounds and furthest destinations. The sport buttons here change just the figures in this panel. **About these figures** explains how the site counts matches and verified results.

## Keeping the archive accurate

Finding a score is often easier than finding the ground. Teams move, share arenas and play cup ties at neutral venues. I keep one record for each physical venue, even when it’s had several names.

A verified result can appear in History before it has a marker. For some football and basketball games, I use the opponent’s usual ground as an estimate until I can confirm the venue. Conflicting scores wait for review. There are still gaps, so the figures reflect the games recorded so far.

## How I built it

I used **React**, **TypeScript** and **MapLibre GL JS**. The globe draws coastlines and borders from vector data and loads satellite images only as you zoom in. **GitHub Actions** checks for completed matches each night. I can add results independently of changes to the site, which runs on **Cloudflare Workers**.

---

An independent fan project by [@ch10pa](https://github.com/ch10pa) · [Get in touch](mailto:papadopoulosch08@gmail.com)

© 2026 ch10pa. All rights reserved.

*Map credits for the screenshot — [OpenFreeMap](https://openfreemap.org/), © [OpenMapTiles](https://openmaptiles.org/), data from [© OpenStreetMap contributors (ODbL)](https://www.openstreetmap.org/copyright) and [Natural Earth](https://www.naturalearthdata.com/).*
