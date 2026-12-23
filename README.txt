ERYLLE — PYTHON-GENERATED BIRTHDAY LETTER

Included:
- index.html: the complete interactive website
- generate_assets.py: the Python source that generates the sky artwork/data
- assets/sky-data.js: 150 generated star positions and constellation coordinates
- assets/aurora.svg: Python-generated aurora illustration
- assets/constellations.svg: Python-generated constellation line art

Python is used before publishing to generate visual assets. GitHub Pages is a static
host, so the browser displays the generated files; it does not run Python directly.

To regenerate:
    python generate_assets.py

To publish:
1. Extract this ZIP.
2. Upload index.html to the root of your GitHub repository.
3. Upload the entire assets folder beside index.html.
4. Commit changes. Keep the folder name 'assets'.

Sound effects are synthesized in the browser. Tap Open the letter or Sound On first;
browsers require a user gesture before audio can play. After that, scene and page
changes play their own cues.
