const http = require("http");

const PORT = 8080;
const MAX_PLACES = 20;

const NOMINATIM_URL =
    "https://nominatim.openstreetmap.org/search";

const OVERPASS_URL =
    "https://overpass-api.de/api/interpreter";

const USER_AGENT =
    "TravelMateAI/1.0 (contact: thojeshmanepalli471@gmail.com)";

// ==========================================
// FRONTEND: HTML + CSS + JAVASCRIPT
// ==========================================

const html = String.raw`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TravelMate AI | Smart Travel Planner</title>

<style>
:root {
 --primary:#123c69;
 --secondary:#087e8b;
 --light:#eff8fb;
 --text:#1e293b;
 --muted:#64748b;
 --border:#dce5ed;
 --shadow:0 10px 35px rgba(15,45,75,.08);
}

* {
 margin:0;
 padding:0;
 box-sizing:border-box;
 font-family:"Segoe UI",Arial,sans-serif;
}

body {
 background:#f3f7fc;
 color:var(--text);
 line-height:1.6;
}

header {
 background:linear-gradient(135deg,#102f52,#087e8b);
 color:white;
 padding:48px 20px 55px;
 text-align:center;
}

.brand {
 font-size:40px;
 font-weight:750;
 letter-spacing:1px;
}

.developer {
 margin-top:5px;
 color:#d5e8f3;
 font-size:17px;
}

.header-description {
 margin:17px auto 0;
 max-width:600px;
 color:#e0f2fe;
 font-size:15px;
}

.header-tag {
 display:inline-block;
 margin-top:20px;
 padding:7px 15px;
 border:1px solid rgba(255,255,255,.35);
 border-radius:30px;
 font-size:12px;
 color:#e0f2fe;
}

.container {
 width:92%;
 max-width:1000px;
 margin:38px auto;
}

.card {
 background:white;
 padding:32px;
 border-radius:18px;
 box-shadow:var(--shadow);
 border:1px solid #edf1f5;
}

.section-heading {
 color:var(--primary);
 font-size:25px;
 margin-bottom:5px;
}

.subtitle {
 color:var(--muted);
 font-size:14px;
 margin-bottom:28px;
}

.form-group {
 margin-bottom:21px;
}

label {
 display:block;
 font-weight:650;
 font-size:14px;
 margin-bottom:8px;
 color:#334155;
}

input[type="text"],input[type="time"],select {
 width:100%;
 padding:14px;
 background:white;
 border:1px solid var(--border);
 border-radius:10px;
 outline:none;
 font-size:15px;
 color:var(--text);
}

input:focus,select:focus {
 border-color:var(--secondary);
 box-shadow:0 0 0 3px rgba(8,126,139,.12);
}

.form-row {
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:20px;
}

.preferences {
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:12px;
}

.preference {
 display:flex;
 align-items:center;
 gap:9px;
 background:#f4f8fb;
 padding:13px;
 border:1px solid #e8eef4;
 border-radius:10px;
 cursor:pointer;
 font-size:14px;
 font-weight:500;
}

.preference:hover {
 background:#eaf6f8;
 border-color:var(--secondary);
}

.preference input {
 accent-color:var(--secondary);
 width:16px;
 height:16px;
}

.generate-btn {
 width:100%;
 padding:16px;
 margin-top:10px;
 background:linear-gradient(135deg,var(--secondary),var(--primary));
 color:white;
 font-size:16px;
 font-weight:700;
 border:none;
 border-radius:11px;
 cursor:pointer;
}

.generate-btn:disabled {
 opacity:.7;
 cursor:wait;
}

.loading {
 text-align:center;
 padding:35px 15px;
 margin-top:25px;
 background:var(--light);
 border-radius:12px;
 display:none;
}

.spinner {
 width:38px;
 height:38px;
 border:4px solid #d5e8ef;
 border-top:4px solid var(--secondary);
 border-radius:50%;
 animation:spin .8s linear infinite;
 margin:0 auto 14px;
}

@keyframes spin {
 to {transform:rotate(360deg);}
}

.message {
 display:none;
 padding:16px;
 margin-top:22px;
 border-radius:10px;
 font-size:14px;
 overflow-wrap:anywhere;
}

.message.error {
 display:block;
 background:#fff1f2;
 color:#be123c;
 border:1px solid #fecdd3;
}

.message.success {
 display:block;
 background:#ecfdf5;
 color:#047857;
 border:1px solid #a7f3d0;
}

.results {
 display:none;
 margin-top:30px;
}

.results-header {
 padding:23px;
 background:linear-gradient(135deg,#123c69,#087e8b);
 color:white;
 border-radius:14px;
 margin-bottom:22px;
}

.results-header h2 {
 font-size:23px;
 margin-bottom:6px;
}

.results-header p {
 font-size:14px;
 color:#e0f2fe;
}

.day-card {
 background:white;
 border:1px solid var(--border);
 border-radius:14px;
 padding:22px;
 margin-bottom:20px;
 box-shadow:0 4px 15px rgba(0,0,0,.035);
}

.day-title {
 color:var(--primary);
 font-size:20px;
 margin-bottom:17px;
 padding-bottom:12px;
 border-bottom:1px solid var(--border);
}

.activity {
 display:flex;
 gap:14px;
 margin-bottom:16px;
 align-items:flex-start;
}

.activity-icon {
 width:40px;
 height:40px;
 min-width:40px;
 display:grid;
 place-items:center;
 background:#edf7f9;
 border-radius:10px;
 font-size:19px;
}

.activity-content {
 flex:1;
 min-width:0;
}

.activity-name {
 font-weight:650;
 color:#243b53;
 font-size:15px;
 overflow-wrap:anywhere;
}

.activity-details {
 font-size:13px;
 color:var(--muted);
 margin-top:3px;
}

.map-link {
 display:inline-block;
 margin-top:6px;
 color:#087e8b;
 font-size:13px;
 font-weight:600;
 text-decoration:none;
}

.map-link:hover {
 text-decoration:underline;
}

.features {
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:17px;
 margin-top:28px;
}

.feature {
 background:white;
 padding:23px 15px;
 border-radius:13px;
 text-align:center;
 box-shadow:0 4px 15px rgba(0,0,0,.035);
}

.feature-icon {
 font-size:30px;
 margin-bottom:8px;
}

.feature h3 {
 font-size:15px;
 color:var(--primary);
 margin-bottom:5px;
}

.feature p {
 color:var(--muted);
 font-size:12px;
}

footer {
 margin-top:50px;
 padding:30px 15px;
 background:#102f52;
 color:#dbeafe;
 text-align:center;
 font-size:13px;
}

footer p {
 margin:4px 0;
}

.footer-developer {
 font-size:14px;
 margin-top:8px;
}

@media(max-width:650px) {
 .brand {font-size:31px;}
 .container {
  width:94%;
  margin:22px auto;
 }
 .card {padding:22px 17px;}
 .form-row {grid-template-columns:1fr;gap:0;}
 .preferences {
  grid-template-columns:repeat(2,1fr);
  gap:9px;
 }
 .preference {
  padding:11px 8px;
  font-size:12px;
 }
 .features {grid-template-columns:1fr;}
 .section-heading {font-size:22px;}
}
</style>
</head>

<body>

<header>
 <div class="brand">✈ TravelMate AI</div>
 <div class="developer">Developed by Thojesh</div>
 <p class="header-description">
  Discover amazing destinations, explore tourist attractions
  and organize your journey with a smart travel planner.
 </p>
 <div class="header-tag">
  SMART TRAVEL PLANNING EXPERIENCE
 </div>
</header>

<main class="container">

<section class="card">

<h2 class="section-heading">Plan Your Journey</h2>

<p class="subtitle">
 Enter your travel details and generate your personalized itinerary.
</p>

<form id="travelForm">

<div class="form-group">
 <label for="destination">Destination City / Town / Village</label>
 <input type="text" id="destination"
 placeholder="Example: Bapatla, Visakhapatnam, Araku Valley"
 required maxlength="120">
</div>

<div class="form-group">
 <label for="country">Country</label>
 <input type="text" id="country" value="India"
 placeholder="Enter country" required maxlength="80">
</div>

<div class="form-row">

<div class="form-group">
 <label for="days">Number of Travel Days</label>
 <select id="days" required>
  <option value="">Select days</option>
  <option value="1">1 Day</option>
  <option value="2">2 Days</option>
  <option value="3">3 Days</option>
  <option value="4">4 Days</option>
  <option value="5">5 Days</option>
  <option value="7">7 Days</option>
  <option value="10">10 Days</option>
  <option value="15">15 Days</option>
  <option value="30">30 Days</option>
 </select>
</div>

<div class="form-group">
 <label for="startTime">Starting Time</label>
 <input type="time" id="startTime" value="07:00" required>
</div>

</div>

<div class="form-group">
<label>Select Your Travel Interests</label>

<div class="preferences">

<label class="preference">
 <input type="checkbox" name="interest" value="Nature"> 🌳 Nature
</label>

<label class="preference">
 <input type="checkbox" name="interest" value="Historical"> 🏛️ Historical
</label>

<label class="preference">
 <input type="checkbox" name="interest" value="Temples"> 🛕 Temples
</label>

<label class="preference">
 <input type="checkbox" name="interest" value="Adventure"> 🏔️ Adventure
</label>

<label class="preference">
 <input type="checkbox" name="interest" value="Beaches"> 🏖️ Beaches
</label>

<label class="preference">
 <input type="checkbox" name="interest" value="Shopping"> 🛍️ Shopping
</label>

</div>
</div>

<button type="submit" class="generate-btn" id="generateBtn">
 ✨ Generate My Travel Plan
</button>

</form>

<div class="loading" id="loading">
 <div class="spinner"></div>
 <h3>Creating Your Travel Plan...</h3>
 <p>Discovering tourist attractions and organizing your journey.</p>
</div>

<div class="message" id="message" role="status" aria-live="polite"></div>

<section class="results" id="results">

<div class="results-header">
 <h2>Your Travel Itinerary ✈️</h2>
 <p id="tripSummary"></p>
</div>

<div id="itineraryOutput"></div>

<p class="activity-details">
 Travel times and distances are estimates. Check actual routes
 and attraction opening hours before travelling.
</p>

</section>
</section>

<section class="features">

<div class="feature">
 <div class="feature-icon">📍</div>
 <h3>Smart Discovery</h3>
 <p>Discover tourist attractions around your destination.</p>
</div>

<div class="feature">
 <div class="feature-icon">🗓️</div>
 <h3>Smart Timetable</h3>
 <p>Organize your sightseeing into daily schedules.</p>
</div>

<div class="feature">
 <div class="feature-icon">🗺️</div>
 <h3>OpenStreetMap</h3>
 <p>Explore attractions using free OpenStreetMap data.</p>
</div>

</section>
</main>

<footer>
 <p>TravelMate AI © 2026</p>
 <p class="footer-developer">Developed by Thojesh</p>
 <p>Explore More. Travel Smart.</p>
</footer>

<script>

const form = document.getElementById("travelForm");
const button = document.getElementById("generateBtn");
const loading = document.getElementById("loading");
const message = document.getElementById("message");
const results = document.getElementById("results");
const itineraryOutput = document.getElementById("itineraryOutput");

function showMessage(text,type) {
 message.textContent = text;
 message.className = "message " + type;
}

function clearResults() {
 results.style.display = "none";
 itineraryOutput.replaceChildren();
 message.className = "message";
 message.textContent = "";
}

function formatTime(minutes) {
 const total = Number(minutes);

 if (!Number.isFinite(total) || total < 0) return "";

 const hours = Math.floor(total / 60);
 const mins = Math.floor(total % 60);
 const suffix = hours >= 12 ? "PM" : "AM";
 const displayHour = hours % 12 || 12;

 return displayHour + ":" +
  String(mins).padStart(2,"0") + " " + suffix;
}

function createMapLink(name) {
 const link = document.createElement("a");

 link.className = "map-link";
 link.href =
  "https://www.openstreetmap.org/search?query=" +
  encodeURIComponent(name);

 link.target = "_blank";
 link.rel = "noopener noreferrer";
 link.textContent = "View on OpenStreetMap ↗";

 return link;
}

function createActivity(item) {

 const activity = document.createElement("div");
 activity.className = "activity";

 const name = String(item.activity || "Activity");

 const isMeal =
  ["Breakfast","Lunch","Dinner"].includes(name);

 const icon = document.createElement("div");
 icon.className = "activity-icon";
 icon.textContent = isMeal ? "🍽️" : "📍";

 const content = document.createElement("div");
 content.className = "activity-content";

 const title = document.createElement("div");
 title.className = "activity-name";

 const displayTime = formatTime(item.startMinute);

 title.textContent =
  (displayTime ? displayTime + " - " : "") + name;

 content.appendChild(title);

 const details = document.createElement("div");
 details.className = "activity-details";

 if (!isMeal) {

  const parts = [];

  if (Number(item.rating) > 0)
   parts.push("⭐ Rating: " + item.rating);

  if (Number(item.distanceKm) > 0)
   parts.push("Distance: " +
    Number(item.distanceKm).toFixed(1) + " km");

  if (Number(item.travelMinutes) > 0)
   parts.push("Estimated travel: " +
    item.travelMinutes + " mins");

  if (Number(item.visitMinutes) > 0)
   parts.push("Visit duration: " +
    item.visitMinutes + " mins");

  details.textContent = parts.join(" | ");
  content.appendChild(details);
  content.appendChild(createMapLink(name));

 } else {
  details.textContent = "Meal and refreshment break";
  content.appendChild(details);
 }

 activity.appendChild(icon);
 activity.appendChild(content);

 return activity;
}

function displayItinerary(data) {

 itineraryOutput.replaceChildren();

 document.getElementById("tripSummary").textContent =
  data.destination + " | " + data.days +
  " days | " + data.placesFound +
  " attractions discovered";

 if (!Array.isArray(data.itinerary) ||
     data.itinerary.length === 0) {

  showMessage("No itinerary was returned.", "error");
  return;
 }

 data.itinerary.forEach(function(day) {

  const card = document.createElement("div");
  card.className = "day-card";

  const heading = document.createElement("h3");
  heading.className = "day-title";
  heading.textContent = "📅 Day " + day.day;

  card.appendChild(heading);

  if (Array.isArray(day.activities)) {

   day.activities.forEach(function(item) {
    card.appendChild(createActivity(item));
   });

  }

  itineraryOutput.appendChild(card);

 });

 results.style.display = "block";

 showMessage(
  "Your travel itinerary was generated successfully!",
  "success"
 );

 results.scrollIntoView({
  behavior:"smooth",
  block:"start"
 });
}

form.addEventListener("submit", async function(event) {

 event.preventDefault();
 clearResults();

 const interests = Array.from(
  document.querySelectorAll(
   'input[name="interest"]:checked'
  )
 ).map(function(item) {
  return item.value;
 });

 const requestData = {
  destination:document.getElementById("destination").value.trim(),
  country:document.getElementById("country").value.trim(),
  days:Number(document.getElementById("days").value),
  startTime:document.getElementById("startTime").value,
  interests:interests
 };

 button.disabled = true;
 button.textContent = "Generating Your Travel Plan...";
 loading.style.display = "block";

 try {

  const response = await fetch("/api/plan", {
   method:"POST",
   headers:{"Content-Type":"application/json"},
   body:JSON.stringify(requestData)
  });

  const data = await response.json();

  if (!response.ok) {
   throw new Error(data.error || "Server error");
  }

  displayItinerary(data);

 } catch(error) {

  showMessage(
   "Unable to generate your travel plan. " +
   error.message,
   "error"
  );

 } finally {

  loading.style.display = "none";
  button.disabled = false;
  button.textContent = "✨ Generate My Travel Plan";

 }

});

</script>
</body>
</html>`;

