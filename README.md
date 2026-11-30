# Git + GitHub 101: Fill in the Blanks

The game is played in **rounds**. Each round, a new story with blanks (`____`) appears in `stories/`.
Replace the blanks with the most **unexpected, absurd, wholesome-but-unhinged** thing you can think of,
and open a pull request **before the round's timer runs out**.

Scores show up on the big screen when the round ends. Top 3 win.

## Once, at the start

1. **Fork** this repo (top-right "Fork" button).
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/<this-repo>.git
   cd <this-repo>
   ```

## Every round

1. **Get the new story.** On your fork's GitHub page, click **Sync fork → Update branch**, then:
   ```bash
   git checkout main
   git pull
   ```
2. **Create a branch** for this round:
   ```bash
   git checkout -b round-1
   ```
3. **Edit** the new file in `stories/`. Replace one or more `____` with your line.
   Keep each sentence on its own line, and don't delete other lines.
4. **Stage and commit**:
   ```bash
   git add stories/
   git commit -m "Round 1 answers"
   ```
5. **Push** to your fork:
   ```bash
   git push origin round-1
   ```
6. **Open a Pull Request** on GitHub from your branch into this repo's `main`, before the timer ends.

Pushing a better answer to the same branch before the timer ends updates your PR. Anything that reaches GitHub after the round ends doesn't count.

## Rules
- Keep it funny, not mean.
- Only edit lines that contain `____`.
- Merge conflicts are expected. At the end, the organizers merge the best answers, and that's part of the lesson.
