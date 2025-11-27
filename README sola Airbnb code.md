
SOLA Matt's Place — Luxury Static Website (Full Version)
=======================================================

This package contains a multi-page, luxury-themed static website for SOLA Matt's Place,
a 3BR/2BA rental property in South Lamar, Austin. It includes a direct booking request
page and placeholders for Airbnb embeds and a real availability calendar.

Pages included
--------------
- index.html         — Home / overview / amenities / gallery / Airbnb CTA
- availability.html  — Availability overview and calendar placeholder
- booking.html       — Direct "Request to Book" page (form, future Stripe/checkout ready)
- reviews.html       — Curated guest reviews + link to Airbnb reviews
- contact.html       — Contact details and inquiry form (mailto placeholder)
- attractions.html   — Local guide: dining, nightlife, shopping, landmarks
- policies.html      — House rules and booking policies

Shared elements
---------------
All pages share:
- Sticky luxury header with navigation
- Footer with key stay details and Airbnb link
- Luxury-inspired styling in styles.css
- Basic JS helper in script.js (dynamic year + booking form demo)

Airbnb integration
------------------
Your canonical Airbnb listing URL is:

    https://www.airbnb.com/rooms/1562601819568784428

In several places you'll see blocks like:

    <div class="airbnb-embed-placeholder">
      <a href="https://www.airbnb.com/rooms/1562601819568784428" ...>View SOLA Matt's Place on Airbnb</a>
    </div>

From your Airbnb Host Dashboard you can:
1. Open your listing
2. Use Share → Embed (if available)
3. Copy the generated HTML
4. Paste it inside these placeholder divs, replacing the link.

Availability calendar
---------------------
This starter includes a visual placeholder for an availability calendar in availability.html:

    <div id="availability-calendar" class="availability-calendar">…</div>

If you or a developer want to build a real calendar, you can use the Airbnb iCal feed:

    https://www.airbnb.com/calendar/ical/1562601819568784428.ics?s=389e34e4ebcc7e3e8799de5fd365f3f7&locale=en

Typical approach:
- Use a small backend or serverless function (e.g., on Vercel) to fetch the iCal
- Parse booked dates
- Expose them via JSON
- Render a calendar on the client side that marks booked vs. available dates

Booking (direct)
----------------
booking.html contains a "Request to Book" form. Right now it:
- Shows a confirmation popup with the submitted data (demo mode)
- Does NOT send emails or charge cards

A developer can connect this to:
- A Vercel serverless function to email you and log requests
- Stripe Checkout or Payment Intents for secure payments
- A database or CRM if you want full reservation tracking

Contact form
------------
The contact form on contact.html is configured with a placeholder mailto action:

    action="mailto:apwalk2021@gmail.com"

For a production-ready form, connect it to:
- Formspree
- Netlify Forms
- Vercel serverless function
- Any email or CRM provider you prefer

Images
------
The /images folder contains placeholder image files (photo1.jpg, photo2.jpg, etc.).
Replace them with your real photos and keep the same filenames, or update the
image paths in index.html and other pages.

Deployment
----------
You can deploy this site on any static hosting platform, including:

- Vercel
- Netlify
- GitHub Pages
- AWS S3 + CloudFront

For Vercel:
1. Create a new project and import this folder (or push to GitHub and import repository).
2. Ensure "index.html" is the root entry.
3. No special build step is needed; it's a static site.

Customization
-------------
You can adjust:
- Colors, spacing, and typography in styles.css
- Layout or sections in each HTML file
- Copy, headings, and SEO text to match your brand voice

If you'd like in the future, you can also add:
- Full Stripe integration (payments)
- A real iCal-backed availability calendar
- Automated confirmation emails and reminders