// ==========================================
// BACKEND: DESTINATION GEOCODING
// ==========================================

async function geocode(destination, country) {

    const address = destination + ", " + country;

    const url = new URL(NOMINATIM_URL);

    url.searchParams.set("q", address);
    url.searchParams.set("format", "jsonv2");
    url.searchParams.set("limit", "1");

    const response = await fetch(url, {
        headers: {
            "User-Agent": USER_AGENT
        },
        signal: AbortSignal.timeout(30000)
    });

    if (!response.ok) {
        throw new Error("Nominatim service unavailable.");
    }

    const data = await response.json();

    if (!data.length) {
        throw new Error("Destination not found. Check the city and country.");
    }

    return {
        lat: Number(data[0].lat),
        lng: Number(data[0].lon)
    };
}

// ==========================================
// TOURIST PLACE DISCOVERY
// ==========================================

async function discoverPlaces(lat, lng) {

    const query = `
[out:json][timeout:25];
(
 nwr(around:30000,${lat},${lng})
 ["tourism"~"attraction|museum|gallery|viewpoint|zoo|theme_park"];

 nwr(around:30000,${lat},${lng})
 ["historic"];

 nwr(around:30000,${lat},${lng})
 ["leisure"="park"];

 nwr(around:30000,${lat},${lng})
 ["amenity"="place_of_worship"];

 nwr(around:30000,${lat},${lng})
 ["natural"~"beach|peak|waterfall"];

 nwr(around:30000,${lat},${lng})
 ["shop"~"mall|department_store"];
);
out center tags;
`;

    const response = await fetch(OVERPASS_URL, {
        method: "POST",
        headers: {
            "Content-Type": "application/x-www-form-urlencoded",
            "User-Agent": USER_AGENT
        },
        body: new URLSearchParams({ data: query }),
        signal: AbortSignal.timeout(60000)
    });

    if (!response.ok) {
        throw new Error("Overpass API service unavailable.");
    }

    const data = await response.json();

    if (!Array.isArray(data.elements)) {
        throw new Error("Invalid tourist attraction data.");
    }

    const places = [];
    const names = new Set();

    for (const item of data.elements) {

        if (places.length >= MAX_PLACES) break;

        const tags = item.tags || {};

        if (!tags.name) continue;

        const name = tags.name.trim();

        if (!name || names.has(name.toLowerCase())) continue;

        const latitude = item.lat ?? item.center?.lat;
        const longitude = item.lon ?? item.center?.lon;

        if (!Number.isFinite(latitude) ||
            !Number.isFinite(longitude)) continue;

        names.add(name.toLowerCase());

        places.push({
            name,
            lat: latitude,
            lng: longitude,
            rating: 0,
            visited: false,
            tags
        });
    }

    return places;
}

