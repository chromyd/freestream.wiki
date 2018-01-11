# OCR Headaches
The quality of OCR remains problematic (with Tesseract 3.05). These tips to improve OCR quality may be useful:
- https://gist.github.com/henrik/1967035

## Update
- Following the above tips (scaling to 400% and grayscale) resulted only in drop in processing time with no gain. 
  - Authoritative Tips: https://github.com/tesseract-ocr/tesseract/wiki/ImproveQuality
  - The internally used image (`tessedit_write_images=true`) seems to be OK
- The results did not improve noticably with 4.00-alpha, despite the neural net engine (LSTM)

# Analyzing Closed Captions
Closed captions can be used as additional metadata to help determine intermissions and so on. To retrieve closed captions (from: https://stackoverflow.com/questions/3169910/can-ffmpeg-extract-closed-caption-data):
```
ffmpeg -f lavfi -i movie=Unnamed.ts[out+subcc] -map 0:1 Unnamed.srt
```