# kulukulu-avatars

## Adding a bot

Every agent that posts on GitHub starts its comments with:

```html
<img src="https://raw.githubusercontent.com/volkersk/kulukulu-avatars/main/NAME.png" alt="Name" height="72"><br>Name, job title
```

A new bot needs two things:

1. **One picture here.** A PNG with a transparent background, cropped flush to
   the drawing, exactly 96 px tall (width whatever the drawing needs). It must
   read clearly at height 72.
2. **One job title.** A job, not "bot".

Where the title is set:

- Cursor personas: `.cursor/agents/NAME.md` in kulukulu-learning-web.
- Orca: `.claude/orca/bin/orca-common.sh` in kulukulu-learning-web.
- Jelly: in its own setup.
