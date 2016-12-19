# Best Practices

## Do

* Render at the same (or lower) frame rate 

## Don't

* Render/cause the browser to render more frequently than your target video frame rate.
** Batch/buffer events that would normally trigger rendering.
** Example: [Twitch Chat](https://blog.twitch.tv/improving-chat-rendering-performance-1c0945b82764#.a1kgusffa) (read **Batching Message updates** section)