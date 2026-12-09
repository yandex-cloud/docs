---
editable: false
apiPlayground:
  - url: https://video.{{ api-host }}/video/v1/streamLines
    method: get
    path: null
    query:
      type: object
      properties:
        channelId:
          description: |-
            **string**
            Required field. ID of the channel containing the stream lines to list.
            The maximum string length in characters is 50.
          type: string
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of stream lines to return per page.
            The maximum value is 100.
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token for retrieving the next page of results.
            This token is obtained from the next_page_token field in the previous ListStreamLinesResponse.
            The maximum string length in characters is 15000.
          type: string
        orderBy:
          description: |-
            **string**
            Specifies the ordering of results.
            Format is "&lt;field&gt; &lt;order&gt;" (e.g., "createdAt desc").
            Default: "id asc".
            Supported fields: ["id", "title", "createdAt", "updatedAt"].
            Both snake_case and camelCase field names are supported.
            The maximum string length in characters is 50.
          type: string
        filter:
          description: |-
            **string**
            Filter expression to narrow down the list of returned stream lines.
            Expressions consist of terms connected by logical operators.
            Values containing spaces or quotes must be enclosed in quotes (`'` or `"`)
            with inner quotes being backslash-escaped.
            Supported logical operators: ["AND", "OR"].
            Supported comparison operators: ["=", "!=", ":"] where ":" enables substring matching.
            Parentheses can be used to group logical expressions.
            Example: `title:'main' AND id='line-1'`
            Filterable fields: ["id", "title"].
            Both snake_case and camelCase field names are supported.
            The maximum string length in characters is 1000.
          type: string
      required:
        - channelId
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: ru/video/api-ref/StreamLine/list.md
    type: text/markdown
    title: Markdown version
---

# Video API, REST: StreamLine.List

Lists all stream lines in a specific channel with pagination support.
Results can be filtered and sorted using the provided parameters.

## HTTP request

```
GET https://video.{{ api-host }}/video/v1/streamLines
```

## Query parameters {#yandex.cloud.video.v1.ListStreamLinesRequest}

#|
||Field | Description ||
|| channelId | **string**

Required field. ID of the channel containing the stream lines to list.

The maximum string length in characters is 50. ||
|| pageSize | **string** (int64)

The maximum number of stream lines to return per page.

The maximum value is 100. ||
|| pageToken | **string**

Page token for retrieving the next page of results.
This token is obtained from the next_page_token field in the previous ListStreamLinesResponse.

The maximum string length in characters is 15000. ||
|| orderBy | **string**

Specifies the ordering of results.
Format is "&lt;field&gt; &lt;order&gt;" (e.g., "createdAt desc").
Default: "id asc".
Supported fields: ["id", "title", "createdAt", "updatedAt"].
Both snake_case and camelCase field names are supported.

The maximum string length in characters is 50. ||
|| filter | **string**

Filter expression to narrow down the list of returned stream lines.
Expressions consist of terms connected by logical operators.
Values containing spaces or quotes must be enclosed in quotes (`'` or `"`)
with inner quotes being backslash-escaped.

Supported logical operators: ["AND", "OR"].
Supported comparison operators: ["=", "!=", ":"] where ":" enables substring matching.
Parentheses can be used to group logical expressions.

Example: `title:'main' AND id='line-1'`

Filterable fields: ["id", "title"].
Both snake_case and camelCase field names are supported.

The maximum string length in characters is 1000. ||
|#

## Response {#yandex.cloud.video.v1.ListStreamLinesResponse}

**HTTP Code: 200 - OK**

