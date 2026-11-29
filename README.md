📍 Where Is My Worker

A mobile-first, single-file web app that connects customers in Kochi, Kerala with skilled local workers (electricians, plumbers, carpenters, cleaners and more), with separate experiences for customers and workers, in English and Malayalam.

Status: Interactive front-end prototype / demo. All data is mock data held in memory. There is no backend, database or real authentication yet.

✨ Features
Common
Animated splash screen → role selection ("I need a worker" / "I am a worker") → 3-slide onboarding → sign in / register
English ↔ Malayalam language toggle (മലയാളം)
Automatic light / dark mode (follows system setting)
Mobile-first layout, installable look (Apple web-app meta tags, theme colour)
Fully self-contained: one HTML file, no dependencies, no build step
Customer side
Screen	What it does
Home	Search by worker or skill, category chips (Electrical, Plumbing, Carpentry, Cleaning, Painting, Gardening, Welding), promo banner (code WIMW2026), 🚨 SOS emergency banner, worker list
Map	Stylised map with worker pins (green = available, orange = busy), "you are here" marker, nearest-worker card, list sorted by distance
Worker detail	Bio (EN/ML), skills, rating and reviews, availability, rate per hour
Booking	Name, phone, date, time slot, hours needed, job description, live cost estimate (labour + travel), payment method (UPI / GPay, Cash on site, Card, Net banking)
Confirmation	Booking reference (WIMW####) and one-tap WhatsApp message to the worker with the booking summary
Bookings	Pending / Confirmed / Done filters, rate worker with star rating and review
Messages	Chat list and threaded chat with workers
Profile	Saved workers, payments, notifications, refer a friend, help, switch role, sign out
Worker side
Screen	What it does
Dashboard	Online / offline toggle, weekly availability (day toggles), today's earnings, new job requests with urgent flag
Jobs	Accept / decline requests, view job details, active jobs, mark as done
Earnings	Monthly total, target progress bar, weekly and per-job averages, monthly history
Messages	Chats with customers and support
Profile	Trade and hourly rate, verified badge, rating, jobs done, edit profile, switch role
🚀 Getting Started

No installation needed.

Download WhereIsMyWorker_Final.html
Open it in any modern browser (best viewed in a mobile-size window or device mode)
Pick a role and tap through sign-in. Any input works, since login is simulated.

To host it, drop the file on any static host (GitHub Pages, Cloudflare Pages, Vercel, a plain web server, etc.).

🗂 Project Structure
WhereIsMyWorker_Final.html   # HTML + CSS + JavaScript in a single file
README.md

Inside the file:

Section	Purpose
STATE	Global state: role, language, current screen, booking hours, online status
TRANSLATIONS (T)	English and Malayalam strings, read through t(key)
DATA	Mock WORKERS, BOOKINGS, CCHATS, JOB_REQUESTS, ACTIVE_JOBS, WCHATS, categories
HELPERS	Accent colours per role (blue = customer, green = worker), star formatting
Flow functions	chooseRole, buildOnboarding, buildLogin, doLogin, doRegister, launchApp
Renderers	renderCHome, renderCMap, renderCBookings, renderCChat, renderCProfile, renderWHome, renderWJobs, renderWEarnings, renderWChat, renderWProfile
Actions	doBook, openRating / submitRating, acceptJob, declineJob, markDone, sendMsg, WhatsApp helpers (waC, waW, doWA)
🧰 Tech Stack
Vanilla HTML5 / CSS3 / JavaScript (no framework, no libraries)
CSS variables for theming, with a prefers-color-scheme dark mode
Template-literal rendering into a single-page shell
WhatsApp deep links (wa.me) for contacting workers
⚠️ Current Limitations
Data resets on every refresh because nothing is persisted
Sign-in, OTP, payments, SOS, and reviews are simulated: SOS only shows an alert, and payment options are selectable but don't process anything
Map is a stylised illustration, not a real map or live GPS
Worker profiles, ratings, earnings and phone numbers are sample data
Worker verification is a visual badge only
🛣 Roadmap
[ ] Real backend and database (e.g. Supabase / Firebase) with persistent accounts
[ ] Phone OTP authentication
[ ] Real map and geolocation (Google Maps / OpenStreetMap)
[ ] Working SOS dispatch to the nearest available worker
[ ] Payments (UPI / Razorpay)
[ ] Push / SMS notifications
[ ] Real worker verification (ID + skill checks)
[ ] Expand beyond Kochi to all Kerala districts
[ ] PWA support (offline + install prompt)
📸 Demo Notes

Useful for presentations. Try this flow:

Customer: Home → filter "Electrical" → open Arjun Nair → Book → confirm → WhatsApp
Toggle മലയാളം on the role screen to show the bilingual UI
Switch role → Worker → accept a job request → check Earnings
📄 License

Add your preferred license here (e.g. MIT).

👤 Author

Built by Arjun, BCA student, Kerala.
