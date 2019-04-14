# Open
* add metadata to allow skipping segments (see https://medium.com/@dathanbennett/adding-chapters-to-an-mp4-file-using-ffmpeg-5e43df269687)
* decrypt and concatenate in JavaScript (with [asmcrypto/asmcrypto.js](https://github.com/asmcrypto/asmcrypto.js) and [jimmywarting/StreamSaver.js](https://github.com/jimmywarting/StreamSaver.js))
* Download to a sub-directory to allow downloading/processing more than one source at a time
* Calculate and display ETA (remaining time)

# Done
* UI improvements:
  * Allow to reload failed segments
* Use parts of m3u8 URL for the filename (do not use basename only as the path contains more information)
* UI improvements:
  * Disable Download button when no URL is entered
  * Hide download bar before download starts
  * Hide failed when zero; change download bar color when non-zero
* Download process:
  * Disable Download button while download is in progress
  * Reset on next download (avoid page reload workaround)

# Retracted
* Check feasibility of searching m3u8 files from the app
  * it appears to be too complicated and does not bring much value
* Add a button to paste the URL from clipboard
  * button is not possible due to security constraints reading the clipboard