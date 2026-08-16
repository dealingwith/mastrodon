# Mastrodon

A static website generator for displaying Mastodon archive data using Astro.

## Getting Started

### Prerequisites

- Node.js 18.20.8 or higher
- npm, yarn, or bun

### Installation

1. Clone or download this repository
2. Install dependencies with your preferred package manager:

```bash
npm install
```

```bash
bun install
```

3. Start the development server:

```bash
npm run dev
```

```bash
bun run dev
```

4. Open [http://localhost:4321](http://localhost:4321) in your browser

### Adding Your Mastodon Archive

1. **Export your Mastodon data:**
   - Go to your Mastodon instance
   - Navigate to Preferences → Import and export → Data export
   - Download your archive (this may take some time for large archives)
1. **Copy the extracted archive folder into the project's `data/archives` folder**
   - You can place multiple archive folders in there
1. **Process your archive(s)**
   ```bash
   npm run combine-archives
   ```

   ```bash
   bun run combine-archives
   ```
   This script will:
   - Read all JSON files from `data/archives/`
   - Remove duplicate posts across files
   - Sort posts in reverse chronological order (newest first)
   - Create a combined `data/outbox.json` file
   - Copy your avatar and header images, and all your media files to be used in the new archive static site generation

## Supported Data Formats

The application supports multiple Mastodon export formats:

### ActivityPub Format (most common)
```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "id": "https://your-instance.social/users/username/outbox",
  "type": "OrderedCollection",
  "orderedItems": [
    {
      "id": "https://your-instance.social/users/username/statuses/123456789/activity",
      "type": "Create",
      "actor": "https://your-instance.social/users/username",
      "published": "2023-12-01T12:00:00Z",
      "object": {
        "id": "https://your-instance.social/users/username/statuses/123456789",
        "type": "Note",
        "summary": null,
        "content": "<p>Your post content here</p>",
        "published": "2023-12-01T12:00:00Z",
        "url": "https://your-instance.social/@username/123456789",
        "attributedTo": "https://your-instance.social/users/username",
        "attachment": [
          {
            "type": "Document",
            "mediaType": "image/jpeg",
            "url": "https://your-instance.social/media/image.jpg",
            "name": "Alt text for image"
          }
        ]
      }
    }
  ]
}
```

### Direct Array Format
```json
[
  {
    "id": "123456789",
    "created_at": "2023-12-01T12:00:00Z",
    "content": "<p>Your post content here</p>",
    "visibility": "public",
    "sensitive": false,
    "account": {
      "username": "youruser",
      "display_name": "Your Name"
    }
  }
]
```

### Wrapped Posts Format
```json
{
  "posts": [
    // Array of post objects as above
  ]
}
```

## Building for Production

To create a production build:

```bash
npm run build
```

```bash
bun run build
```

The built site will be in the `dist/` folder, ready to deploy to any static hosting service.

## Project Structure

```
/
├── public/
│   └── outbox.json    # Place your archive here
├── src/
│   ├── components/
│   │   └── MastodonPost.astro   # Post display component
│   ├── pages/
│   │   └── index.astro          # Main page
│   ├── types/
│   │   └── mastodon.ts          # TypeScript interfaces
│   └── utils/
│       └── loadArchive.ts       # Archive loading logic
└── package.json
```

## Commands

| Command                | Action                               |
| ---------------------- | ------------------------------------ |
| `npm install`          | Install dependencies                 |
| `bun install`          | Install dependencies with Bun        |
| `npm run dev`          | Start dev server at `localhost:4321` |
| `bun run dev`          | Start dev server at `localhost:4321` |
| `npm run build`        | Build production site to `./dist/`   |
| `bun run build`        | Build production site to `./dist/`   |
| `npm run preview`      | Preview production build locally     |
| `bun run preview`      | Preview production build locally     |
| `npm run combine-archives` | Combine multiple JSON archives into single outbox.json |
| `bun run combine-archives` | Combine multiple JSON archives into single outbox.json |
| `npm run test:build` | Verify build completeness |
| `bun run test:build` | Verify build completeness |

## Customization

### Configuration
Edit `src/config.ts` to customize site behavior:

- **`showRepliesToOthers`**: Whether to display replies to other accounts
  - `false` (default): Shows only your original posts and self-replies (threaded posts)
  - `true`: Shows all posts including replies to other people's posts

- **`enableLinkPreviews`**: Whether to generate rich link previews for external URLs
  - `false` (default): Shows plain links only (much faster builds)
  - `true`: Fetches and displays rich preview cards (slower builds)

### Styling
The fastest path to a different style is picking from [DaisyUI themes](https://daisyui.com/docs/themes/#list-of-themes) and modifying `global.css`

### Data Processing

- Not-public posts (e.g. follower-only) are excluded. 
- You can configure display of reply posts in `config.ts` -- the default is `false`. Consider how other users might feel about displaying their usernames and profile links in your archive before turning this on.

### Link Previews
Link previews can be automatically generated for external URLs in posts. To try and improve build performance it:

- uses streaming fetch -- only downloads HTML head section (not entire pages)
- has a 3-second timeout
- uses gzip/deflate for faster downloads

It also tries to cleans up escaped characters in titles (`&amp;`, `&#39;`, `&nbsp;`, etc.)

However, because generating link previews _significantly_ increases build time, they are disabled by default. You can enable them by setting `enableLinkPreviews: true` in `src/config.ts`.

## Updating Packages

Check which packages have updates available:

```bash
npm outdated
```

```bash
bun outdated
```

Update packages within the version ranges already allowed by `package.json`:

```bash
npm update
```

```bash
bun update
```

To move packages to newer major versions, update the versions in `package.json`, then reinstall dependencies:

```bash
npm install
```

```bash
bun install
```

After updating, verify the site still builds:

```bash
npm run build
npm run test:build
```

```bash
bun run build
bun run test:build
```

### Updating npm and Bun

Check your installed versions:

```bash
npm --version
```

```bash
bun --version
```

Update npm itself:

```bash
npm install -g npm@latest
```

Update Bun itself:

```bash
bun upgrade
```