// ==========================================
// INTEREST FILTERING
// ==========================================

function matchesInterest(place, interests) {

    if (!interests.length) return true;

    const tags = place.tags || {};

    const categories = [];

    if (tags.natural || tags.leisure === "park")
        categories.push("Nature");

    if (tags.historic || tags.tourism === "museum")
        categories.push("Historical");

    if (tags.amenity === "place_of_worship")
        categories.push("Temples");

    if (tags.tourism === "viewpoint" ||
        tags.tourism === "theme_park" ||
        tags.sport)
        categories.push("Adventure");

    if (tags.natural === "beach" ||
        tags.leisure === "beach")
        categories.push("Beaches");

    if (tags.shop)
        categories.push("Shopping");

    return interests.some(function(interest) {
        return categories.includes(interest);
    });
}

// ==========================================
// DISTANCE CALCULATION
// ==========================================

function radians(degree) {
    return degree * Math.PI / 180;
}

function distanceKm(lat1, lon1, lat2, lon2) {

    const dLat = radians(lat2 - lat1);
    const dLon = radians(lon2 - lon1);

    const a =
        Math.sin(dLat / 2) ** 2 +
        Math.cos(radians(lat1)) *
        Math.cos(radians(lat2)) *
        Math.sin(dLon / 2) ** 2;

    return 6371 * 2 *
        Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}

