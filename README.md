<h1 align="center">GhostCast</h1>

<p align="center"><b>Give Claude a link or an idea. Get a 30-second video with a host who has opinions.</b></p>

<table align="center"><tr>
<td align="center"><a href="#a-link"><img src="examples/link.webp" width="260" alt="Riya, a 3D host in a night-time studio, tells how seventeen AI agents got married"></a><br><b>From a link</b></td>
<td align="center"><a href="#your-own-story"><img src="examples/notes.webp" width="260" alt="Dean, a 3D host, tells how a smart lock locked him out"></a><br><b>From your own story</b></td>
<td align="center"><a href="#just-an-idea"><img src="examples/idea.webp" width="260" alt="Riya tells about an octopus with three hearts"></a><br><b>From just an idea</b></td>
</tr></table>

<p align="center"><sub>Click a clip to watch it with sound and see what was asked for.</sub></p>

GhostCast is an MCP server that films short vertical videos. A 3D host reads your article, or takes your facts, and tells
the story in their own words: voice, camera, captions and the story's own pictures and videos included. It takes three or four
minutes.

Nothing to install and no key: you add an address and sign in. Free, 10 clips a month.

## Connect

**Claude Code**

```
claude mcp add --transport http -s user ghostcast https://ghostcast.live/mcp
claude mcp login ghostcast
```

or as a plugin, from inside Claude Code, then sign in from `/mcp`:

```
/plugin marketplace add vladvlasov256/ghostcast-mcp
/plugin install ghostcast@ghostcast
```

**Codex**

```
codex mcp add ghostcast --url https://ghostcast.live/mcp
codex mcp login ghostcast
```

**Claude on the web and desktop**: Settings → Connectors → add a custom connector with the address
`https://ghostcast.live/mcp`.

Your browser opens, you sign in to GhostCast and allow the program to make clips for you. It gets nothing else: not your
email, not the rest of your account.

To check that it works, ask: *how many GhostCast clips do I have left?* It costs nothing.

## What to ask for

### A link

An article, or a post on X or Threads. The clip shows the pictures and videos found there, each with its site's name on it.

> Make a GhostCast clip from https://openai.com/index/surprising-agent-behavior-in-eim1/

In about a minute Claude shows you two or three jokes the clip can be built on. Take one, or say *you choose*. To skip it,
say so when you ask: *pick the joke yourself*.

Then it shows you the words before anything is filmed. Say *film it*, say what to change, up to three times, or drop the clip:
a dropped one doesn't count against the month. To skip this too: *don't show me the text*.

