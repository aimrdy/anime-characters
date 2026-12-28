# anime-characters

A Claude Code skill for cel-shaded 3D anime characters. Every one of them is real geometry made in code: no model files, no textures to download. Say what you want, and Claude builds it, looks at it from every side and fixes what is wrong.

It comes with three finished characters, and a selector to change between them.

![Clover, Claude and Vesper side by side](https://raw.githubusercontent.com/aimrdy/anime-characters/media/three.webp)

One whirls round, and the next one comes back:

![Clover turns round and becomes Claude, then Vesper](https://raw.githubusercontent.com/aimrdy/anime-characters/media/change.webp)

- **Clover**: long green hair, elf ears, round glasses, clovers in the air and in her eyes
- **Claude**: orange hair, a hoodie, a small mascot on her head, and spinner words in her eyes when you come close
- **Vesper**: a black suit, horns, a red star in each eye, and she never smiles

Drag to turn, scroll to come closer, double click for the face, right button to move the picture. Keys 1, 2 and 3 change the character. Hair and cloth swing as you turn. It runs in the browser with WebGPU and Three.js.

![Their faces from near by](https://raw.githubusercontent.com/aimrdy/anime-characters/media/faces.webp)

## Install

The easy way: give Claude Code (or another agent) this link and say "install this skill".

```
https://github.com/aimrdy/anime-characters
```

By hand: copy the folder `skills/anime-characters` into `~/.claude/skills/`.

As a plugin, typed into Claude Code:

```
/plugin marketplace add aimrdy/anime-characters
/plugin install anime-characters@anime-characters
```

## Use

Just ask:

- "Set up the anime characters"
- "Add a fourth one: pink twin tails, a sailor uniform, always sleepy"
- "Give Vesper a white suit and shorter horns"

Want to look first, without an agent? Clone this repository, then:

```
node skills/anime-characters/scripts/new-project.mjs my-characters
cd my-characters
npm install
npm run dev
```

and open http://localhost:5240. The very first start takes some seconds longer, because the shapes are worked out once.

## You need

- [Node](https://nodejs.org) 22.15 or newer
- Chrome or Edge with WebGPU, and a graphics card that is not too old

Tested on Windows. It should run on macOS and Linux too; if something breaks, please open an issue.

## License

[MIT](LICENSE). What you make with it is yours.

Claude, the orange one, is a fan-made character. This project is not made by, affiliated with or endorsed by Anthropic.
