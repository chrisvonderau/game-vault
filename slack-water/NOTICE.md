# Slack Water: what is and is not under the MIT License

Slack Water is built on Riposte: Frontline by BenDBSS. The original code is under the MIT License (`LICENSE`), which stays in place.

**Replaced in this version, made for Slack Water:** story and missions, split screen, the Wilmington riverfront (morning and sundown), the surroundings
of Azalea Gardens, the clapboard houses and signs of Tidewater Commons, name, logo, icons, menu art, music, rank-up and hit sounds, and the soldier
animations (`assets/anim/`, computed by `tools/dev/anim/make-clips.mjs`, no animation pack involved). The computer-generated announcer
voices were removed.

**Keep their own terms:**

1. **Sounds** (`assets/sfx/`): listed in `assets/sfx/credits.json`. Most are CC0, the CC BY ones are credited there and in the game.
2. **Textures and skies**: Poly Haven and ambientCG, CC0.
3. **three.js**: MIT License.
4. **Fonts**: Barlow Condensed and Saira Stencil One, SIL Open Font License 1.1 (`assets/fonts/OFL.txt`), carried inside the page.

**Before publishing:** the git history of this folder still holds the original author's logo, Suno music and Mixamo-based animation
files. Publish from a fresh repository without that history.
