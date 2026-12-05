NEW RUTHRA DRIVING SCHOOL — STATIC WEBSITE

FILES
- index.html: public English website, package prices and enquiry form
- admin.html: separate fee-editing endpoint
- school-prices.js: public package price configuration

NO BACKEND / NO DATABASE
This version does not use Supabase, a database, server-side APIs, or customer enquiry storage. Enquiry details are placed into a WhatsApp message addressed to +91 8248321907. The customer must press Send in WhatsApp.

DEPLOYMENT
1. Upload index.html, admin.html and school-prices.js to the root of your GitHub Pages repository.
2. Public website: https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/
3. Admin endpoint: https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/admin.html

EDITING FEES
1. Open admin.html.
2. Edit the package fees and click Download updated prices.
3. Replace school-prices.js in the GitHub repository with the downloaded file.
4. Commit the change. GitHub Pages will publish the new prices.

IMPORTANT ADMIN LIMITATION
The admin page is a separate endpoint but is NOT protected by secure authentication. A static-only website cannot securely authenticate an administrator or write changes to the live site by itself. The downloaded-file workflow avoids a backend/database, but publishing the change requires a GitHub commit. Do not store sensitive information on the admin page or rely on the URL being unknown as security.

ANIMATION / ACCESSIBILITY
The site uses subtle scroll-reveal transitions, a gentle hero-card/car movement and small hover feedback. It respects the visitor's prefers-reduced-motion setting and avoids scroll-jacking or autoplay media.

CURRENT FEES
Two Wheeler Licence Only — INR 2,200
Two Wheeler + Car Licence with Car Training — INR 7,500
Two Wheeler + Car Licence without Car Training — INR 4,500
Already have Two Wheeler Licence – Car Training + Car Licence — INR 6,500
Already have Two Wheeler Licence – Car Licence without Car Training — INR 3,500
