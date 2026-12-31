+++
title = "Spotify Still Serves Ads to Premium Users"
summary = "Downloading my Spotify data revealed technical evidence that Spotify still serves ads to paying Premium users."
date = "2026-12-30"
categories = ["Opinion", "Privacy"]
ShowToc = false
TocOpen = false
featured = false
+++

I've been a paying Spotify Premium user for a while. Every now and then, the Spotify app recommends me a random song, album, or artist that I have zero interest in. It's so random that I would wonder if it was some kind of advertisement. See this screenshot from March 2025, for example:

<img src="/spotify-ads-for-premium-users/jonas-brothers.webp" alt="Spotify mobile home page showing metal albums above a potential ad for a new Jonas Brothers single, Love Me To Heaven" width="400" height="517" style="max-width: 100%; height: auto; aspect-ratio: 1290 / 1666;" decoding="async">

I have never listened to the Jonas Brothers in my life. If you told me to name a Jonas Brothers song with a gun to my head, I would be dead.

I decided to download my Spotify data and I found hard evidence that Spotify has been serving ads to me even as they acknowledge that I am a Premium user. The logs go back around 90 days so logs of returned ads only go back to September 2026 (at the time of writing). I don't have technical evidence that the Jonas Brothers recommendation was an advertisement, but I can't help but feel that way after seeing technical evidence of ads being served. I know for a fact I had Spotify Premium at the time of the screenshot though.

Based on the [Spotify Premium page](https://www.spotify.com/us/premium/) it gives the impression that Premium users don't get ads when they say "All the music, without all the ads".

<img src="/spotify-ads-for-premium-users/ad-free-listening.webp" alt="Spotify Premium page saying 'Ad-free music listening. All the music, without all the ads. Just nonstop beats.'" width="374" height="178" style="max-width: 100%; height: auto; aspect-ratio: 748 / 356;" loading="lazy" decoding="async">

But this [Spotify for Artists page](https://artists.spotify.com/display-campaigns) says the following:
> With display campaigns, you’ll reach the Free and Premium listeners who are most likely to stream your release after seeing the promotion[...]

<img src="/spotify-ads-for-premium-users/artist-campaigns.webp" alt="Spotify for Artists page with the sentence about display campaigns reaching Free and Premium listeners highlighted." width="662" height="494" style="max-width: 100%; height: auto; aspect-ratio: 1324 / 988;" loading="lazy" decoding="async">

Artists are able to buy "display campaigns" that reach both free and Premium listeners. I think when people read "All the music, without all the ads" they expect zero ads whatsoever, even if *technically* Spotify might have meant that they just mean no ads interrupting your music but you still get visual ads covering up your Spotify app.

## The Technical Evidence

I downloaded my technical data from Spotify and went through the 100+ JSON files they gave me. From September 21 to December 18, 2026, Spotify has returned a total of 46 ads on 31 different days. 44 of those ads were of the desktop takeover variety, which means the ad takes over most of the app's interface. Note that an ad being returned doesn't necessarily mean that it was displayed, but as a Premium user I would expect there to be no ad-related requests, period.

Here's an example of a (trimmed) log of a desktop takeover. The file `AdRequestServiceEvent.json`, as part of the Technical Log Information package, shows a line like `"message_ad_platform": "PREMIUM_HTML5_DESKTOP"`. Spotify recognizes that I'm a Premium user and still decided to serve ads. In this case it was a Spotify "takeover" for the artist BigXthaPlug, whom I have never listened to or heard of.

```json
{
  "timestamp_utc": "2026-11-04T05:37:26.480Z",
  "message_ars_slot_type": "DESKTOP_HOMEPAGE_TAKEOVER",
  "message_num_ads_returned": 1,
  "message_ad_platform": "PREMIUM_HTML5_DESKTOP",
  "message_ad_system": "Spotify Ad Server",
  "message_video_files": "[VideoFile{name=Clean BigXthaPlug Burn.MOV, aspectRatioMicros=1778000, mimetype=video/mp4, mediaFile=27346633c3474b16a9701526bca29bf9, durationSec=29, width=16, height=9, bitrate=null, orientation=null}]",
  "message_logged_targeting_data": [
    {
      "key": "product",
      "value": "premium"
    },
    {
      "key": "adoptoutdate",
      "value": "2024-04-26"
    },
    {
      "key": "adoptout",
      "value": "true"
    }
  ]
}
```

I haven't taken a picture of these takeovers but I know I've seen many of them this past year.

I did opt out of targeted advertisement in 2024 which is shown in the logs above with this snippet:
```json
{
  "key": "adoptoutdate",
  "value": "2024-04-26"
},
{
  "key": "adoptout",
  "value": "true"
}
```
But I guess that doesn't mean I won't get ads at all. [Spotify's Privacy Policy](https://www.spotify.com/us/legal/privacy-policy/#5zquyasu4whw) confirms that Premium users can still get ads even if they opt out of targeted advertisements:
>If you are ‘opted out’ of tailored advertising, you will receive less relevant advertising, including on our free Service Option, as well as our paid Service Option, as applicable (for example, advertising in podcasts).

## Viewing Your Own Data

You can download your own data by going to https://www.spotify.com/us/account/privacy/ (while being logged into Spotify) and requesting your "Technical log information". It may take a few days for them to get back to you. Then, with [jq](https://jqlang.org/) installed, try running the following commands in the directory with all the JSON files:

See every ad returned:
```shell
jq -r '.[] | select(.message_num_ads_returned > 0) | [(.context_time / 1000 | strflocaltime("%Y-%m-%d %H:%M")), (.message_logged_targeting_data[] | select(.key == "product").value), .message_ad_type] | @tsv' AdRequestServiceEvent*.json | sort
```

See filenames for video ads:
```shell
jq -r '.[].message_video_files' AdRequestServiceEvent*.json | grep -o 'name=[^,]*'
```

See "moment" tags and genre information attached to ad requests. They're interesting but I couldn't find an explanation for them:
```shell
jq -r '.[].message_logged_targeting_data[] | select(.key | IN("realtimegenre", "momenttag")) | "\(.key)=\(.value)"' AdRequestServiceEvent*.json | sort | uniq -c | sort -rn
```

See age and gender information that Spotify takes into account when serving ads:
```shell
jq -r '.[].message_logged_targeting_data[] | select(.key | IN("age", "gender", "country", "product", "adoptout")) | "\(.key)=\(.value)"' AdRequestServiceEvent*.json | sort | uniq -c
```

## Conclusion

It's disappointing that Spotify still serves ads to Premium customers but I can't say I'm surprised. This is just the normal course of [enshittification](https://en.wikipedia.org/wiki/Enshittification).
