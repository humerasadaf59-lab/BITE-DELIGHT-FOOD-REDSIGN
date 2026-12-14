BD FOOD POINT — redesigned restaurant website

This is a lightweight static website built with HTML, CSS and vanilla JavaScript.
No build step or framework installation is required.

RUN LOCALLY
1. Extract this folder.
2. Open index.html in a modern browser.

DEPLOY
Upload the complete bd-food-point folder to Vercel, Netlify or another static host.
For Vercel, choose the Other framework preset and leave the build command empty.

FEATURES
- Responsive restaurant landing page and mobile navigation.
- Menu categories and all supplied menu prices.
- Cart with quantity controls and persistent browser storage.
- Pickup/delivery selection and WhatsApp order-message handoff.
- Free-delivery progress indicator for orders of Rs.750 and above.
- Reduced-motion support and lightweight scroll reveal effects.

RESTAURANT DETAILS
BD FOOD POINT
Address: Jiwala Mode, Main Stop
Phone: 0302-2088407
Phone / WhatsApp: 0339-8848074

MENU / ORDER SETTINGS
Menu prices and WhatsApp destination are near the top of app.js.
WhatsApp orders are not submitted automatically: the customer must review and send
the message in WhatsApp. Delivery charges below Rs.750 are shown as to be confirmed.

FOOD PHOTOS
The site currently uses remote Unsplash fallback photos. Add your own licensed food
photos in /images using the item slugs referenced in app.js to override them.

QR CODES
The QR artwork supplied in the conversation was not installed as a live QR code because
its destination and scan validity have not been verified. Add verified QR images as
images/qr-1.jpg and images/qr-2.jpg when ready.
