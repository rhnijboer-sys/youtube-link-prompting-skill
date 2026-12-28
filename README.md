# YouTube Link Prompting Skill

A skill for [Claude Code](https://claude.com/claude-code). Type `/link` before your prompt and Claude finds a YouTube video that shows what you mean. It then uses that video as the example while it works.

Words are vague. A video is not.

## Example

```
/link make the punches in my game feel heavy and funny
```

Claude will:

1. work out what the video needs to show
2. search YouTube
3. check that the link really works
4. show you the video, why it fits and what it takes from it
5. carry on with your prompt, using the video as the example

More things to try:

```
/link a website intro with a slow, calm camera move
/link explain how a sourdough starter should look after 5 days
/link a drum beat like old school hip hop
```

## Install

```bash
git clone https://github.com/Sammetjuhhh9409/youtube-link-prompting-skill.git
mkdir -p ~/.claude/skills
cp -R youtube-link-prompting-skill/skills/link ~/.claude/skills/link
```

Start a new Claude Code session and type `/link`.

To use it in one project only, copy the folder to `.claude/skills/link` inside that project.

## Good to know

- Claude needs web search or a browser to find videos.
- No API key and no YouTube account needed.
- Claude can only look at the images in a video if it has a browser or a video tool. If not, it uses the title, description or transcript and tells you so.
- Videos are used as inspiration. Nothing is downloaded or copied.

## Made by

[Sammetjuhhh9409](https://github.com/Sammetjuhhh9409)

## License

[MIT](LICENSE)
