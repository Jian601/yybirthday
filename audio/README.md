# Background music

`bgm.m4a` is the current background track. It plays on a loop and fades in to
the volume configured in `src/musicConfig.ts`.

To replace it:

1. Put the new audio file in this folder.
2. Open `src/musicConfig.ts` and update `src`, for example:

   ```ts
   src: "audio/bgm.mp3",
   ```

3. Adjust `volume` if needed (`0.32` is a restrained background level).
4. Run `pnpm build` and redeploy.

M4A, MP3 and WAV are supported by modern browsers. Keep the filename ASCII and
avoid files with DRM. Modern browsers usually block audible autoplay until the
first tap, click or key press; this site starts the track on the first user
interaction and includes a sound toggle in the masthead.

Please make sure you have the right to use the chosen music.
