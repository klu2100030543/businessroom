# THEBUSINESSROOM

The website of THEBUSINESSROOM, a strategic content production and social media management company in Hyderabad, India.

## Local portfolio videos

Put video files in category folders under `videos/`. Each entry in
`business_room.js` has `title`, `category`, and `videoPath`; the category
matches the folder name. Titles are retained as metadata but are hidden on
the public cards. Each `videoPath` starts with `/videos/` and points to a
file in its category folder.

`index.html` loads `business_room.js` whether opened directly or served over
HTTP. Add or remove entries in that one file when the video folder changes.
The gallery shows all videos in the selected category. The Supabase portfolio
code is retained in comments in `index.html`.

Large source videos are kept locally in `videos-original/`. The compressed
copies in `videos/` are the files used by the site and committed to Git.
All 46 site videos are 720p-or-smaller H.264/AAC MP4 files. Each has a small
JPEG preview in the same folder. The gallery loads video data only when a card
is near the screen.
