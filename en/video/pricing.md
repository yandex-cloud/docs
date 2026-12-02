---
title: '{{ video-full-name }} pricing policy'
description: This article covers the {{ video-name }} pricing policy.
editable: false
alternate:
  - href: en/video/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ video-full-name }} pricing policy



{% include [currency-choice](../_includes/pricing/currency-choice.md) %}

{% include [vat](../_includes/vat.md) %}

{% include [payg-model](../_includes/payg-model.md) %}

## What goes into the cost of using {{ video-name }} {#rules}

When using {{ video-name }}, you are charged for the following:

* Outgoing traffic: Fee for transmitting video content from the {{ yandex-cloud }} CDN servers to the internet. Such traffic means transmitting and showing video content to your audience. The fee does not depend on the type of video and is the same for uploaded videos and broadcasts.
* Transcoding: Fee for converting [video content](concepts/videos.md) when uploading it to the service.
* Broadcast video transcoding: Fee for conversion of the [broadcast](concepts/streams.md) video stream.
* Video streaming storage: Fee for storing video streaming content after transcoding. When transcoding, you get multiple versions of video content with different bitrate and resolution. This is why the overall size of the video streaming content may be larger than that of the original content.
* Original files storage: Fee for storing the original video files uploaded to {{ video-name }}.
* Broadcast video storage: Fee for storage of broadcast videos.

Incoming traffic from the internet is not charged. There is no separate fee for uploading source files or receiving the incoming [broadcast](concepts/streams.md) stream.

The video content is stored in {{ objstorage-name }}. The data amount is measured in GBs per month. The size of video content per month is calculated as the average value based on granular per-second data. The minimum billing unit is 1 hour of storing 1 MB of data.

Storage is provided by {{ video-name }} itself. You do not have to connect your own {{ objstorage-name }} bucket, and no separate fee is charged under the {{ objstorage-name }} pricing policy.

The minimum billing unit of outgoing traffic is 1 GB.

### What is already included in the price {#included}

There is no additional charge for:

* [Player](../video/concepts/player.md): Embedded adaptive quality player for websites and applications.
* Automatic generation of subtitles.
* Neural translation of subtitles and audio tracks.
* Summarization and automatic chaptering of your videos.

Learn more about the neural network functions in [AI features](../video/concepts/videos.md#ai-capabilities).

## Prices for the Russia region {#prices}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

<MDX>
  <Calculator
    services={['video']} collapsible
  />
</MDX>



<MDX>
  <PriceList
    serviceIds={['{{ pcs|video }}']}
    installationCode="ru"
    currency="USD"
  />
</MDX>


## Calculation examples {#price-example}

### Video hosting pricing {#hosting-example}

Let’s assume you need to calculate the monthly cost for using {{ video-name }} as per the following data:

* Number of uploaded videos: `10 items`.
* Duration of each video: `10 minutes`.
* Total video duration (to calculate the cost of transcoding): `10 items` × `10 minutes` = `100 minutes`.
* Overall size of the original files: `5 GB`.
* Overall size of the video files in streaming format (optimized, multiple versions with different bitrate and resolution): `8 GB`.
* Outgoing traffic (total size of the transmitted content when viewed): `50 GB`.

We also assume that the videos (both the original and the streaming content) are stored for the entire month. Storage is billed in GB x hour, so the formulas multiply the video size by 720 for the number of hours in a month.



{% include notitle [usd-video.md](../_pricing_examples/video/usd-video.md) %}


### Broadcasting pricing {#stream-example}

Let's assume you need to calculate the monthly cost of broadcasting as per the following data:

* Broadcast duration: `60 minutes`.
* Broadcast video size: `3 GB`.
* Outgoing traffic (total video transmitted to viewers): `20 GB`.

Storage is billed in GB x hour, so the formulas multiply the video size by 720 for the number of hours in a month.



{% include notitle [usd-streams.md](../_pricing_examples/video/usd-streams.md) %}

