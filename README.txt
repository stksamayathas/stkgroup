STK GROUP WEBSITE - stkgroup.lk
================================

Contents
--------
index.html      Home (slideshow of Urban Heights and Verdant Heights)
about.html      About Us (story, vision, mission, group companies, directors)
projects.html   Projects (ongoing, construction progress galleries, completed)
contact.html    Contact Us (details, contact form, Google Map)
images/         All photos, logo and sketches
images/progress Construction progress photos, named project-date-number
brochures/      Urban Heights and Verdant Heights brochures (PDF, compressed)

These are plain HTML files with no build step. Upload the whole folder
to the web root for stkgroup.lk, keeping the folder structure.

Before going live
-----------------
1. Back up the current site first.

2. Contact form (contact.html): sent through FormSubmit (formsubmit.co)
   to sysadmin@stkgroup.biz. The first message ever sent triggers an
   activation email to that address; click the link in it once, and
   messages are delivered from then on. Fields: name, email, subject,
   message.

3. Redirect the old page addresses to the new pages (301 redirects):
     index.php          -> index.html
     about.php          -> about.html
     projects.php       -> projects.html
     project-det.php    -> projects.html
     director-det.php   -> about.html
     contact.php        -> contact.html

4. Make sure the site is served over https.

5. Fonts load from Google Fonts (Jost). The map on the Contact page is
   an embedded Google Map. Both need the visitor to be online, as usual.

Updating construction progress photos
-------------------------------------
In projects.html, near the bottom, the progress galleries are lists in
the script: gallery('uh', [...]) for Urban Heights and gallery('vh', [...])
for Verdant Heights. Each entry has a date label and a list of photo
paths. To add a new date, put the photos (1200 x 900 px, 4:3) in
images/progress/ and add a new entry at the START of the list, so the
newest date shows first.