// ==========================================
// CREATE MEAL
// ==========================================

function createMeal(name, time) {

    return {
        activity: name,
        time: formatTime(time),
        startMinute: time
    };
}

function formatTime(minutes) {

    const hour = Math.floor(minutes / 60) % 24;
    const minute = minutes % 60;

    return String(hour).padStart(2, "0") +
        ":" + String(minute).padStart(2, "0");
}

// ==========================================
// CREATE ITINERARY
// ==========================================

function createItinerary(places, lat, lng, days, startTime) {

    const [startHour, startMinute] =
        startTime.split(":").map(Number);

    const itinerary = [];

    let placeIndex = 0;

    for (let day = 1; day <= days; day++) {

        const activities = [];

        let currentTime = startHour * 60 + startMinute;

        let currentLat = lat;
        let currentLng = lng;

        activities.push(
            createMeal("Breakfast", currentTime)
        );

        currentTime += 30;

        let countToday = 0;
        let lunchAdded = false;

        while (countToday < 3 && placeIndex < places.length) {

            const place = places[placeIndex];

            const distance = distanceKm(
                currentLat,
                currentLng,
                place.lat,
                place.lng
            );

            const travel = Math.ceil(distance / 25 * 60);
            const visit = 90;

            if (!lunchAdded &&
                currentTime + travel + visit >= 12 * 60 &&
                currentTime < 13 * 60) {

                activities.push(
                    createMeal("Lunch", 12 * 60)
                );

                currentTime = 13 * 60;
                lunchAdded = true;
                continue;
            }

            if (currentTime + travel + visit > 18 * 60) {
                break;
            }

            currentTime += travel;

            activities.push({
                activity: place.name,
                rating: place.rating,
                distanceKm: Number(distance.toFixed(2)),
                travelMinutes: travel,
                visitMinutes: visit,
                startMinute: currentTime,
                time: formatTime(currentTime),
                latitude: place.lat,
                longitude: place.lng
            });

            currentTime += visit;

            currentLat = place.lat;
            currentLng = place.lng;

            placeIndex++;
            countToday++;
        }

        if (!lunchAdded) {
            activities.push(
                createMeal("Lunch", 12 * 60)
            );
        }

        activities.push(
            createMeal(
                "Dinner",
                Math.max(currentTime, 19 * 60)
            )
        );

        itinerary.push({
            day,
            activities
        });
    }

    return itinerary;
}

