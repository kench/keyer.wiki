# Best Practices

## Do

* Render at the same (or lower) frame rate 

## Don't

* Render/cause the browser to render more frequently than your target video frame rate.
    * Batch/buffer events that would normally trigger rendering.
    * A keyer rendering at 30FPS only needs to perform draw 30 times in one second.  Drawing more frequently than that wastes system resources.
    * Example: [Twitch Chat](https://blog.twitch.tv/improving-chat-rendering-performance-1c0945b82764#.a1kgusffa) (read **Batching Message updates** section)