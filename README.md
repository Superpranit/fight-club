# fight club

A memory box made with Memory Box Studio.

**Live at:** https://superpranit.github.io/fight-club/

1. Print `print/poster.pdf` (29.7 cm wide, no scaling, matte paper works best).
2. Scan the QR on the print with a phone, then point the camera at the print.
3. The photo turns into its point cloud and opens the memory box inside that memory. Double tap for the next memory.

## Files

- `index.html` scan page (laptops see the print and a link to the box)
- `targets.mind` what the camera looks for (made from `poster.jpg`)
- `box/` the memory box: `box.json` plus one `.bin` point cloud per memory
- `print/` the poster for printing (QR on a white card, tr corner)

## Put it online by hand

Upload every file, keeping the folders, to an https host so that `index.html` is served at https://superpranit.github.io/fight-club/ . On GitHub: new public repository, upload the files, then Settings → Pages → Deploy from branch `main`, folder `/`.

The page is public: anyone with the link or the print can open it.
