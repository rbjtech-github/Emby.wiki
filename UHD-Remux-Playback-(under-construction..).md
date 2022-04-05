
# Why does the Emby TV App transcode when trying to play a 4K UHD Remux on my 4K TV ? 

There are a number of possible answers – lets explore them one at a time.

## Your TV does not have the necessary hardware to natively play the UHD Remux.

Media files (MKV/MP4) created from UHD Bluray disks are designed to work with Hardware based UHD Bluray players – thus they maximise the UHD Bluray disk specification in terms of –

### Video

> **Bitrate :** The bitrate of a UHD Remux will be anything from 50Mbit/sec to 100Mbit/sec – this is  approx. 5x the bitrate that is used for 4K Netflix.  As a consequence, many TV’s do not have the hardware processing power to work with this bitrate.

> **HDR Type :** The UHD Specification allows for all types of HDR – HDR10, HDR10+, Dolby Vision.    The good news however is unlike the streaming services, if your device does not support DV, then it will fallback to HDR as they are both included. However ..

> **HDR Profile :** The UHD Specification Profile for Dolby Vision is different  vs the ‘streaming’ version, thus many TV players simply do not work with these UHD based DV profiles. 
   
### Audio

> **Uncompressed HD Audio :** The UHD Specification specifies the disk must use HD Audio – This is uncompressed High Definition Audio and uses a much larger bitrate vs uncompressed audio.

This can be any combination of the following –

* _Dolby TrueHD 7.1 (with or without Atmos)_ - Dolby TrueHD may also have an AC3 ‘Core’ – it depends on how the UHD disk was extracted.  It is usually extracted as a separate AC3 track. 

* _DTS-HD 7.1 (with or without DTS:X)_ - DTS-HD has an Uncompressed ‘Core’ which it should default to in the event a DTS-HD decoder not being available – but only if your TV supports DTS.  

Unless modified, one of these will be the **Default** Audio track on the UHD Disk, thus it will normally also be the Default Audio track on the Media file (MKV/MP4).

> **Compressed Audio :** It is _optional_ for the UHD disk to contain compressed audio tracks for backwards compatibility such as -
  
* _Dolby Digital 5.1_ aka AC3 – A DVD & Blu-Ray Standard
* _DTS 5.1_ - A DVD & Blu-Ray Standard

Unless they have been externally added to the MKV – it is unusual to find the following tracks on a UHD disk –

* _Dolby Digital Plus_ aka EAC3 (with or without Atmos).   This is the primary ‘streaming’ audio standard as it can also contain Dolby Atmos data and is of higher quality than AC3 at the same bitrate.
* _Advanced Audio Codec_ or AAC.  This is generally added for full compatibility with hardware but some devices only support Stereo (2.0) and not 5.1 channels.

> **Default Track :** The majority of TV Hardware based sound systems/speakers do not work with HD Audio when **generated from the TV itself** (ie an App).   Thus, when Emby scans the hardware to see if it can play the default HD Audio track, it reports back that it is unsupported, and will attempt to transcode that HD Audio track to a compatible format.  It will do this even if an alternative uncompressed/compatible track is available within the MKV/MP4 because emby has no way to know if this is valid for use - It may be a commentary track as an example.  This audio transcoding may have repercussions which are detailed later.


***



Background
There are two primary types of Audio that can be played with Media files – 
Compressed Audio (ie AC3/AAC/DTS Core etc) and Uncompressed (or HD) Audio (ie True-HD, DTS-HD etc)
Compressed Audio uses a lot less data (bitrate) and thus is used for streaming services such as Netflix while HD Uncompressed Audio is the primary audio on ‘physical’ media such as Blu-Ray or Ultra HD Blu-Ray disks because they have much more capacity to store the data.   ‘Rips’ of this UHD physical media may contain the HD Audio streams, the result is a technical scenario that was outside the scope of the original TV architecture design.
Where does Atmos or DTS:X come in ?
Dolby Atmos/DTS:X is a technology where the sound is given additional data to allow it to use extra positional speakers that you may have as part of your AV Sound setup.    Generally, these are ‘height’ speakers that give you the full 360 degrees experience.  
Atmos data can be applied to both Compressed Audio (in the form of Dolby Digital PLUS – EAC3) and HD Audio in the form of True-HD (THD).  DTS:X data can only be applied to DTS-HD uncompressed Audio.



How can I get Emby to play Atmos using my Sound Bar or AV Receiver ?
As most people connected their DVD/Blu-Ray Player directly to the TV itself, a standard called ARC (Audio Return Channel) was introduced to pass the Audio back FROM the TV to the external amplifier.  This was originally via Optical or Co-Ax cable but these days it’s via HDMI.  This was great for DD/DD+/DTS compressed sound, but it was never designed for uncompressed sound as the hardware was not available.   
Streaming services/Internal LG Emby Client will use the ARC interface to pass DD+ Atmos (compressed) to a soundbar or Receiver without issue.
For HD Audio however, a new standard was introduced called ‘eARC’ or Extended ARC.  This only works over HDMI and importantly both the TV Hardware, TV Software/Firmware and Amplifier must all support eARC.
This is where the LG problem lies.
On 2019 Models and later, the TV Hardware supports eARC but only from External Sources NOT the TV itself.  As the Audio from the Emby LG Client is being generated ‘internally’ in the TV, then the hardware to use eARC is simply not available.  Unfortunately, no firmware update can ever fix this, as the physical hardware ‘link’ is missing – a massive oversight from LG on even their newest 2020 TV’s ☹
 

So in summary, you have two options to play HD Audio Dolby Atmos –
Option 1

![https://github.com/rbjtech-github/Emby/blob/main/emby_uhd_shield1.png](https://github.com/rbjtech-github/Emby/blob/main/emby_uhd_shield1.png)

If your LG TV is year 2019+ and has eARC, then you can pass the HD Audio to your Receiver or Soundbar by means of an External Player via the TV eARC HDMI Interface.  
Option 2

![https://github.com/rbjtech-github/Emby/blob/main/emby_uhd_shield2.png](https://github.com/rbjtech-github/Emby/blob/main/emby_uhd_shield2.png)

If your LG TV does not have eARC, then you can pass the HD Audio to your Receiver or Soundbar(*) directly by means of an External Player. Video only is then passed to the LG TV. No ARC or eARC is required.  (*) Note the soundbar/receiver must have an HDMI passthough interface.

![https://github.com/rbjtech-github/Emby/blob/main/emby_uhd_shield3.png](https://github.com/rbjtech-github/Emby/blob/main/emby_uhd_shield3.png)
 
Connecting the LG TV directly to the ARC or eARC enabled Receiver/Soundbar will only work for compressed Audio (DD,DD+), it will not work for HD Audio without Emby transcoding the streams.

