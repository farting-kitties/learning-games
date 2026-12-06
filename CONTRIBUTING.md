# How to Add a Game

You don't need to be a programmer. Plenty of us build games with an AI assistant (Claude, ChatGPT, etc.), and that's fine. Just test what you get before you share it.

## 1. Pick a game

Check [Issues](../../issues) for ideas, or open a new one so others know what you're working on.

## 2. Make a folder

Put it under the right subject, using lowercase words joined by dashes:

```
math/fraction-pizza/index.html
ela/spelling-bee/index.html
science/planet-quiz/index.html
```

The easiest way to start: copy `math/multiplication-race/index.html` and change it.

## 3. Rules for the game file

- **Everything in one `index.html` file**: HTML, CSS, and JavaScript together.
- **No outside links or downloads**: no ads, trackers, or images from other websites. Draw with emoji or CSS instead.
- **Big buttons, big text**: it should be easy to tap on a tablet.
- **Kind feedback**: "Try again!", not "Wrong!"
- **A "🏠 Home" link back to the menu**: `<a href="../../">🏠 Home</a>`
- **No personal info**: no names, photos, or school details.

## 4. Test it

Double-click your `index.html` to open it in a browser. Play it all the way through. Try it at phone size too (drag the browser window narrow).

## 5. Add it to the menu

Open the main `index.html` and copy one of the existing game cards (look for `<!-- GAME CARD -->`). Change the link, emoji, title, and description.

Also add a row to the table in `README.md`.

## 6. Share it

**On the GitHub website (easiest):**
1. Go to the repo → **Add file → Upload files**
2. Drag in your folder
3. At the bottom pick **"Create a new branch… and start a pull request"**
4. Click **Propose changes**, then **Create pull request**

**With GitHub Desktop:** create a branch, add your files, commit, push, and click **Create Pull Request**.

Another dad will review it, play it, and merge it. A minute or two later it's live on the play page.

## Reviewing someone's game

1. Open the pull request → **Files changed**
2. Download or view the `index.html` and play it
3. Check the rules above
4. Click **Review changes → Approve**, then **Merge**
