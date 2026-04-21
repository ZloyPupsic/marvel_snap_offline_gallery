# marvel_snap_offline_gallery
Stan Lee' artworks for Galleries and Museums PC installments with displays

What you're getting
8 Python files, ~925 lines, all verified:

Every module imports cleanly
Collection parser unit-tested against the sample
Live catalog fetch works (669 cards retrieved from Marvel Snap Zone)
Headless UI test passed (grid renders, tile click populates variant panel)
Sample collection runs with account fallback when Snap isn't installed

To run on your Windows box:
pip install -r requirements.txt
python main.py
If Marvel Snap is installed and has been launched at least once, it'll auto-find your CollectionState.json at %USERPROFILE%\AppData\LocalLow\Second Dinner\SNAP\Standalone\States\nvprod\CollectionState.json. Otherwise it falls back to the sample so you can see the UI immediately.


Known limitations Claude want to be upfront about

Per-variant ownership flagging is off by design (scope choice you made). The UI shows "2 of 27 variants in your collection" but doesn't mark which specific tiles you own. The count is exact.
Artist names come from MSZ's sketcher/colorist fields. Marvel Snap Zone doesn't always have a single clean "artist" field.
The catalog is community-maintained — when Second Dinner drops a new card, it lands in MSZ's feed usually within a day, but there can be a brief window where a brand-new card you own doesn't have a catalog entry yet.
Tested on sample data, not on a real CollectionState.json. The schema matches what Untapped's source expects, but if Second Dinner changes the format you'll get a parse error pointing at the issue (won't silently corrupt).

Post-v1 ideas if you want to extend later: save favorite variants to a wishlist, export owned-variants list as CSV, filter by rarity/series, image lazy-loading on scroll for faster startup.

https://imgur.com/a/G65cWFf
