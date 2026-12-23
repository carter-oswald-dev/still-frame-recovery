# Still frame recovery

Turns a video of a still picture into one cleaner image. It lines up the frames, averages out compression noise, and joins panned shots into a wider picture.

Everything runs in the browser. Videos are never uploaded, and there is nothing to install or build.

## Use it

1. Choose a video, or try the built-in sample.
2. Set the start and end, and trim the frame edges.
3. Mark any captions or logos to ignore.
4. Press **Stack frames**, then compare the result with the best single frame.
5. Adjust sharpening and save the PNG.

## Best clips

- A slow handheld pan, or a handheld shot held on one picture.
- A flat subject: a print, page, poster or screen.

Locked-off clips contain few truly different frames, so the best single frame is often better than the stack. The tool warns you when this happens.

## How it works

1. Samples frames from the chosen part of the video.
2. Removes slow shading, then aligns each frame by shift, zoom, rotation and, if it helps, perspective.
3. Builds a rough average and re-aligns every frame to it, twice.
4. Evens out exposure and dark corners.
5. Combines frames, favouring sharp ones and the frame centre, and rejecting outliers such as moving glare.

Near-duplicate frames share one vote.

## Limits

- Detail blurred away in every frame can't be recovered.
- Slow-moving glare can leave faint streaks.
- Long or large clips need a lot of memory. On a phone, try 720 px and fewer frames.

## Host it on GitHub Pages

Put `index.html` in the top folder of a repository. In **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

The code is plain HTML, CSS and JavaScript in one file. The only outside request is for the Manrope font from Google Fonts; the page works without it.
