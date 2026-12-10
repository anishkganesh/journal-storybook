# Journal Storybook

Upload a photo of a handwritten journal entry and get back a short illustrated storybook.

[Live site](https://cis581.vercel.app)

![The Journal Storybook chat, ready for a journal photo](docs/screenshot.png)

## What it does

- Reads the handwriting in your journal photo.
- Rewrites the entry as a four-sentence story with a consistent main character.
- Draws one illustration per sentence, in a style you ask for (anime, watercolor, 3D and so on).
- Shows the result as a storybook in a chat, where you can regenerate it, copy the text or download it as HTML.

## How it works

We built this as a group project for CIS 581 at Penn. It is a React app with no backend: the browser calls OpenAI directly. GPT-4o-mini reads the image, writes the story and describes the character, and that character description is passed into every image prompt so the pictures stay consistent. The images come from `gpt-image-1`.

## Stack

React 19, TypeScript, Vite 7, Tailwind CSS 4, shadcn/ui, OpenAI.

## Run it locally

```bash
git clone https://github.com/anishkganesh/journal-storybook.git
cd journal-storybook
npm ci
cp .env.example .env.local   # then add your OpenAI key
npm run dev
```

Open http://localhost:5173.

## Notes

- The OpenAI key is used in the browser, so anyone who loads a deployed build can read it. Use a restricted key.
- Generated image links can expire, so a downloaded storybook may lose its pictures later.
- The `journal-storybook/` folder is a second copy of the app; the root is the one to run.
