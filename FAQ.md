# FAQ

**What do I need to run Borasuki?**
Windows 10 or 11 (x64), a compatible NVIDIA GPU and driver, and at least 7 GB of free disk space. There is no CPU fallback. It is tested on Windows 11; Windows 10 should work but has not been tested.

**Windows warns me about the installer. Is that expected?**
Yes, the installer is not code-signed. Compare its SHA-256 with the one on the [release page](https://github.com/huseyincancalti/Borasuki/releases), then choose **More info → Run anyway**.

**Why does the first start download about 3 GB?**
The installer is small and the processing components are downloaded from their publishers and checked against fixed SHA-256 hashes. An interrupted download can resume.

**My video is rejected. Which videos work?**
SDR, progressive, constant-frame-rate video. HDR, interlaced and variable-frame-rate sources are not supported in this beta.

**The job fails because the GPU ran out of memory. What can I do?**
Close other GPU-heavy apps and press **Retry**. If it keeps happening, use **Save diagnostics package** and attach it to an [issue](https://github.com/huseyincancalti/Borasuki/issues/new) after reviewing its contents.

**Are my videos uploaded anywhere?**
No. Videos, history, settings and logs stay on your computer, under `%LOCALAPPDATA%\KaraKedi\Borasuki` for app data. The update check asks GitHub for the release list and sends none of them.

**How do I update?**
Borasuki tells you when a new version is out but does not install it. Close the app and run the new installer over the old one; settings and history are kept.

**Is it free?**
Yes, the source is MIT-licensed. The downloaded processing components have their own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
