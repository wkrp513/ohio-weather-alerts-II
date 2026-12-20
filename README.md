# Ohio Weather Alert Monitor

**Built on:** December 21, 2026
**Status:** Live and Operational

## What It Does
This is a real-time monitoring dashboard for severe weather alerts in Ohio. It was built to provide a centralized view of alerts, radar, and current conditions for specific counties.

## Features
- **Real-Time Alerts:** Polls the NWS API every 60 seconds for active alerts.
- **Targeted Coverage:** Monitors Ottawa, Montgomery, Warren, Butler, Hamilton, and Clermont counties.
- **Interactive Map:** Uses Leaflet.js with NEXRAD radar (KIND station) and Satellite overlays.
- **Current Conditions:** Displays live temperature, wind, and humidity for Cincinnati (KLUK) and Dayton (KMGY).
- **Mobile-Ready:** Designed to be added to a phone's home screen like a native app.
- 
- **Switched to RSS Feeds: We are now fetching https://api.weather.gov/alerts/active.atom?zone=OHZ... instead of the .json API.
- **RSS is Easier to Proxy: RSS feeds are simple XML files that most public proxies (like allorigins.win) accept without blocking.
- **Alert List Only: Since RSS doesn't include map coordinates, the alerts will now appear in the list at the bottom instead of on the map. This is a fair trade-off to get the data working reliably.

## Tech Stack
- **Hosting:** GitHub Pages (Free)
- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Mapping:** Leaflet.js
- **Data Sources:** National Weather Service (NWS) API, Iowa State Mesonet (Radar/Satellite)
- **Proxying:** allorigins.win / corsproxy.io (to bypass NWS User-Agent requirements)

## Lessons Learned
- NWS API requires a `User-Agent` header, which requires a proxy for browser-based requests.
- GitHub Pages requires public repos for the easiest setup (though private works with some tweaks).
- CartoDB tiles required an API key; we switched to OpenStreetMap for simplicity.
- Using the `allorigins.win` proxy is the most reliable way to fetch NWS JSON data from a static site.

## Future Ideas
- [ ] Add push notifications for tornado warnings.
- [ ] Add a 7-day forecast chart.
- [ ] Expand coverage to include Kentucky or Indiana counties.
