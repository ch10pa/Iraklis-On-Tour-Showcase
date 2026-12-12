# Iraklis On Tour

Sometimes an away day means crossing Thessaloniki to play Aris. Sometimes it means following Iraklis to the other side of Europe. I wanted to see what all those trips looked like on one map.

**Iraklis On Tour** is an interactive globe of the club’s away matches in football, basketball and volleyball. It brings together results from 2000 onwards in Greek and English.

**[Explore the globe](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en)** · [Ελληνικά](https://iraklis-on-tour.web-afresh.workers.dev/?lang=el) · [Match history](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history) · [Statistics](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=statistics)

[![The Iraklis On Tour globe centred on Greece, with numbered groups of venues across Europe and match statistics for all three sports](images/iraklis-on-tour.png)](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en)

## Start close to home

Open [Kleanthis Vikelidis](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&venue=kleanthis-vikelidis) in Thessaloniki. Its **Venue Passport** shows the first and most recent visits in the archive, the results there and the straight-line distance from Thessaloniki. Scroll down to see the individual games.

Now open [the football profile for Aris](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&opponent=football:aris). You’ll find more away games against Aris than you saw at that stadium. I wanted to be able to follow a rivalry across different grounds, or stay at one ground and see who else Iraklis played there.

On the globe, pick a numbered circle to zoom in on nearby venues. Get close enough and the blue map gives way to satellite imagery. You can see where the ground sits in the neighbourhood.

## Find a game you remember

Maybe you remember the city and the team, but the year is a blur. Open [History](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history) and type what you remember in Greek or English. Each match card brings the date, score, competition and venue together.

- **Narrow it down.** Combine sport, season, competition, country, opponent and stadium filters. The map and statistics follow your selection.
- **Look back at today’s date.** [On This Day](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=history&otd=1) brings together games played on this date in earlier years across all three sports.
- **Send it to a friend.** Copy the address with a venue, profile or filtered view open. They can pick up where you left off.

## Where did each team travel?

[Italy](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&country=Italy) is a good place to start. Iraklis have played there in all three sports. The country profile breaks down the results by sport and lets you explore the cities, venues and opponents behind them.

In [Statistics](https://iraklis-on-tour.web-afresh.workers.dev/?lang=en&panel=statistics), you can see which grounds Iraklis visited most, who they faced most often, which seasons were busiest and how far from Thessaloniki they played. Switch between sports to see how the picture changes.

## How I keep the archive

Finding a score is often easier than finding the ground. Clubs move, teams share arenas and cup ties sometimes take place at neutral venues. I keep a separate record for each physical venue, even when it’s had several names.

The archive is still growing. A nightly check looks for completed matches and flags conflicting results for review. A verified score can appear in History while the venue is still unknown. For some football and basketball games, I use the opponent’s usual home ground as a starting point and keep track of which locations still need confirmation.

## Under the hood

I used **React** and **TypeScript** for the site and **MapLibre GL JS** for the globe. To keep the first view light, the map draws coastlines and borders from vector data and waits until you zoom in to load satellite images.

**GitHub Actions** checks for new results each night. I keep those updates separate from the website releases, so a new match can appear without waiting for me to ship a new version of the app. **Cloudflare Workers** serves the site.

---

An independent fan project by [@ch10pa](https://github.com/ch10pa) · [Get in touch](mailto:papadopoulosch08@gmail.com)

© 2026 ch10pa. All rights reserved.

*Map credits for the screenshot — [OpenFreeMap](https://openfreemap.org/), © [OpenMapTiles](https://openmaptiles.org/), data from [© OpenStreetMap contributors (ODbL)](https://www.openstreetmap.org/copyright) and [Natural Earth](https://www.naturalearthdata.com/).*