// ==========================================
// GENERATE TRAVEL PLAN
// ==========================================

async function generatePlan(input) {

    const destination = input.destination;
    const country = input.country;
    const days = Number(input.days);
    const startTime = input.startTime || "07:00";

    if (typeof destination !== "string" ||
        !destination.trim() ||
        typeof country !== "string" ||
        !country.trim()) {

        throw new Error("Enter a valid destination and country.");
    }

    if (!Number.isInteger(days) || days < 1 || days > 30) {
        throw new Error("Travel days must be between 1 and 30.");
    }

    if (!/^([01]\d|2[0-3]):[0-5]\d$/.test(startTime)) {
        throw new Error("Enter a valid starting time.");
    }

    const interests = Array.isArray(input.interests)
        ? input.interests.filter(function(value) {
            return [
                "Nature",
                "Historical",
                "Temples",
                "Adventure",
                "Beaches",
                "Shopping"
            ].includes(value);
        })
        : [];

    console.log("Searching:", destination, country);

    // Find coordinates

    const coordinates = await geocode(
        destination.trim(),
        country.trim()
    );

    console.log("Coordinates:", coordinates);

    // Discover attractions

    let places = await discoverPlaces(
        coordinates.lat,
        coordinates.lng
    );

    console.log("Places discovered:", places.length);

    // Apply selected interests

    if (interests.length) {

        const filtered = places.filter(function(place) {
            return matchesInterest(place, interests);
        });

        if (filtered.length) {
            places = filtered;
        }
    }

    if (!places.length) {
        throw new Error(
            "No tourist attractions found. Try another destination or interests."
        );
    }

    // Nearest-neighbour sorting

    const remaining = places.slice();
    const sorted = [];

    let currentLat = coordinates.lat;
    let currentLng = coordinates.lng;

    while (remaining.length) {

        let nearestIndex = 0;
        let minimum = Infinity;

        for (let i = 0; i < remaining.length; i++) {

            const distance = distanceKm(
                currentLat,
                currentLng,
                remaining[i].lat,
                remaining[i].lng
            );

            if (distance < minimum) {
                minimum = distance;
                nearestIndex = i;
            }
        }

        const selected = remaining.splice(nearestIndex, 1)[0];

        sorted.push(selected);

        currentLat = selected.lat;
        currentLng = selected.lng;
    }

    // Generate timetable

    const itinerary = createItinerary(
        sorted,
        coordinates.lat,
        coordinates.lng,
        days,
        startTime
    );

    return {
        destination,
        days,
        placesFound: places.length,
        dataSource: "OpenStreetMap",
        latitude: coordinates.lat,
        longitude: coordinates.lng,
        itinerary
    };
}

