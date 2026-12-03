# Scripts
Data was collected with yt-dlp (metadata, comments, auto-captions) and Pillow (contact sheets).
Key flags: `--skip-download --ignore-no-formats-error --extractor-args "youtube:skip=hls,dash,translated_subs;max_comments=40,20,0,0;comment_sort=top" --write-info-json --write-comments --write-auto-subs --sub-format json3`.
Video ids are in `../data/video_ids.txt` (`<channel> <id>`). Thumbnails: `https://i.ytimg.com/vi/<id>/hq720.jpg`.
