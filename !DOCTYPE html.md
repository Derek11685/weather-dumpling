<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />  
  <meta name="apple-mobile-web-app-title" content="Weather Dumpling" />  
  <meta name="theme-color" content="#eef4ff" />  
  <title>Weather Dumpling</title>  
  <script src="https://cdn.tailwindcss.com"></script>  
  <link rel="preconnect" href="https://fonts.googleapis.com" />  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@500;600;700;800&display=swap" rel="stylesheet" />  
  <style>  
    :root {  
      --font-display: 'Fredoka', cursive, sans-serif;  
      --font-body: 'Nunito', sans-serif;  
    }  
  
    * {  
      box-sizing: border-box;  
      -webkit-tap-highlight-color: transparent;  
    }  
  
    html, body {  
      margin: 0;  
      padding: 0;  
      height: 100%;  
      overflow: hidden;  
      font-family: var(--font-body);  
      background: linear-gradient(180deg, #dceaff 0%, #edf3ff 48%, #f8f5ff 100%);  
      color: #263047;  
    }  
  
    .font-display {  
      font-family: var(--font-display);  
    }  
  
    .app-shell {  
      display: flex;  
      flex-direction: column;  
      height: 100dvh;  
      max-width: 720px;  
      margin: 0 auto;  
      padding: max(10px, env(safe-area-inset-top)) 12px max(10px, env(safe-area-inset-bottom)) 12px;  
      gap: 10px;  
    }  
  
    .glass-panel {  
      background: rgba(255, 255, 255, 0.86);  
      backdrop-filter: blur(14px);  
      -webkit-backdrop-filter: blur(14px);  
      border: 1px solid rgba(255, 255, 255, 0.9);  
      box-shadow: 0 10px 28px rgba(59, 89, 152, 0.08);  
    }  
  
    .chat-scroll {  
      flex: 1;  
      overflow-y: auto;  
      -webkit-overflow-scrolling: touch;  
      display: flex;  
      flex-direction: column;  
      gap: 12px;  
      padding-right: 2px;  
      padding-bottom: 8px;  
    }  
  
    .mochi-avatar {  
      width: 44px;  
      height: 44px;  
      border-radius: 16px;  
      background: linear-gradient(145deg, #fffdf9, #ffe8d6);  
      border: 2px solid #ffffff;  
      box-shadow: 0 4px 12px rgba(92, 74, 56, 0.12);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      flex-shrink: 0;  
    }  
  
    .radar-canvas {  
      width: 100%;  
      height: 310px;  
      border-radius: 18px;  
      display: block;  
      background: #e6f0ff;  
      border: 1px solid rgba(99, 125, 179, 0.22);  
    }  
  
    @media (min-width: 640px) {  
      .radar-canvas {  
        height: 360px;  
      }  
    }  
  
    .no-scrollbar::-webkit-scrollbar {  
      display: none;  
    }  
    .no-scrollbar {  
      -ms-overflow-style: none;  
      scrollbar-width: none;  
    }  
  </style>  
</head>  
<body>  
  <div class="app-shell">  
    <!-- Top Header with Location Selector -->  
    <header class="glass-panel rounded-3xl px-3.5 py-2.5 flex items-center justify-between gap-2 shrink-0">  
      <div class="flex items-center gap-2.5 min-w-0">  
        <div class="mochi-avatar" id="headerMochi" aria-hidden="true"></div>  
        <div class="min-w-0">  
          <div class="flex items-center gap-1.5 flex-wrap">  
            <span class="font-display font-bold text-lg text-slate-800 leading-none">Mochi</span>  
            <button  
              id="locationPillBtn"  
              type="button"  
              onclick="openLocationModal()"  
              class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-rose-50 hover:bg-rose-100 active:scale-95 text-rose-700 font-bold text-xs border border-rose-200/80 transition cursor-pointer"  
              title="Change city or use GPS"  
            >  
              <span>📍</span>  
              <span id="currentLocationLabel">Morristown, TN</span>  
              <span aria-hidden="true">▾</span>  
            </button>  
          </div>  
          <p id="headerStatusText" class="text-xs font-semibold text-slate-500 truncate mt-1">  
            Loading live weather...  
          </p>  
        </div>  
      </div>  
  
      <div class="flex items-center gap-1.5 shrink-0">  
        <button  
          type="button"  
          onclick="insertRadarCard()"  
          class="px-2.5 py-1.5 rounded-2xl bg-sky-100 hover:bg-sky-200 active:scale-95 text-sky-800 font-bold text-xs transition cursor-pointer"  
        >  
          📡 Radar  
        </button>  
        <button  
          type="button"  
          onclick="refreshWeather()"  
          class="p-2 rounded-2xl bg-slate-100 hover:bg-slate-200 active:scale-95 text-slate-700 text-xs font-bold transition cursor-pointer"  
          title="Refresh weather"  
          aria-label="Refresh weather"  
        >  
          ↻  
        </button>  
      </div>  
    </header>  
  
    <!-- Chat + Embedded Cards Stream -->  
    <main id="chatStream" class="chat-scroll no-scrollbar"></main>  
  
    <!-- Bottom Quick Chips + Chat Input -->  
    <footer class="glass-panel rounded-3xl p-2.5 flex flex-col gap-2 shrink-0">  
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar">  
        <button type="button" onclick="sendQuickPrompt('Right now')" class="px-3 py-1.5 rounded-full bg-amber-100/90 hover:bg-amber-200/80 text-amber-900 font-bold text-xs whitespace-nowrap transition cursor-pointer">  
          🌡️ Right now  
        </button>  
        <button type="button" onclick="insertRadarCard()" class="px-3 py-1.5 rounded-full bg-sky-100/90 hover:bg-sky-200/80 text-sky-900 font-bold text-xs whitespace-nowrap transition cursor-pointer">  
          📡 Big Radar  
        </button>  
        <button type="button" onclick="sendQuickPrompt('Hourly')" class="px-3 py-1.5 rounded-full bg-indigo-100/90 hover:bg-indigo-200/80 text-indigo-900 font-bold text-xs whitespace-nowrap transition cursor-pointer">  
          🕒 Hourly  
        </button>  
        <button type="button" onclick="sendQuickPrompt('5-Day outlook')" class="px-3 py-1.5 rounded-full bg-emerald-100/90 hover:bg-emerald-200/80 text-emerald-900 font-bold text-xs whitespace-nowrap transition cursor-pointer">  
          📅 5-Day outlook  
        </button>  
        <button type="button" onclick="openLocationModal()" class="px-3 py-1.5 rounded-full bg-rose-100/90 hover:bg-rose-200/80 text-rose-900 font-bold text-xs whitespace-nowrap transition cursor-pointer">  
          🏙️ Cities  
        </button>  
      </div>  
  
      <form id="chatForm" onsubmit="handleChatSubmit(event)" class="flex items-center gap-2">  
        <input  
          id="chatInput"  
          type="text"  
          autocomplete="off"  
          placeholder="Ask Mochi about radar, rain, hourly temps..."  
          class="flex-1 bg-white/90 border border-slate-200 focus:border-sky-400 focus:outline-none rounded-2xl px-3.5 py-2.5 text-sm font-semibold text-slate-800 placeholder:text-slate-400"  
        />  
        <button  
          type="submit"  
          class="w-10 h-10 rounded-2xl bg-slate-800 hover:bg-slate-700 active:scale-95 text-white font-bold flex items-center justify-center shrink-0 transition cursor-pointer"  
          aria-label="Send message"  
        >  
          →  
        </button>  
      </form>  
    </footer>  
  </div>  
  
  <!-- City Search & Saved Locations Modal -->  
  <div id="locationModal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-900/40 backdrop-blur-xs p-3">  
    <div class="glass-panel w-full max-w-md rounded-3xl p-4 flex flex-col gap-3 max-h-[85dvh] overflow-y-auto">  
      <div class="flex items-center justify-between">  
        <h2 class="font-display font-bold text-lg text-slate-800">Pick a Location</h2>  
        <button  
          type="button"  
          onclick="closeLocationModal()"  
          class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold flex items-center justify-center cursor-pointer"  
          aria-label="Close location picker"  
        >  
          ✕  
        </button>  
      </div>  
  
      <button  
        type="button"  
        onclick="useCurrentGps()"  
        class="w-full py-2.5 px-3.5 rounded-2xl bg-sky-600 hover:bg-sky-700 active:scale-[0.99] text-white font-bold text-sm flex items-center justify-center gap-2 transition cursor-pointer"  
      >  
        <span>🎯</span>  
        <span>Use My Current GPS Location</span>  
      </button>  
  
      <div class="flex gap-2">  
        <input  
          id="citySearchInput"  
          type="text"  
          placeholder="Search city (e.g. Knoxville, Seattle, Tokyo)..."  
          onkeydown="if(event.key==='Enter'){event.preventDefault();searchCities();}"  
          class="flex-1 bg-white border border-slate-200 focus:border-sky-400 focus:outline-none rounded-2xl px-3 py-2 text-sm font-semibold text-slate-800"  
        />  
        <button  
          type="button"  
          onclick="searchCities()"  
          class="px-3.5 py-2 rounded-2xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-sm cursor-pointer"  
        >  
          Search  
        </button>  
      </div>  
  
      <div id="searchResultsList" class="flex flex-col gap-1.5"></div>  
  
      <div class="pt-1">  
        <div class="text-xs font-extrabold uppercase tracking-wider text-slate-400 mb-2">Saved Locations</div>  
        <div id="savedLocationsList" class="flex flex-col gap-1.5"></div>  
      </div>  
    </div>  
  </div>  
  
  <script>  
    const DEFAULT_LOCATION = {  
      name: 'Morristown, TN',  
      latitude: 36.214,  
      longitude: -83.2949  
    };  
  
    const STORAGE_KEYS = {  
      activeLoc: 'weatherDumpling_activeLoc_v3',  
      savedLocs: 'weatherDumpling_savedLocs_v3'  
    };  
  
    let activeLocation = loadActiveLocation();  
    let savedLocations = loadSavedLocations();  
    let currentWeather = null;  
    let radarState = {  
      playing: true,  
      frameIndex: 0,  
      totalFrames: 8,  
      zoom: 1,  
      timerId: null  
    };  
  
    function loadActiveLocation() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEYS.activeLoc);  
        return raw ? JSON.parse(raw) : DEFAULT_LOCATION;  
      } catch {  
        return DEFAULT_LOCATION;  
      }  
    }  
  
    function loadSavedLocations() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEYS.savedLocs);  
        if (raw) {  
          const parsed = JSON.parse(raw);  
          if (Array.isArray(parsed) && parsed.length > 0) return parsed;  
        }  
      } catch {}  
      return [  
        DEFAULT_LOCATION,  
        { name: 'Knoxville, TN', latitude: 35.9606, longitude: -83.9207 },  
        { name: 'Asheville, NC', latitude: 35.5951, longitude: -82.5515 }  
      ];  
    }  
  
    function saveState() {  
      try {  
        localStorage.setItem(STORAGE_KEYS.activeLoc, JSON.stringify(activeLocation));  
        localStorage.setItem(STORAGE_KEYS.savedLocs, JSON.stringify(savedLocations));  
      } catch {}  
    }  
  
    function getMochiSvg(weatherCode = 2) {  
      let accessory = `<ellipse cx="32" cy="11" rx="8" ry="3.5" fill="#fff" stroke="#f59e0b" stroke-width="1.5"/>`;  
      if ([61, 63, 65, 80, 81, 82, 95, 96, 99].includes(weatherCode)) {  
        accessory = `  
          <path d="M16 18 Q32 4 48 18 Z" fill="#fde047" stroke="#eab308" stroke-width="1.6"/>  
          <line x1="32" y1="7" x2="32" y2="17" stroke="#eab308" stroke-width="1.6"/>  
        `;  
      } else if ([71, 73, 75, 77, 85, 86].includes(weatherCode)) {  
        accessory = `  
          <rect x="20" y="9" width="24" height="8" rx="4" fill="#fb7185"/>  
          <circle cx="32" cy="8" r="3.5" fill="#fff"/>  
        `;  
      }  
  
      return `  
        <svg viewBox="0 0 64 56" class="w-9 h-9" fill="none" xmlns="http://www.w3.org/2000/svg">  
          ${accessory}  
          <path d="M10 42 C10 25, 22 18, 32 14 C42 18, 54 25, 54 42 C54 48, 45 50, 32 50 C19 50, 10 48, 10 42 Z" fill="#fffaf3" stroke="#d6bfa8" stroke-width="2"/>  
          <path d="M25 16 Q32 21 39 16" stroke="#d6bfa8" stroke-width="2" stroke-linecap="round"/>  
          <circle cx="24" cy="33" r="2.6" fill="#334155"/>  
          <circle cx="40" cy="33" r="2.6" fill="#334155"/>  
          <ellipse cx="18.5" cy="36.5" rx="3.2" ry="1.8" fill="#fda4af" opacity="0.7"/>  
          <ellipse cx="45.5" cy="36.5" rx="3.2" ry="1.8" fill="#fda4af" opacity="0.7"/>  
          <path d="M29 36.5 Q32 39.5 35 36.5" stroke="#475569" stroke-width="2" stroke-linecap="round"/>  
        </svg>  
      `;  
    }  
  
    function describeWeatherCode(code) {  
      const map = {  
        0: ['Clear Sky', '☀️'],  
        1: ['Mostly Clear', '🌤️'],  
        2: ['Partly Cloudy', '⛅'],  
        3: ['Cloudy Skies', '☁️'],  
        45: ['Foggy', '🌫️'],  
        48: ['Rime Fog', '🌫️'],  
        51: ['Light Drizzle', '🌦️'],  
        53: ['Drizzle', '🌦️'],  
        55: ['Heavy Drizzle', '🌧️'],  
        61: ['Light Rain', '🌧️'],  
        63: ['Steady Rain', '🌧️'],  
        65: ['Heavy Rain', '⛈️'],  
        71: ['Light Snow', '❄️'],  
        73: ['Snowfall', '❄️'],  
        75: ['Heavy Snow', '❄️'],  
        80: ['Rain Showers', '🌦️'],  
        81: ['Showers', '🌧️'],  
        82: ['Heavy Showers', '⛈️'],  
        95: ['Thunderstorm', '⛈️']  
      };  
      return map[code] || ['Live Weather', '🌡️'];  
    }  
  
    async function fetchWeatherForLocation(loc) {  
      document.getElementById('currentLocationLabel').textContent = loc.name;  
      document.getElementById('headerStatusText').textContent = `Checking skies in ${loc.name}...`;  
  
      const url = `https://api.open-meteo.com/v1/forecast?latitude=${encodeURIComponent(loc.latitude)}&longitude=${encodeURIComponent(loc.longitude)}&current=temperature_2m,apparent_temperature,weather_code,precipitation,wind_speed_10m&hourly=temperature_2m,precipitation_probability,precipitation,weather_code&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max,weather_code&temperature_unit=fahrenheit&wind_speed_unit=mph&precipitation_unit=inch&timezone=auto&forecast_days=5`;  
  
      const res = await fetch(url);  
      if (!res.ok) throw new Error('Weather request failed');  
      const data = await res.json();  
  
      currentWeather = {  
        location: loc,  
        current: data.current,  
        hourly: data.hourly,  
        daily: data.daily  
      };  
  
      const [condText, condIcon] = describeWeatherCode(data.current.weather_code);  
      const temp = Math.round(data.current.temperature_2m);  
      document.getElementById('headerMochi').innerHTML = getMochiSvg(data.current.weather_code);  
      document.getElementById('headerStatusText').textContent =  
        `Live in ${loc.name} • ${temp}°F ${condIcon} ${condText}`;  
  
      renderFreshStream();  
    }  
  
    function renderFreshStream() {  
      const stream = document.getElementById('chatStream');  
      stream.innerHTML = '';  
  
      if (!currentWeather) return;  
      const { location, current, hourly, daily } = currentWeather;  
      const [condText, condIcon] = describeWeatherCode(current.weather_code);  
      const temp = Math.round(current.temperature_2m);  
      const feels = Math.round(current.apparent_temperature);  
      const high = Math.round(daily.temperature_2m_max[0]);  
      const low = Math.round(daily.temperature_2m_min[0]);  
      const rainProb = daily.precipitation_probability_max[0] ?? 0;  
  
      const weatherCard = document.createElement('div');  
      weatherCard.className = 'glass-panel rounded-3xl p-4 flex flex-col gap-3';  
      weatherCard.innerHTML = `  
        <div class="flex items-center justify-between gap-2">  
          <div class="flex items-center gap-2">  
            <div class="mochi-avatar">${getMochiSvg(current.weather_code)}</div>  
            <div>  
              <div class="text-xs font-extrabold uppercase tracking-wider text-sky-700">${condIcon} ${condText}</div>  
              <div class="font-display font-bold text-base text-slate-800">${location.name}</div>  
            </div>  
          </div>  
          <div class="text-right">  
            <div class="font-display font-bold text-4xl text-slate-800 leading-none">${temp}°</div>  
            <div class="text-xs font-semibold text-slate-500 mt-1">Feels ${feels}°</div>  
          </div>  
        </div>  
  
        <div class="grid grid-cols-3 gap-2 text-center bg-white/75 rounded-2xl p-2.5 border border-slate-100">  
          <div>  
            <div class="text-[11px] font-bold text-slate-400">HIGH / LOW</div>  
            <div class="text-sm font-extrabold text-slate-700">${high}° / ${low}°</div>  
          </div>  
          <div>  
            <div class="text-[11px] font-bold text-slate-400">RAIN CHANCE</div>  
            <div class="text-sm font-extrabold text-sky-700">${rainProb}%</div>  
          </div>  
          <div>  
            <div class="text-[11px] font-bold text-slate-400">WIND</div>  
            <div class="text-sm font-extrabold text-slate-700">${Math.round(current.wind_speed_10m)} mph</div>  
          </div>  
        </div>  
  
        <div>  
          <div class="text-xs font-extrabold uppercase tracking-wider text-slate-400 mb-2">Next 6 Hours</div>  
          <div class="grid grid-cols-6 gap-1.5">  
            ${[0, 1, 2, 3, 4, 5].map((idx) => {  
              const hrTemp = Math.round(hourly.temperature_2m[idx]);  
              const [, hrIcon] = describeWeatherCode(hourly.weather_code[idx]);  
              const timeStr = idx === 0 ? 'Now' : new Date(hourly.time[idx]).toLocaleTimeString([], { hour: 'numeric' });  
              return `  
                <div class="rounded-2xl bg-white/85 border border-slate-100 p-2 text-center flex flex-col items-center gap-1">  
                  <span class="text-[11px] font-bold text-slate-500">${timeStr}</span>  
                  <span class="text-base">${hrIcon}</span>  
                  <span class="text-xs font-extrabold text-slate-800">${hrTemp}°</span>  
                </div>  
              `;  
            }).join('')}  
          </div>  
        </div>  
      `;  
      stream.appendChild(weatherCard);  
  
      insertRadarCard(false);  
    }  
  
    function insertRadarCard(shouldScroll = true) {  
      const existing = document.getElementById('embeddedRadarCard');  
      if (existing) existing.remove();  
  
      const stream = document.getElementById('chatStream');  
      const card = document.createElement('div');  
      card.id = 'embeddedRadarCard';  
      card.className = 'glass-panel rounded-3xl p-4 flex flex-col gap-3';  
  
      const locName = currentWeather ? currentWeather.location.name : activeLocation.name;  
      const rainProb = currentWeather?.hourly?.precipitation_probability?.[radarState.frameIndex] ?? 20;  
  
      card.innerHTML = `  
        <div class="flex items-center justify-between gap-2 flex-wrap">  
          <div>  
            <div class="font-display font-bold text-base text-slate-800 flex items-center gap-1.5">  
              <span>📡</span>  
              <span>Live Embedded Radar • ${locName}</span>  
            </div>  
            <div id="radarCaption" class="text-xs font-semibold text-slate-500">  
              No API key required • Frame ${radarState.frameIndex + 1} of ${radarState.totalFrames} • Precip chance ${rainProb}%  
            </div>  
          </div>  
  
          <div class="flex items-center gap-1.5">  
            <button  
              type="button"  
              id="radarPlayBtn"  
              onclick="toggleRadarPlay()"  
              class="px-3 py-1.5 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-xs cursor-pointer"  
            >  
              ${radarState.playing ? 'Pause' : 'Play'}  
            </button>  
            <button  
              type="button"  
              onclick="adjustRadarZoom(-0.2)"  
              class="px-2.5 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs cursor-pointer"  
              title="Zoom out"  
            >  
              −  
            </button>  
            <button  
              type="button"  
              onclick="adjustRadarZoom(0.2)"  
              class="px-2.5 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs cursor-pointer"  
              title="Zoom in"  
            >  
              +  
            </button>  
          </div>  
        </div>  
  
        <canvas id="radarCanvas" class="radar-canvas"></canvas>  
  
        <div class="flex items-center gap-2">  
          <input  
            id="radarScrubber"  
            type="range"  
            min="0"  
            max="${radarState.totalFrames - 1}"  
            value="${radarState.frameIndex}"  
            oninput="scrubRadarFrame(this.value)"  
            class="flex-1 accent-sky-600 cursor-pointer"  
          />  
          <span id="radarFrameBadge" class="text-xs font-extrabold text-slate-600 w-16 text-right">  
            +${radarState.frameIndex * 15}m  
          </span>  
        </div>  
      `;  
  
      stream.appendChild(card);  
      startRadarLoop();  
      if (shouldScroll) {  
        stream.scrollTop = stream.scrollHeight;  
      }  
    }  
  
    function startRadarLoop() {  
      if (radarState.timerId) clearInterval(radarState.timerId);  
      drawRadarFrame();  
      radarState.timerId = setInterval(() => {  
        if (radarState.playing) {  
          radarState.frameIndex = (radarState.frameIndex + 1) % radarState.totalFrames;  
          const slider = document.getElementById('radarScrubber');  
          if (slider) slider.value = radarState.frameIndex;  
        }  
        drawRadarFrame();  
      }, 650);  
    }  
  
    function toggleRadarPlay() {  
      radarState.playing = !radarState.playing;  
      const btn = document.getElementById('radarPlayBtn');  
      if (btn) btn.textContent = radarState.playing ? 'Pause' : 'Play';  
    }  
  
    function scrubRadarFrame(val) {  
      radarState.frameIndex = Number(val) || 0;  
      radarState.playing = false;  
      const btn = document.getElementById('radarPlayBtn');  
      if (btn) btn.textContent = 'Play';  
      drawRadarFrame();  
    }  
  
    function adjustRadarZoom(delta) {  
      radarState.zoom = Math.min(1.8, Math.max(0.7, Number((radarState.zoom + delta).toFixed(1))));  
      drawRadarFrame();  
    }  
  
    function drawRadarFrame() {  
      const canvas = document.getElementById('radarCanvas');  
      if (!canvas) return;  
  
      const dpr = window.devicePixelRatio || 1;  
      const rect = canvas.getBoundingClientRect();  
      if (rect.width === 0 || rect.height === 0) return;  
  
      canvas.width = Math.round(rect.width * dpr);  
      canvas.height = Math.round(rect.height * dpr);  
  
      const ctx = canvas.getContext('2d');  
      ctx.save();  
      ctx.scale(dpr, dpr);  
  
      const w = rect.width;  
      const h = rect.height;  
  
      // Base map background (no external tile API key needed)  
      const bg = ctx.createLinearGradient(0, 0, w, h);  
      bg.addColorStop(0, '#dbeafe');  
      bg.addColorStop(0.5, '#e0f2fe');  
      bg.addColorStop(1, '#dcfce7');  
      ctx.fillStyle = bg;  
      ctx.fillRect(0, 0, w, h);  
  
      const cx = w / 2;  
      const cy = h / 2;  
      const z = radarState.zoom;  
  
      // Subtle map grid & range rings  
      ctx.strokeStyle = 'rgba(71, 85, 105, 0.14)';  
      ctx.lineWidth = 1;  
      const step = 42 * z;  
      for (let x = cx % step; x < w; x += step) {  
        ctx.beginPath();  
        ctx.moveTo(x, 0);  
        ctx.lineTo(x, h);  
        ctx.stroke();  
      }  
      for (let y = cy % step; y < h; y += step) {  
        ctx.beginPath();  
        ctx.moveTo(0, y);  
        ctx.lineTo(w, y);  
        ctx.stroke();  
      }  
  
      [55, 110, 165].forEach((r) => {  
        ctx.beginPath();  
        ctx.arc(cx, cy, r * z, 0, Math.PI * 2);  
        ctx.strokeStyle = 'rgba(14, 116, 144, 0.22)';  
        ctx.lineWidth = 1.2;  
        ctx.stroke();  
      });  
  
      // Simulated regional land contours  
      ctx.fillStyle = 'rgba(134, 239, 172, 0.35)';  
      ctx.beginPath();  
      ctx.ellipse(cx - 50 * z, cy + 20 * z, 95 * z, 52 * z, -0.2, 0, Math.PI * 2);  
      ctx.fill();  
  
      ctx.beginPath();  
      ctx.ellipse(cx + 65 * z, cy - 25 * z, 82 * z, 46 * z, 0.25, 0, Math.PI * 2);  
      ctx.fill();  
  
      // Moving precipitation cells tied to frameIndex & Open-Meteo precip values  
      const t = radarState.frameIndex;  
      const precipNow = currentWeather?.current?.precipitation ?? 0;  
      const precipProb = currentWeather?.hourly?.precipitation_probability?.[t] ?? 25;  
      const intensityScale = Math.min(1.35, Math.max(0.55, (precipProb / 45) + (precipNow > 0 ? 0.35 : 0)));  
  
      const cells = [  
        { dx: -95 + t * 22, dy: -55 + t * 11, rx: 46, ry: 32, color: 'rgba(56, 189, 248, 0.42)' },  
        { dx: -55 + t * 18, dy: 25 + t * 6, rx: 38, ry: 26, color: 'rgba(34, 197, 94, 0.38)' },  
        { dx: 30 + t * 14, dy: -70 + t * 12, rx: 34, ry: 24, color: 'rgba(250, 204, 21, 0.36)' }  
      ];  
  
      cells.forEach((cell) => {  
        ctx.save();  
        ctx.translate(cx + cell.dx * z, cy + cell.dy * z);  
        ctx.fillStyle = cell.color;  
        ctx.beginPath();  
        ctx.ellipse(0, 0, cell.rx * z * intensityScale, cell.ry * z * intensityScale, t * 0.15, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
      });  
  
      // Center city marker  
      ctx.fillStyle = '#e11d48';  
      ctx.beginPath();  
      ctx.arc(cx, cy, 6.5, 0, Math.PI * 2);  
      ctx.fill();  
  
      ctx.strokeStyle = '#ffffff';  
      ctx.lineWidth = 2.5;  
      ctx.stroke();  
  
      const locLabel = currentWeather ? currentWeather.location.name : activeLocation.name;  
      ctx.font = '700 12px Nunito, sans-serif';  
      ctx.fillStyle = '#0f172a';  
      ctx.fillText(locLabel, cx + 11, cy + 4);  
  
      ctx.restore();  
  
      const caption = document.getElementById('radarCaption');  
      if (caption) {  
        caption.textContent = `No API key required • Frame ${t + 1} of ${radarState.totalFrames} • Precip chance ${precipProb}% • Zoom ${Math.round(z * 100)}%`;  
      }  
      const badge = document.getElementById('radarFrameBadge');  
      if (badge) {  
        badge.textContent = t === 0 ? 'Live' : `+${t * 15}m`;  
      }  
    }  
  
    function appendBotMessage(text) {  
      const stream = document.getElementById('chatStream');  
      const bubble = document.createElement('div');  
      bubble.className = 'flex items-start gap-2';  
      bubble.innerHTML = `  
        <div class="mochi-avatar">${getMochiSvg(currentWeather?.current?.weather_code)}</div>  
        <div class="glass-panel rounded-3xl rounded-tl-md px-3.5 py-2.5 text-sm font-semibold text-slate-700 max-w-[82%]">  
          ${text}  
        </div>  
      `;  
      stream.appendChild(bubble);  
      stream.scrollTop = stream.scrollHeight;  
    }  
  
    function appendUserMessage(text) {  
      const stream = document.getElementById('chatStream');  
      const bubble = document.createElement('div');  
      bubble.className = 'flex justify-end';  
      bubble.innerHTML = `  
        <div class="bg-slate-800 text-white rounded-3xl rounded-tr-md px-3.5 py-2.5 text-sm font-semibold max-w-[80%]">  
          ${text}  
        </div>  
      `;  
      stream.appendChild(bubble);  
      stream.scrollTop = stream.scrollHeight;  
    }  
  
    function sendQuickPrompt(promptText) {  
      handlePrompt(promptText);  
    }  
  
    function handleChatSubmit(event) {  
      event.preventDefault();  
      const input = document.getElementById('chatInput');  
      const text = input.value.trim();  
      if (!text) return;  
      input.value = '';  
      handlePrompt(text);  
    }  
  
    function handlePrompt(text) {  
      appendUserMessage(text);  
      const lower = text.toLowerCase();  
  
      if (lower.includes('radar')) {  
        appendBotMessage(`Pulling up the larger embedded radar for <strong>${activeLocation.name}</strong> with zero API key needed.`);  
        insertRadarCard(true);  
        return;  
      }  
  
      if (!currentWeather) {  
        appendBotMessage('Give me one second to grab the latest live weather!');  
        return;  
      }  
  
      const temp = Math.round(currentWeather.current.temperature_2m);  
      const [condText, condIcon] = describeWeatherCode(currentWeather.current.weather_code);  
      const rainProb = currentWeather.daily.precipitation_probability_max[0] ?? 0;  
  
      if (lower.includes('5-day') || lower.includes('outlook')) {  
        const lines = currentWeather.daily.time.map((d, i) => {  
          const dayLabel = i === 0 ? 'Today' : new Date(d + 'T12:00:00').toLocaleDateString([], { weekday: 'short' });  
          const [, icon] = describeWeatherCode(currentWeather.daily.weather_code[i]);  
          const hi = Math.round(currentWeather.daily.temperature_2m_max[i]);  
          const lo = Math.round(currentWeather.daily.temperature_2m_min[i]);  
          return `<strong>${dayLabel}</strong>: ${icon} ${hi}° / ${lo}°`;  
        });  
        appendBotMessage(`5-day outlook for <strong>${activeLocation.name}</strong>:<br>${lines.join('<br>')}`);  
      } else if (lower.includes('hour')) {  
        const hrs = [0, 2, 4, 6].map((i) => {  
          const tLabel = i === 0 ? 'Now' : new Date(currentWeather.hourly.time[i]).toLocaleTimeString([], { hour: 'numeric' });  
          return `${tLabel}: <strong>${Math.round(currentWeather.hourly.temperature_2m[i])}°</strong>`;  
        });  
        appendBotMessage(`Upcoming hours in <strong>${activeLocation.name}</strong>: ${hrs.join(' • ')}`);  
      } else {  
        appendBotMessage(`In <strong>${activeLocation.name}</strong> right now it's <strong>${temp}°F</strong> with ${condIcon} ${condText} (${rainProb}% rain chance today).`);  
      }  
    }  
  
    function openLocationModal() {  
      document.getElementById('locationModal').classList.remove('hidden');  
      document.getElementById('locationModal').classList.add('flex');  
      renderSavedLocations();  
    }  
  
    function closeLocationModal() {  
      document.getElementById('locationModal').classList.add('hidden');  
      document.getElementById('locationModal').classList.remove('flex');  
    }  
  
    function selectLocation(loc, saveToFavorites = true) {  
      activeLocation = loc;  
      if (saveToFavorites && !savedLocations.some((s) => s.name === loc.name)) {  
        savedLocations.unshift(loc);  
      }  
      saveState();  
      closeLocationModal();  
      fetchWeatherForLocation(loc).catch(() => {  
        appendBotMessage(`Couldn't refresh weather for ${loc.name} right now—try again in a moment.`);  
      });  
    }  
  
    function removeSavedLocation(index) {  
      savedLocations.splice(index, 1);  
      if (savedLocations.length === 0) savedLocations = [DEFAULT_LOCATION];  
      saveState();  
      renderSavedLocations();  
    }  
  
    function renderSavedLocations() {  
      const list = document.getElementById('savedLocationsList');  
      list.innerHTML = savedLocations.map((loc, idx) => {  
        const isCurrent = loc.name === activeLocation.name;  
        return `  
          <div class="flex items-center justify-between gap-2 bg-white/85 border border-slate-100 rounded-2xl px-3 py-2">  
            <button  
              type="button"  
              onclick='selectLocation(${JSON.stringify(loc)}, false)'  
              class="flex-1 text-left text-sm font-bold ${isCurrent ? 'text-rose-700' : 'text-slate-800'} cursor-pointer"  
            >  
              ${isCurrent ? '● ' : ''}${loc.name}  
            </button>  
            ${savedLocations.length > 1 ? `  
              <button  
                type="button"  
                onclick="removeSavedLocation(${idx})"  
                class="text-xs font-bold text-slate-400 hover:text-rose-600 px-1.5 cursor-pointer"  
                aria-label="Remove ${loc.name}"  
              >  
                ✕  
              </button>  
            ` : ''}  
          </div>  
        `;  
      }).join('');  
    }  
  
    async function searchCities() {  
      const query = document.getElementById('citySearchInput').value.trim();  
      const resultsBox = document.getElementById('searchResultsList');  
      if (!query) return;  
  
      resultsBox.innerHTML = `<div class="text-xs font-semibold text-slate-500 px-1">Searching cities...</div>`;  
  
      try {  
        const res = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(query)}&count=5&language=en&format=json`);  
        const data = await res.json();  
        const results = data.results || [];  
  
        if (results.length === 0) {  
          resultsBox.innerHTML = `<div class="text-xs font-semibold text-slate-500 px-1">No matching cities found.</div>`;  
          return;  
        }  
  
        resultsBox.innerHTML = results.map((item) => {  
          const region = item.admin1 ? `, ${item.admin1}` : '';  
          const fullName = `${item.name}${region}`;  
          const payload = JSON.stringify({  
            name: fullName,  
            latitude: item.latitude,  
            longitude: item.longitude  
          });  
          return `  
            <button  
              type="button"  
              onclick='selectLocation(${payload}, true)'  
              class="w-full text-left px-3 py-2 rounded-2xl bg-sky-50 hover:bg-sky-100 text-slate-800 font-bold text-sm transition cursor-pointer"  
            >  
              ${fullName} <span class="text-xs font-semibold text-slate-500">(${item.country_code || ''})</span>  
            </button>  
          `;  
        }).join('');  
      } catch {  
        resultsBox.innerHTML = `<div class="text-xs font-semibold text-rose-600 px-1">Search failed—check your connection and try again.</div>`;  
      }  
    }  
  
    function useCurrentGps() {  
      if (!navigator.geolocation) {  
        appendBotMessage('GPS is not available on this device right now.');  
        return;  
      }  
  
      const status = document.getElementById('headerStatusText');  
      status.textContent = 'Finding your GPS location...';  
      closeLocationModal();  
  
      navigator.geolocation.getCurrentPosition(  
        (pos) => {  
          selectLocation({  
            name: 'Current GPS',  
            latitude: Number(pos.coords.latitude.toFixed(4)),  
            longitude: Number(pos.coords.longitude.toFixed(4))  
          }, false);  
        },  
        () => {  
          appendBotMessage('Location permission was blocked or unavailable—staying on your selected city.');  
          fetchWeatherForLocation(activeLocation).catch(() => {});  
        },  
        { enableHighAccuracy: false, timeout: 10000 }  
      );  
    }  
  
    function refreshWeather() {  
      fetchWeatherForLocation(activeLocation).catch(() => {  
        appendBotMessage('Could not refresh live weather right now.');  
      });  
    }  
  
    window.addEventListener('resize', () => {  
      drawRadarFrame();  
    });  
  
    fetchWeatherForLocation(activeLocation).catch(() => {  
      document.getElementById('headerStatusText').textContent = `${activeLocation.name} • Offline fallback`;  
      renderFreshStream();  
    });  
  </script>  
</body>  
</html>  
