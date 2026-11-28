# OpenMusic

OpenMusic is a static, browser-first sheet-music discovery and practice hub. Visitors do not need Node.js, an account, an app install, or a backend server.

## Current catalogue
- 1,462 OpenScore Lieder records (CC0), with distinct work titles, composers, source score IDs and direct links to original MuseScore-hosted OpenScore pages and source files.
- 196 OpenScore String Quartets records (CC0), including string-quartet works and source files.
- A small set of independent demonstration entries.
- Total open-licensed catalogue imported: 1,658 unique OpenScore entries, plus demo pieces.
- Search shortcuts to MuseScore, IMSLP, Mutopia, Musopen, CPDL and OpenScore for works not in the locally indexed open catalogue.

## Features
- Search across titles, composers, instrument descriptions and source names.
- Instrument, source, difficulty and file-format filters; filters combine within a group.
- Distinct score cards and generated notation thumbnails.
- Score details, source attribution and links to original editions.
- Browser audio synthesis and synchronized note highlighting for supported MusicXML/MuseScore XML and MIDI note events.
- Piano keys, falling-note/full-piano view, and string/fretboard visualization.
- A/B passage loop, favorites/history stored locally, and import for PDF, MIDI, MusicXML, MuseScore XML and compressed MusicXML (MXL).
- Responsive dark glass UI; no first-party ads.

## Static hosting
GitHub Pages serves the root index.html and JSON catalogues in data/. No Node.js build, npm install, server process or API key is required for the public site. Browser APIs and static files handle the interaction.

## Sources, rights and attribution
The OpenScore Lieder and String Quartets datasets are CC0 and retain their source IDs and links. OpenMusic does not bulk-copy MuseScore community uploads or bypass access controls. MuseScore community scores remain discoverable through MuseScore's own search and score pages; their licenses and download permissions vary by author and work. IMSLP, Mutopia, Musopen and CPDL are linked as external discovery sources, and their own terms and licenses apply. Do not assume every score is public domain in every country; check the individual edition and jurisdiction before reuse.

## Current limitations
- The included CC0 catalogue is strongest in art song and string quartet repertoire; it is not yet a comprehensive index of every instrument or every contemporary song.
- The external provider shortcuts open the providers' own search pages rather than scraping or mirroring their catalogues.
- The note player uses available symbolic note events. A scanned PDF alone does not contain MIDI timing; exact score-following requires aligned MusicXML/MIDI data. PDF import is for viewing, not automatic optical music recognition.
- The score thumbnail is a lightweight notation preview; it is not a full MuseScore engraving engine.

## Credits
- OpenScore Lieder: https://github.com/OpenScore/Lieder (CC0)
- OpenScore String Quartets: https://github.com/OpenScore/StringQuartets (CC0)
