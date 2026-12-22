# YouTube Playlist Support in Module SDK

## Overview

The `@lumen-media/module-sdk` exposes playlist support through the `QueueHostAPI.addUrl` interface. Modules can send a YouTube playlist URL or ID, and Lumen handles expansion and insertion into the queue (and media library).

## QueueHostAPI.addUrl Interface

```typescript
interface QueueHostAPI {
  addUrl?: (input: {
    url?: string;                    // Single video URL
    playlistUrl?: string;            // Full YouTube playlist URL
    playlistId?: string;             // Bare playlist ID (34 chars)
    position?: "end" | "next";       // Insert position (default: "end")
    duration?: number;               // Optional: video duration hint
  }) => Promise<void>;
}
```

## Usage Examples

### Add Playlist to End of Queue

```typescript
await host.queue.addUrl({
  playlistUrl: 'https://www.youtube.com/watch?v=GD9BeVw_1WA&list=PLiPWKYfyuSUyO_MB5sKNSaBfFXJkcelJ7',
  position: 'end'
});
```

### Add Playlist to Play Next (Top of Queue)

```typescript
await host.queue.addUrl({
  playlistUrl: 'https://www.youtube.com/playlist?list=PLiPWKYfyuSUyO_MB5sKNSaBfFXJkcelJ7',
  position: 'next'
});
```

### Using Bare Playlist ID

```typescript
await host.queue.addUrl({
  playlistId: 'PLiPWKYfyuSUyO_MB5sKNSaBfFXJkcelJ7',
  position: 'end'
});
```

## Supported YouTube URL Formats

The host detects playlists via regex on these patterns:
- `youtube.com/watch?v=VIDEO_ID&list=PLAYLIST_ID`
- `youtube.com/playlist?list=PLAYLIST_ID`
- `youtu.be/VIDEO_ID?list=PLAYLIST_ID`

Playlist ID pattern: `[a-zA-Z0-9_-]{34}`

## Behavior

### Queue Insertion

| Position | Behavior |
|----------|----------|
| `end` | Videos appended in playlist order (first video plays first) |
| `next` | Videos inserted at queue top in **reverse** order (so first playlist video plays next) |

### Expansion Process

1. Module calls `host.queue.addUrl({ playlistUrl })`
2. Lumen runs `yt-dlp --flat-playlist -J` (single request, no API key)
3. Parses flat JSON for all video metadata (id, title, url, duration, thumbnails)
4. Batch inserts into queue database in a single transaction
5. Emits `queue-changed` event → UI auto-refreshes
6. Shows progress toast via `toast.promise` during expansion

### Performance

- **Before**: ~500+ HTTP calls (oEmbed per video) = minutes
- **After**: 1 `yt-dlp` call + flat JSON = seconds
- Tested with 563-video playlist: ~10-15 seconds total

## Media Library (Virtual Folders)

> **Note**: As of SDK v0.17.1, `LibraryHostAPI` does not yet expose a playlist method. Playlist-to-library is available via Lumen's UI or future SDK update.

When available, the pattern will be:
```typescript
// Future API (not yet implemented)
await host.library.addPlaylist({
  playlistUrl: 'https://www.youtube.com/playlist?list=...'
});
```

The library creates a **virtual folder** at `youtube-playlists/{playlist_id}` containing all videos. These folders have no real filesystem path — "Open folder" is disabled in context menus.

## Progress Events (for Custom UI)

If building custom playlist UI, listen to app-level events:

```typescript
// In a module or custom component
const unlisten = host.events.on("playlist-expansion-progress", (payload) => {
  console.log(`${payload.current}/${payload.total} videos expanded`);
});
```

Events emitted:
- `playlist-expansion-started` — `{ playlistId: string }`
- `playlist-expansion-progress` — `{ current: number, total: number, playlistId: string }`
- `playlist-expansion-complete` — `{ addedCount: number, folder: string, playlistId: string }`
- `playlist-expansion-error` — `{ error: string, playlistId: string }`

## Version Requirements

- **Module SDK**: `>= 0.17.1`
- **Lumen App**: `>= 0.5.7` (with playlist support commit `82fc71d`)

## Testing

Test playlist (563 videos):
```
https://www.youtube.com/watch?v=GD9BeVw_1WA&list=PLiPWKYfyuSUyO_MB5sKNSaBfFXJkcelJ7
```

Expected: All videos added to queue in ~10-15 seconds with progress toast.