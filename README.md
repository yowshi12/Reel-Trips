
<p align="center">
  <img src="docs/reel-trips-demo.gif" width="700" alt="Reel Trips demo">
</p>

<h1 align="center">
  <img src="app/assets/images/reellogo.png" width="60" align="middle" alt="Reel Trips logo"/> 🎣 Reel Trips
</h1>


**Plan a fishing trip anywhere in Japan in a few seconds.** Type a city or area and a date. Reel Trips finds a nearby river or lake, pins it on a map, and writes a fishing plan: what to expect at the spot, which fish are in season and what gear to bring. You can then change the plan by chatting with the AI.

🔗 **Live demo:** https://reel-trips-yoshi-0139b78e4e56.herokuapp.com/

## How it works

1. Sign up and click **New trip**.
2. Type a place in Japan (for example "Osaka") and pick a date.
3. The AI finds a nearby river or lake and pins it on a Google Map.
4. It writes your fishing plan: the spot, which fish are in season, and what gear to bring.
5. Want a change? Ask in the chat, like "make it beginner friendly", and the AI updates your plan.
6. All your trips are saved in **My trips**, where you can search them by location.

## My contributions

- **AI plan editing:** users can change their fishing plan in plain language, and the AI rewrites it
- **Trip cards:** a dashboard of trips with season-themed images and status badges
- **Delete trips:** delete action with nested routes
- **Search:** find trips by location with PostgreSQL full-text search and Tom Select
- **Homepage and branding:** homepage design in HTML/SCSS, real location photos, logo and browser tab icon

## Tech stack

Ruby on Rails 8 · PostgreSQL · Hotwire (Turbo + Stimulus) · Bootstrap · SCSS · RubyLLM (OpenAI GPT-4.1) · Google Maps API · Devise · pg_search · Tom Select · Heroku

## Run it locally

**Requirements:** Ruby 3.3.5, PostgreSQL

```bash
git clone https://github.com/yowshi12/Reel-Trips.git
cd Reel-Trips
bundle install
rails db:create db:migrate
```

Create a `.env` file in the project folder with your own keys:

```
API_KEY=your_openai_api_key
GOOGLE_API_BROWSER_KEY=your_google_maps_api_key
```

Then start the app:

```bash
bin/dev
```

Open http://localhost:3000 in your browser.

## Team

Built in a team of 4 as the final project of the Le Wagon Web Development Bootcamp (2026):

- [Yoshikazu Takeo](https://github.com/yowshi12)
- [Annie Ha](https://github.com/annieha1010)
- [Jonathan Spence](https://github.com/Jon-Cactus)
- Paul Essing

---

Original team repository: [annieha1010/reel-trips](https://github.com/annieha1010/reel-trips)

Rails app generated with [lewagon/rails-templates](https://github.com/lewagon/rails-templates), created by the [Le Wagon coding bootcamp](https://www.lewagon.com) team.