// ==========================================
// HTTP SERVER
// ==========================================

const server = http.createServer(async function(req, res) {

    // Serve frontend

    if (req.method === "GET" &&
        (req.url === "/" || req.url === "/index.html")) {

        res.writeHead(200, {
            "Content-Type": "text/html; charset=utf-8"
        });

        res.end(html);
        return;
    }

    // API endpoint

    if (req.method === "POST" &&
        req.url === "/api/plan") {

        try {

            let body = "";

            for await (const chunk of req) {

                body += chunk;

                if (body.length > 20000) {
                    throw new Error("Request is too large.");
                }
            }

            const input = JSON.parse(body);

            const result = await generatePlan(input);

            res.writeHead(200, {
                "Content-Type": "application/json; charset=utf-8"
            });

            res.end(JSON.stringify(result));

        } catch (error) {

            console.error("TravelMate error:", error.message);

            res.writeHead(400, {
                "Content-Type": "application/json; charset=utf-8"
            });

            res.end(JSON.stringify({
                error: error.message
            }));
        }

        return;
    }

    res.writeHead(404, {
        "Content-Type": "application/json"
    });

    res.end(JSON.stringify({
        error: "Page or API endpoint not found."
    }));

});

// ==========================================
// START SERVER
// ==========================================

server.listen(PORT, function() {

    console.log("");
    console.log("====================================");
    console.log("       TRAVELMATE AI SERVER");
    console.log("====================================");
    console.log("Technology : JavaScript + Node.js");
    console.log("Map Data   : OpenStreetMap");
    console.log("Geocoding  : Nominatim");
    console.log("Discovery  : Overpass API");
    console.log("Port       : " + PORT);
    console.log("====================================");
    console.log("Open your browser:");
    console.log("http://localhost:" + PORT);
    console.log("====================================");

});