```json
{
  "streamLines": [
    {
      "id": "string",
      "channelId": "string",
      "title": "string",
      "inputSource": "string",
      // Includes only one of the fields `rtmpPush`, `srtPush`, `rtmpPull`, `srtPull`
      "rtmpPush": {
        "url": "string",
        "backupUrl": "string"
      },
      "srtPush": {
        "url": "string",
        "backupUrl": "string"
      },
      "rtmpPull": {
        "url": "string",
        "backupUrl": "string"
      },
      "srtPull": {
        "url": "string",
        "backupUrl": "string"
      },
      // end of the list of possible fields
      // Includes only one of the fields `manualLine`, `autoLine`
      "manualLine": "object",
      "autoLine": {
        "status": "string"
      },
      // end of the list of possible fields
      "audioSettings": {
        "audioTracks": [
          {
            "trackIndex": "string",
            "label": "string",
            "lang": "string"
          }
        ]
      },
      "processingSettings": {
        "summarization": {
          "enable": "boolean",
          "tracks": [
            {
              "trackIndex": "string",
              "srcLang": "string"
            }
          ]
        },
        "translation": {
          "enable": "boolean",
          "tracks": [
            {
              "inputTrack": {
                "trackIndex": "string",
                "srcLang": "string"
              },
              "subtitles": [
                {
                  "dstLang": "string"
                }
              ],
              "audios": [
                {
                  "dstLang": "string"
                }
              ]
            }
          ]
        }
      },
      "createdAt": "string",
      "updatedAt": "string",
      "labels": "object"
    }
  ],
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| streamLines[] | **[StreamLine](#yandex.cloud.video.v1.StreamLine)**

List of stream lines matching the request criteria.
May be empty if no stream lines match the criteria or if the channel has no stream lines. ||
|| nextPageToken | **string**

Token for retrieving the next page of results.
Empty if there are no more results available. ||
|#

## StreamLine {#yandex.cloud.video.v1.StreamLine}

Entity representing the incoming video signal settings.

#|
||Field | Description ||
|| id | **string**

ID of the line. ||
|| channelId | **string**

ID of the channel to which this stream line belongs. ||
|| title | **string**

Title of the stream line. ||
|| inputSource | **enum** (LineInputSource)

Specifies which input source (main or backup) is currently active.

- `ANY`: Use any available input source (main or backup).
- `MAIN`: Use main input source.
- `BACKUP`: Use backup input source (works only if backup input source is provided). ||
|| rtmpPush | **[RTMPPushInput](#yandex.cloud.video.v1.RTMPPushInput)**

Real-Time Messaging Protocol (RTMP) push input type.

Includes only one of the fields `rtmpPush`, `srtPush`, `rtmpPull`, `srtPull`.

Specifies the input type and settings for the video signal source. ||
|| srtPush | **[SRTPushInput](#yandex.cloud.video.v1.SRTPushInput)**

Secure Reliable Transport (SRT) push input type.

Includes only one of the fields `rtmpPush`, `srtPush`, `rtmpPull`, `srtPull`.

Specifies the input type and settings for the video signal source. ||
|| rtmpPull | **[RTMPPullInput](#yandex.cloud.video.v1.RTMPPullInput)**

Real-Time Messaging Protocol (RTMP) pull input type.

Includes only one of the fields `rtmpPush`, `srtPush`, `rtmpPull`, `srtPull`.

Specifies the input type and settings for the video signal source. ||
|| srtPull | **[SRTPullInput](#yandex.cloud.video.v1.SRTPullInput)**

Secure Reliable Transport (SRT) pull input type.

Includes only one of the fields `rtmpPush`, `srtPush`, `rtmpPull`, `srtPull`.

Specifies the input type and settings for the video signal source. ||
|| manualLine | **object**

Manual stream control.

Includes only one of the fields `manualLine`, `autoLine`.

Specifies the control type of the stream line. ||
|| autoLine | **[AutoLine](#yandex.cloud.video.v1.AutoLine)**

Automatic stream control.

Includes only one of the fields `manualLine`, `autoLine`.

Specifies the control type of the stream line. ||
|| audioSettings | **[StreamLineAudioSettings](#yandex.cloud.video.v1.StreamLineAudioSettings)**

Audio tracks settings. ||
|| processingSettings | **[StreamLineProcessingSettings](#yandex.cloud.video.v1.StreamLineProcessingSettings)**

Processing settings. ||
|| createdAt | **string** (date-time)

Timestamp when the stream line was initially created in the system.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| updatedAt | **string** (date-time)

Timestamp of the last modification to the stream line or its metadata.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| labels | **object** (map<**string**, **string**>)

Custom user-defined labels as `key:value` pairs.
Maximum 64 labels per stream line.
Labels can be used for organization, filtering, and metadata purposes. ||
|#

## RTMPPushInput {#yandex.cloud.video.v1.RTMPPushInput}

Settings for an RTMP (Real-Time Messaging Protocol) push input.
Used when the video stream is pushed to an RTMP server.
@see https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol

#|
||Field | Description ||
|| url | **string**

RTMP server url. ||
|| backupUrl | **string**

RTMP server URL for the signal identified by the backup stream key. ||
|#

## SRTPushInput {#yandex.cloud.video.v1.SRTPushInput}

Settings for an SRT (Secure Reliable Transport) push input.
Used when the video stream is pushed to an SRT server.
@see https://en.wikipedia.org/wiki/Secure_Reliable_Transport

#|
||Field | Description ||
|| url | **string**

SRT server url. ||
|| backupUrl | **string**

SRT server URL for the signal identified by the backup stream key. ||
|#

## RTMPPullInput {#yandex.cloud.video.v1.RTMPPullInput}

Settings for an RTMP pull input.
Used when the service pulls the video stream from an RTMP source.
@see https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol

#|
||Field | Description ||
|| url | **string**

RTMP url for receiving video signal. ||
|| backupUrl | **string**

Backup RTMP url (optional). ||
|#

## SRTPullInput {#yandex.cloud.video.v1.SRTPullInput}

Settings for an SRT pull input.
Used when the service pulls the video stream from an SRT source.
@see https://en.wikipedia.org/wiki/Secure_Reliable_Transport

#|
||Field | Description ||
|| url | **string**

SRT url for receiving video signal. ||
|| backupUrl | **string**

Backup SRT url (optional). ||
|#

## AutoLine {#yandex.cloud.video.v1.AutoLine}

Represents an automatic line type where the stream control is handled automatically.

#|
||Field | Description ||
|| status | **enum** (AutoLineStatus)

The status of the automatic line.

- `DEACTIVATED`: The automatic line is deactivated and not currently active.
- `ACTIVE`: The automatic line is active and operational. ||
|#

## StreamLineAudioSettings {#yandex.cloud.video.v1.StreamLineAudioSettings}

Overrides labels and language codes for selected input audio tracks.
Use labels to customize audio track names displayed in the player.

#|
||Field | Description ||
|| audioTracks[] | **[AudioTrack](#yandex.cloud.video.v1.StreamLineAudioSettings.AudioTrack)**

List of audio tracks. ||
|#

## AudioTrack {#yandex.cloud.video.v1.StreamLineAudioSettings.AudioTrack}

#|
||Field | Description ||
|| trackIndex | **string** (int64)

Audio track index (one-based). ||
|| label | **string**

Audio track label (e.g. "English").

The maximum string length in characters is 50. ||
|| lang | **string**

Required field. Audio track language in ISO 639-2/T format (e.g. "eng").
@see https://www.loc.gov/standards/iso639-2/php/code_list.php

Value must match the regular expression ``` aar|abk|afr|aka|amh|ara|arg|asm|ava|ave|aym|aze|bak|bam|bel|ben|bis|bod|bos|bre|bul|cat|ces|cha|che|chu|chv|cor|cos|cre|cym|dan|deu|div|dzo|ell|eng|epo|est|eus|ewe|fao|fas|fij|fin|fra|fry|ful|gla|gle|glg|glv|grn|guj|hat|hau|heb|her|hin|hmo|hrv|hun|hye|ibo|ido|iii|iku|ile|ina|ind|ipk|isl|ita|jav|jpn|kal|kan|kas|kat|kau|kaz|khm|kik|kin|kir|kom|kon|kor|kua|kur|lao|lat|lav|lim|lin|lit|ltz|lub|lug|mah|mal|mar|mkd|mlg|mlt|mon|mri|msa|mya|nau|nav|nbl|nde|ndo|nep|nld|nno|nob|nor|nya|oci|oji|ori|orm|oss|pan|pli|pol|por|pus|que|roh|ron|run|rus|sag|san|sin|slk|slv|sme|smo|sna|snd|som|sot|spa|sqi|srd|srp|ssw|sun|swa|swe|tah|tam|tat|tel|tgk|tgl|tha|tir|ton|tsn|tso|tuk|tur|twi|uig|ukr|und|urd|uzb|ven|vie|vol|wln|wol|xho|yid|yor|zha|zho|zul|zxx ```. ||
|#

## StreamLineProcessingSettings {#yandex.cloud.video.v1.StreamLineProcessingSettings}

#|
||Field | Description ||
|| summarization | **[Summarization](#yandex.cloud.video.v1.StreamLineProcessingSettings.Summarization)**

Settings for stream line summarization. ||
|| translation | **[Translation](#yandex.cloud.video.v1.StreamLineProcessingSettings.Translation)**

Settings for stream line translation. ||
|#

## Summarization {#yandex.cloud.video.v1.StreamLineProcessingSettings.Summarization}

#|
||Field | Description ||
|| enable | **boolean**

Enable line summarization. ||
|| tracks[] | **[InputTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.InputTrack)**

Input tracks. ||
|#

## InputTrack {#yandex.cloud.video.v1.StreamLineProcessingSettings.InputTrack}

#|
||Field | Description ||
|| trackIndex | **string** (int64)

Input audio track index (one-based).

The minimum value is 1. ||
|| srcLang | **string**

Source track language represented as a three-letter code according to ISO 639-2/T.

Value must match the regular expression ``` ara|deu|eng|spa|fra|ita|jpn|kor|rus|tur|zho ```. ||
|#

## Translation {#yandex.cloud.video.v1.StreamLineProcessingSettings.Translation}

#|
||Field | Description ||
|| enable | **boolean**

Enable line translation.
Neurotranslations and neurosubtitles cannot be enabled in low latency mode. ||
|| tracks[] | **[TranslationTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.TranslationTrack)**

Input tracks. ||
|#

## TranslationTrack {#yandex.cloud.video.v1.StreamLineProcessingSettings.TranslationTrack}

#|
||Field | Description ||
|| inputTrack | **[InputTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.InputTrack)**

Required field. Input track settings. ||
|| subtitles[] | **[SubtitleTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.SubtitleTrack)**

Settings for target subtitle tracks. ||
|| audios[] | **[AudioTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.AudioTrack)**

Settings for target audio tracks. ||
|#

## SubtitleTrack {#yandex.cloud.video.v1.StreamLineProcessingSettings.SubtitleTrack}

#|
||Field | Description ||
|| dstLang | **string**

Required field. Language of subtitles represented as a three-letter code according to ISO 639-2/T.

Value must match the regular expression ``` eng|kaz|rus ```. ||
|#

## AudioTrack {#yandex.cloud.video.v1.StreamLineProcessingSettings.AudioTrack}

#|
||Field | Description ||
|| dstLang | **string**

Required field. Target language represented as a three-letter code according to ISO 639-2/T.

Value must match the regular expression ``` eng|kaz|rus ```. ||
|#