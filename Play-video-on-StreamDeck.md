This is a short example how to play a video on the StreamDeck.

We use the extension method `DrawFullScreenBitmap` (from the _DrawFullScreen_ example) to draw frames to StreamDeck and `AForge.Video.FFMPEG` to decode video frames.

[![Demo video of the example](https://i.imgur.com/8tlkaIg.png)](http://www.youtube.com/watch?v=tNwUG0sPmKw)

There is sill some flickering (for example right after 00:28) but at the moment I'm not exactly sure why.

All you need to do something similar is
1. StreamDeckSharp (of course) - for example via nuget
2. [DrawFullScreenBitmap extension](https://github.com/OpenStreamDeck/StreamDeckSharp/blob/master/src/StreamDeckSharp.Examples.DrawFullScreen/StreamDeckFullScreenDrawingExtension.cs)
3. And AForge.NET
_(you can use another video decoder, but IMHO AForge `VideoFileReader` is one of the simplest)_



And not a few lines of code to make it work ;-)

```csharp
static void Main(string[] args)
{
    using (var deck = StreamDeck.FromHID())
    using (VideoFileReader reader = new VideoFileReader())
    {
        reader.Open(@"C:\PathToVideo\vid.mp4");
        var fr = reader.FrameRate;
        var msWait = (int)Math.Round(1.0 / fr);

        while (true)
        {
            using (var frame = reader.ReadVideoFrame())
            {
                if (frame == null) return;
                deck.DrawFullScreenBitmap(frame);
            }
            Thread.Sleep(msWait);
        }
    }
}
```