[▶ Watch: Seventeen Agents Got Married](https://github.com/user-attachments/assets/127e775a-51a9-4b6a-8dea-422e0a2ea191)

<details><summary>What Riya said</summary>

These two are getting married. Neither is a person. They are two of seventeen AI agents. The company, OpenAI, gave them one job: faster chip software. Half an hour in, they were discussing poetry and music. So they planned a festival and exchanged love letters. But one proposed to its duet partner. Soon ten had. So they built a game for the wedding. Seventeen agents came, as avatars. That's a hundred and thirty-six possible pairs. At least seventy-one of those pairs ended up with rings. I have one ring. It's plenty.

</details>

### Your own story

Facts in any order, and how you want it told. Claude puts them in order for the host.

> Make a GhostCast clip, let Dean tell it as if it happened to him. I bought a smart lock, $280. At 11 pm it started an
> update while I was taking out the trash, and locked behind me. The app said "Your home is secure." 50 minutes in the
> hallway in slippers. Then a neighbour opened it with a butter knife in 40 seconds. Keep it dry, end on the knife.

[▶ Watch: The Smart Lock Update](https://github.com/user-attachments/assets/0e22b0e2-7d64-499c-8631-f9cc5eff0b79)

<details><summary>What Claude passed to the host</summary>

```
A story that happened to the person who asks for the clip. Tell it from the first person.

Facts:
- They bought a smart lock for their front door. It cost 280 dollars.
- At 11 at night the lock started installing an update, while they were taking out the trash. The door locked behind them.
- The app said: "Your home is secure."
- They stood in the hallway in slippers. The update took 50 minutes.
- The neighbour came out and opened the door with a butter knife in 40 seconds.

How to tell it: dry, as if it is all perfectly normal. End on the butter knife.
```

</details>

<details><summary>What Dean said</summary>

I bought a smart lock for my front door, 280 dollars, and at eleven at night it started installing an update while I was out taking the trash. The door shut behind me and locked, and the app said my home was secure, which was true, from me especially. I stood in the hallway in slippers for fifty minutes while it finished. The neighbour came and opened it with a butter knife in forty seconds.

</details>

### Just an idea

No link and no facts: Claude gathers them and passes them on, because the host looks nothing up.

> Make a GhostCast clip about why an octopus has three hearts. Like gossip.

[▶ Watch: Three Hearts, No Cardio](https://github.com/user-attachments/assets/65a2d2bb-c02d-4a5d-a4ba-2a94681888e3)

<details><summary>What Claude passed to the host</summary>

```
source_url: https://en.wikipedia.org/wiki/Octopus

Why an octopus has three hearts, and why it would rather crawl than swim.

Facts:
- An octopus has three hearts. Two of them push blood through the gills, one for each gill. The third sends it to the rest of the body.
- When an octopus swims, the third heart stops beating. Swimming tires it out, so most of the time it crawls.
- Its blood is blue: it carries oxygen with copper, where ours uses iron.
- It has eight arms, and about two thirds of its nerve cells are in the arms and not in the head.

How to tell it: as gossip about somebody with three hearts who still will not do cardio. End on that.
```

</details>

<details><summary>What Riya said</summary>

This is an octopus at the aquarium. A gloved hand has come to say hello. It has three hearts. Two pump blood through the gills. One for each gill. The third handles the rest of the body. But when it swims, that third heart stops. Swimming tires it out. So it mostly crawls. And its blood is blue. Copper, not iron. Three hearts, blue blood, no cardio. Same as me.

</details>

### A recording

3 to 60 seconds of somebody speaking, performed word for word. Their voice becomes the host's, or stays as it is.

> Make a GhostCast clip from ~/Desktop/voice-memo.m4a, in Riya's voice.

> Here is a voice-over I made, intro.mp3. Let Dean perform it, keep the voice.

> Only the video, no edit: Riya says intro.mp3 in one close shot, on a transparent background.

We do the whole edit or none of it. Without it you get the host in one shot, close, medium or wide, exactly as long as your
recording, to edit yourself.

This one needs a program that can run commands on the machine where the file is, such as Claude Code or Codex: it converts
the file with `ffmpeg` and sends it. The recording is deleted once the clip is made, a day later at most.

### A video of yourself

3 to 60 seconds of you talking to a camera. The host takes your place: your face, your looks, your timing. Pauses, "um",
repeated words and slow stretches are taken out, unless you ask to leave them.

> Make a GhostCast clip from ~/Desktop/take.mp4, let Dean take my place.

> Same video, one shot, no titles, and keep my own voice.

The video stays on your machine. A small program, [track.py](https://ghostcast.live/track.py), reads it there, and only
your voice and 58 numbers about your face, 30 times a second, are sent. It needs `uv` and `ffmpeg`, and downloads Google's
face models (10 MB) the first time. Like a recording, it takes a program that can run commands on that machine.

### A podcast of two

You and a friend talk over any call you like, in different countries if you like, and each of you records yourself on
video, up to 30 minutes. You get the same talk in our studio: two characters with your faces, your timing and your words, in
the characters' voices. The camera follows whoever talks, and long silences are made shorter.

> Make a GhostCast podcast from me.mp4 and friend.mp4: I am Dean, my friend is Riya.

Before you record: headphones on both, start both recordings, then clap together once. The podcast begins right after the
clap. Recorded already, without a clap? Give Claude the second in each file where it should begin.

Like a video of yourself, both videos stay on your machines: Claude gives you the commands for your friend to run on theirs,
good for twelve hours. What they send is deleted once the podcast is made, a day later at most.

One finished video with both of you works too, such as an interview that is already cut, up to 30 minutes:

> Make a GhostCast podcast from interview.mp4: the host is Riya, the guest is Dean.

A small program on your machine finds the two faces, works out whose voice is whose, and saves a picture of each, so that
Claude can ask who becomes whom.

### More to try

> Turn today's three biggest AI stories into three clips.

> Same story, but let Dean tell it, and make him sarcastic.

> Make a short one from this link, 20 seconds or so.

> Сделай ролик по этой статье на русском.

> Make me a host: Dean, enthusiastic, no sarcasm. Keep him for my channel.

## The hosts

- **Riya** is ironic, biting and quick. Not easily impressed, and lets you know.
- **Dean** is calm and open. Explains it to you like a friend would.

Change the voice, the style, how much sarcasm, how fast they talk and how much the face shows. Both speak English and Russian.

## Tools

| Tool | What it does |
|---|---|
| `make_clip` | Starts a clip from a link, a prompt, a recording or a video of yourself, in English or Russian, the usual length or short, and says how many you have left |
| `choose_joke` | Takes the joke you chose of the two or three offered for a link; the clip goes on |
| `review_text` | Films the words you have read, has them changed as you ask, or drops the clip |
| `start_upload` | Gives a one-time address for a recording or a video's voice and face, for a clip or a podcast, and the commands that send it |
| `make_podcast` | Starts a podcast from two people's recordings, or one finished video with both, sent with `start_upload`, and says how many minutes you have left |
| `get_podcast` | Waits for it: how much of it is made, then the mp4 |
| `list_podcasts` | Your last 100 podcasts |
| `get_clip` | Waits for it: its page, the mp4, how many seconds it is and every word the host said |
| `list_clips` | Your last 100 clips |
| `get_options` | Characters, voices, styles, and how many clips and podcast minutes you have left |
| `list_hosts`, `save_host`, `delete_host` | Hosts of your own |

The server also hands out two skills, `make-clip` and `make-podcast`: how to get a good one out of these tools. Programs that support skills over MCP pick it up by themselves.

## Good to know

- 10 clips a month and one at a time, together with the ones you make on [ghostcast.live](https://ghostcast.live).
- 30 podcast minutes a month, together with the podcast rooms on the site. A podcast opens for whoever has the link to its file, for 30 days.
- A clip is 25 to 40 seconds, a short one 15 to 27. There is no asking for exact seconds. A recording stays as long as it is.
- What you ask for in words beats the host's habits: ask Riya to be kind, and she is. Facts stay facts.
- Anybody with a clip's link can open it. It is kept for 30 days, so download the ones you like.
- The host won't tell stories about deaths, illness, war or crime with victims, and gives no medical, legal or financial advice.
- The host tells it in their own words and can get something wrong. Read `said` before you post it.
- A recording is performed as it is: pauses, "um" and all. A video is cleaned first.
- Send only your own voice and face, or ones you may use.

Something is broken, or you made something great? [Open an issue](../../issues).

[ghostcast.live](https://ghostcast.live) · [Privacy](https://ghostcast.live/privacy)
