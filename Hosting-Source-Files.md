As you can see from the Enhanced Beep setting screen, you need a direct URL of the audio file to use it.

There are various ways to upload notification sounds. Those that are above the following is in the order of my recommendations.

## Mastodon

If the mastodon server that you are using is newer than v2.9.1, you can upload directly audio files to mastodon.

Upload audio files such as mp3 to mastodon just like uploading images.

If there is no particular reason, it would be better to set status privacy to "direct".

After uploading, to get the URL.

Right-click on the your audio in Mastodon and select "Copy Link address".
Now, your clipboard should have the URL of the audio.

![Enter Source URL to Enhanced Beep](https://i.imgur.com/1FBaFnF.png)

All you have to do is enter the Enhanced Beep settings!
Press the Test button and it will be successful if there is a sound.

Instead of naming files, you can write notes. This note is not mandatory and does not affect notifications.

## Cloudup

[![Cloudup logo](https://s1.cldup.com/logo/cloudup-salmon-logo.png)](https://cloudup.com/)

[Cloudup](https://cloudup.com/) is instant and easily file hosting service.

First, create an account and upload a notification sound that can be played on a browser such as `mp3` or `ogg`. It should not be difficult.

When the file becomes available, click on `MORE` in the upper right.

![Get Direct Link](https://i.imgur.com/qbvLdwC.png)

It comes out balloon that says Direct URL.
Click on the link to obtain the URL of the direct link.

![Enter Source URL to Enhanced Beep](https://i.imgur.com/1FBaFnF.png)

All you have to do is enter the Enhanced Beep settings!

Instead of naming files, you can write notes. This note is not mandatory and does not affect notifications.


## Google Drive

After uploading the file to Google Drive, then right-click and get a shareable link.

![screenshot](https://i.imgur.com/NqLUdcI.png)

You got the shareable link of the file. But this is not a direct link.

The shareable link has the following form:
```
https://drive.google.com/open?id=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

Rewrite this as follows:
```
http://drive.google.com/uc?export=view&id=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

Congrats! You have a direct link.
You are now, you can specify this in the Sound Source of Enhanced Beep.



## Convert mp3 to mp4 and Upload to Mastodon

If in order to upload the notification sound does not want to use the other services you can use this way.

Unfortunately, Mastodon servers older than 2.9.1 is can't upload `mp3` or `Ogg`, so you need to convert files before upload.

I am sorry, but the way to introduce here is difficult for those who are not familiar with computer science. I do not understand how to make it easy.

Use FFmpeg. Please install it in your environment and make the `ffmpeg` command usable.

Then just execute the command below.

```
ffmpeg -i cover.png -i sound.mp3  -loop 1 -r 1 -vcodec libx264 -acodec aac -strict experimental -ab 320k -ac 2 -ar 48000 -pix_fmt yuv420p  -shortest output.mp4
```

After creating mp4, upload it to Mastodon. It is the same procedure as uploading a normal image.

If there is no particular reason, it would be better to set status privacy to "direct".

After uploading, to get the URL.

Right-click on the video in Mastodon and select "Copy video address".
Now, your clipboard should have the URL of the video.

![Enter Source URL to Enhanced Beep](https://i.imgur.com/1FBaFnF.png)

All you have to do is enter the Enhanced Beep settings!
Press the Test button and it will be successful if there is a sound.

Instead of naming files, you can write notes. This note is not mandatory and does not affect notifications.
