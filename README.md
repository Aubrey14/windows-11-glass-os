# Windows 11 Web OS — Glass Edition

This repository publishes the Windows 11 Web OS project to GitHub Pages.

## Publish the website

1. Choose **Add file → Upload files**.
2. Upload the original file named `Windows_11_Web_OS_Glass_Edition(1).zip` to the repository root.
3. Choose **Commit changes**.
4. Open the **Actions** tab and wait for **Publish Windows 11 Web OS to GitHub Pages** to finish successfully.
5. Your public website will be available at:

   https://aubrey14.github.io/windows-11-glass-os/

The workflow extracts the ZIP and publishes its `index.html` file.

## Embed in Google Sites

After the Pages deployment succeeds, add an **Embed → Embed code** block in Google Sites and paste:

```html
<iframe
  src="https://aubrey14.github.io/windows-11-glass-os/"
  width="100%"
  height="720"
  style="border:0;"
  allowfullscreen>
</iframe>
```
