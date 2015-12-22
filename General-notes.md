##### Convert to ogg:

ffmpeg -i infile -acodec libvorbis outfile

##### Sound issues:

https://forums.virtualbox.org/viewtopic.php?f=7&t=20254

You can download a copy of the file /etc/modprobe.d/sound by referencing ticket number 4605, "Ubuntu Linux guest audio output slow and distorted" or you can just cut and paste it from here:

```
options snd-intel8x0 ac97_clock=48000
options snd slots=snd-intel8x0
# CvwD.FAMlirE10w6:82801AA AC'97 Audio Controller
alias snd-card-0 snd-intel8x0
```
