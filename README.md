# Dillinger — optional Holm package

This release snapshot packages the [Dillinger Markdown editor by Joe McCann and its contributors](https://github.com/joemccann/dillinger). This fork's Holm adapter is optional; it is not an upstream release or endorsement. See `LICENSE` and the additional notices under `holm/web/notices/`.

`holm/` is the built, no-build-on-node package. The parent commit of this release snapshot contains the corresponding source, build instructions and tests. Validate the extracted directory with `holm app validate ./holm --spec-v1`. After the fork publishes its version tag, install on an authorized peer using an unused, dedicated hostname:

```sh
holm @<peer> app install github.com/vishnujchandran/dillinger/holm@v0.1.0 --host <new-app-host>
```

Open the app to edit Markdown with live preview, save a session, import or export a local file, or print to PDF. Sign-in is optional. Documents stay in the current browser and **are not isolated by Holm account**. Signing out does not delete them. No cloud file sync, server PDF service or OAuth credentials are included.
