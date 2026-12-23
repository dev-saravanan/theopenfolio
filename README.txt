THE OPEN FOLIO WEBSITE

What is inside
  index.html    Your landing page
  designs/      The five designs, one separate HTML file each
  img/          Preview pictures used by the landing page

How to put it online
  1. Open your hosting file manager and go to public_html.
  2. Upload this ZIP there and choose Extract.
  3. Check that index.html sits directly inside public_html, not in another folder.
  4. Open your domain. Turn on the free SSL certificate if the address does not start with https.

Common changes
  WhatsApp number   In index.html, search for: const WA
  Prices            In index.html, search for 4,999 and 899. Also 2,500 and 2,499 for the advance.
  Design list       In index.html, search for: const DESIGNS

Using a design for a client
  Copy its file from designs/. Delete the script marked "Showcase mode", the "All designs" link
  near the end, and the sample note in the footer. Then edit the details in "const SITE".
