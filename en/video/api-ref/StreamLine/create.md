---
editable: false
apiPlayground:
  - url: https://video.{{ api-host }}/video/v1/streamLines
    method: post
    path: null
    query: null
    body:
      type: object
      properties:
        channelId:
          description: |-
            **string**
            Required field. ID of the channel.
            The maximum string length in characters is 50.
          type: string
        title:
          description: |-
            **string**
            Required field. Line title.
            The maximum string length in characters is 300.
          type: string
        inputSource:
          description: |-
            **enum** (LineInputSource)
            Specifies which input source (main or backup) should be used.
            Default is LINE_INPUT_SOURCE_MAIN if not specified.
            - `ANY`: Use any available input source (main or backup).
            - `MAIN`: Use main input source.
            - `BACKUP`: Use backup input source (works only if backup input source is provided).
          type: string
          enum:
            - LINE_INPUT_SOURCE_UNSPECIFIED
            - ANY
            - MAIN
            - BACKUP
        rtmpPush:
          description: |-
            **object**
            RTMP push input type.
            Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`.
            Video signal settings.
          $ref: '#/definitions/RTMPPushParams'
        rtmpPull:
          description: |-
            **[RTMPPullParams](#yandex.cloud.video.v1.RTMPPullParams)**
            RTMP pull input type.
            Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`.
            Video signal settings.
          $ref: '#/definitions/RTMPPullParams'
        srtPull:
          description: |-
            **[SRTPullParams](#yandex.cloud.video.v1.SRTPullParams)**
            SRT pull input type.
            Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`.
            Video signal settings.
          $ref: '#/definitions/SRTPullParams'
        manualLine:
          description: |-
            **object**
            Manual stream control.
            Includes only one of the fields `manualLine`, `autoLine`.
            Line type.
            The line type selection is permanent and cannot be switched between `manual_line`
            and `auto_line` after creation. However, the parameters inside
            the existing type structure can be modified.
          $ref: '#/definitions/ManualLineParams'
        autoLine:
          description: |-
            **object**
            Automatic stream control.
            Includes only one of the fields `manualLine`, `autoLine`.
            Line type.
            The line type selection is permanent and cannot be switched between `manual_line`
            and `auto_line` after creation. However, the parameters inside
            the existing type structure can be modified.
          $ref: '#/definitions/AutoLineParams'
        audioSettings:
          description: |-
            **[StreamLineAudioSettings](#yandex.cloud.video.v1.StreamLineAudioSettings)**
            Audio tracks settings.
          $ref: '#/definitions/StreamLineAudioSettings'
        processingSettings:
          description: |-
            **[StreamLineProcessingSettings](#yandex.cloud.video.v1.StreamLineProcessingSettings)**
            Processing settings.
          $ref: '#/definitions/StreamLineProcessingSettings'
        labels:
          description: |-
            **object** (map<**string**, **string**>)
            Custom user-defined labels as key:value pairs.
            Maximum 64 labels per stream line.
            Keys must be lowercase alphanumeric strings with optional hyphens/underscores.
            Values can contain alphanumeric characters and various symbols.
            The maximum string length in characters for each value is 63. The maximum string length in characters for each key is 63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_.@:/0-9a-zA-Z]* `. No more than 64 per resource.
          type: object
          additionalProperties:
            type: string
            pattern: '[-_.@:/0-9a-zA-Z]*'
            maxLength: 63
          propertyNames:
            type: string
            pattern: '[a-z][-_0-9a-z]*'
          maxProperties: 64
      required:
        - channelId
        - title
      additionalProperties: false
      allOf:
        - oneOf:
            - required:
                - rtmpPush
            - required:
                - rtmpPull
            - required:
                - srtPull
        - oneOf:
            - required:
                - manualLine
            - required:
                - autoLine
    definitions:
      RTMPPushParams:
        type: object
        properties: {}
      RTMPPullParams:
        type: object
        properties:
          url:
            description: |-
              **string**
              Required field. The RTMP URL from which to pull the video stream.
              Must be a valid RTMP URL starting with "rtmp://".
              Value must match the regular expression ` rtmp://.* `.
            pattern: rtmp://.*
            type: string
          backupUrl:
            description: |-
              **string**
              The backup RTMP URL from which to pull the video stream.
              Value must match the regular expression ` (|rtmp://.*) `.
            pattern: (|rtmp://.*)
            type: string
        required:
          - url
      SRTPullParams:
        type: object
        properties:
          url:
            description: |-
              **string**
              Required field. The SRT URL from which to pull the video stream.
              Must be a valid SRT URL starting with "srt://".
              Value must match the regular expression ` srt://.* `.
            pattern: srt://.*
            type: string
          backupUrl:
            description: |-
              **string**
              The backup SRT URL from which to pull the video stream.
              Value must match the regular expression ` (|srt://.*) `.
            pattern: (|srt://.*)
            type: string
        required:
          - url
      ManualLineParams:
        type: object
        properties: {}
      AutoLineParams:
        type: object
        properties: {}
      AudioTrack:
        type: object
        properties:
          trackIndex:
            description: |-
              **string** (int64)
              Audio track index (one-based).
            type: string
            format: int64
          label:
            description: |-
              **string**
              Audio track label (e.g. "English").
              The maximum string length in characters is 50.
            type: string
          lang:
            description: |-
              **string**
              Required field. Audio track language in ISO 639-2/T format (e.g. "eng").
              @see https://www.loc.gov/standards/iso639-2/php/code_list.php
              Value must match the regular expression ` aar|abk|afr|aka|amh|ara|arg|asm|ava|ave|aym|aze|bak|bam|bel|ben|bis|bod|bos|bre|bul|cat|ces|cha|che|chu|chv|cor|cos|cre|cym|dan|deu|div|dzo|ell|eng|epo|est|eus|ewe|fao|fas|fij|fin|fra|fry|ful|gla|gle|glg|glv|grn|guj|hat|hau|heb|her|hin|hmo|hrv|hun|hye|ibo|ido|iii|iku|ile|ina|ind|ipk|isl|ita|jav|jpn|kal|kan|kas|kat|kau|kaz|khm|kik|kin|kir|kom|kon|kor|kua|kur|lao|lat|lav|lim|lin|lit|ltz|lub|lug|mah|mal|mar|mkd|mlg|mlt|mon|mri|msa|mya|nau|nav|nbl|nde|ndo|nep|nld|nno|nob|nor|nya|oci|oji|ori|orm|oss|pan|pli|pol|por|pus|que|roh|ron|run|rus|sag|san|sin|slk|slv|sme|smo|sna|snd|som|sot|spa|sqi|srd|srp|ssw|sun|swa|swe|tah|tam|tat|tel|tgk|tgl|tha|tir|ton|tsn|tso|tuk|tur|twi|uig|ukr|und|urd|uzb|ven|vie|vol|wln|wol|xho|yid|yor|zha|zho|zul|zxx `.
            pattern: aar|abk|afr|aka|amh|ara|arg|asm|ava|ave|aym|aze|bak|bam|bel|ben|bis|bod|bos|bre|bul|cat|ces|cha|che|chu|chv|cor|cos|cre|cym|dan|deu|div|dzo|ell|eng|epo|est|eus|ewe|fao|fas|fij|fin|fra|fry|ful|gla|gle|glg|glv|grn|guj|hat|hau|heb|her|hin|hmo|hrv|hun|hye|ibo|ido|iii|iku|ile|ina|ind|ipk|isl|ita|jav|jpn|kal|kan|kas|kat|kau|kaz|khm|kik|kin|kir|kom|kon|kor|kua|kur|lao|lat|lav|lim|lin|lit|ltz|lub|lug|mah|mal|mar|mkd|mlg|mlt|mon|mri|msa|mya|nau|nav|nbl|nde|ndo|nep|nld|nno|nob|nor|nya|oci|oji|ori|orm|oss|pan|pli|pol|por|pus|que|roh|ron|run|rus|sag|san|sin|slk|slv|sme|smo|sna|snd|som|sot|spa|sqi|srd|srp|ssw|sun|swa|swe|tah|tam|tat|tel|tgk|tgl|tha|tir|ton|tsn|tso|tuk|tur|twi|uig|ukr|und|urd|uzb|ven|vie|vol|wln|wol|xho|yid|yor|zha|zho|zul|zxx
            type: string
        required:
          - lang
      StreamLineAudioSettings:
        type: object
        properties:
          audioTracks:
            description: |-
              **[AudioTrack](#yandex.cloud.video.v1.StreamLineAudioSettings.AudioTrack)**
              List of audio tracks.
            type: array
            items:
              $ref: '#/definitions/AudioTrack'
      InputTrack:
        type: object
        properties:
          trackIndex:
            description: |-
              **string** (int64)
              Input audio track index (one-based).
              The minimum value is 1.
            type: string
            format: int64
          srcLang:
            description: |-
              **string**
              Source track language represented as a three-letter code according to ISO 639-2/T.
              Value must match the regular expression ` ara|deu|eng|spa|fra|ita|jpn|kor|rus|tur|zho `.
            pattern: ara|deu|eng|spa|fra|ita|jpn|kor|rus|tur|zho
            type: string
      Summarization:
        type: object
        properties:
          enable:
            description: |-
              **boolean**
              Enable line summarization.
            type: boolean
          tracks:
            description: |-
              **[InputTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.InputTrack)**
              Input tracks.
            type: array
            items:
              $ref: '#/definitions/InputTrack'
      SubtitleTrack:
        type: object
        properties:
          dstLang:
            description: |-
              **string**
              Required field. Language of subtitles represented as a three-letter code according to ISO 639-2/T.
              Value must match the regular expression ` eng|kaz|rus `.
            pattern: eng|kaz|rus
            type: string
        required:
          - dstLang
      TranslationTrack:
        type: object
        properties:
          inputTrack:
            description: |-
              **[InputTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.InputTrack)**
              Required field. Input track settings.
            $ref: '#/definitions/InputTrack'
          subtitles:
            description: |-
              **[SubtitleTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.SubtitleTrack)**
              Settings for target subtitle tracks.
            type: array
            items:
              $ref: '#/definitions/SubtitleTrack'
          audios:
            description: |-
              **[AudioTrack](#yandex.cloud.video.v1.StreamLineAudioSettings.AudioTrack)**
              Settings for target audio tracks.
            type: array
            items:
              $ref: '#/definitions/AudioTrack'
        required:
          - inputTrack
      Translation:
        type: object
        properties:
          enable:
            description: |-
              **boolean**
              Enable line translation.
              Neurotranslations and neurosubtitles cannot be enabled in low latency mode.
            type: boolean
          tracks:
            description: |-
              **[TranslationTrack](#yandex.cloud.video.v1.StreamLineProcessingSettings.TranslationTrack)**
              Input tracks.
            type: array
            items:
              $ref: '#/definitions/TranslationTrack'
      StreamLineProcessingSettings:
        type: object
        properties:
          summarization:
            description: |-
              **[Summarization](#yandex.cloud.video.v1.StreamLineProcessingSettings.Summarization)**
              Settings for stream line summarization.
            $ref: '#/definitions/Summarization'
          translation:
            description: |-
              **[Translation](#yandex.cloud.video.v1.StreamLineProcessingSettings.Translation)**
              Settings for stream line translation.
            $ref: '#/definitions/Translation'
alternate:
  - href: en/video/api-ref/StreamLine/create.md
    type: text/markdown
    title: Markdown version
---

# Video API, REST: StreamLine.Create

Creates a new stream line in the specified channel with the provided configuration.
Stream lines define the technical settings for receiving and processing video signals.

## HTTP request

```
POST https://video.{{ api-host }}/video/v1/streamLines
```

## Body parameters {#yandex.cloud.video.v1.CreateStreamLineRequest}

```json
{
  "channelId": "string",
  "title": "string",
  "inputSource": "string",
  // Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`
  "rtmpPush": "object",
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
  "autoLine": "object",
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
  "labels": "object"
}
```

#|
||Field | Description ||
|| channelId | **string**

Required field. ID of the channel.

The maximum string length in characters is 50. ||
|| title | **string**

Required field. Line title.

The maximum string length in characters is 300. ||
|| inputSource | **enum** (LineInputSource)

Specifies which input source (main or backup) should be used.
Default is LINE_INPUT_SOURCE_MAIN if not specified.

- `ANY`: Use any available input source (main or backup).
- `MAIN`: Use main input source.
- `BACKUP`: Use backup input source (works only if backup input source is provided). ||
|| rtmpPush | **object**

RTMP push input type.

Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`.

Video signal settings. ||
|| rtmpPull | **[RTMPPullParams](#yandex.cloud.video.v1.RTMPPullParams)**

RTMP pull input type.

Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`.

Video signal settings. ||
|| srtPull | **[SRTPullParams](#yandex.cloud.video.v1.SRTPullParams)**

SRT pull input type.

Includes only one of the fields `rtmpPush`, `rtmpPull`, `srtPull`.

Video signal settings. ||
|| manualLine | **object**

Manual stream control.

Includes only one of the fields `manualLine`, `autoLine`.

Line type.

The line type selection is permanent and cannot be switched between `manual_line`
and `auto_line` after creation. However, the parameters inside
the existing type structure can be modified. ||
|| autoLine | **object**

Automatic stream control.

Includes only one of the fields `manualLine`, `autoLine`.

Line type.

The line type selection is permanent and cannot be switched between `manual_line`
and `auto_line` after creation. However, the parameters inside
the existing type structure can be modified. ||
|| audioSettings | **[StreamLineAudioSettings](#yandex.cloud.video.v1.StreamLineAudioSettings)**

Audio tracks settings. ||
|| processingSettings | **[StreamLineProcessingSettings](#yandex.cloud.video.v1.StreamLineProcessingSettings)**

Processing settings. ||
|| labels | **object** (map<**string**, **string**>)

Custom user-defined labels as key:value pairs.
Maximum 64 labels per stream line.
Keys must be lowercase alphanumeric strings with optional hyphens/underscores.
Values can contain alphanumeric characters and various symbols.

The maximum string length in characters for each value is 63. The maximum string length in characters for each key is 63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_.@:/0-9a-zA-Z]* `. No more than 64 per resource. ||
|#

## RTMPPullParams {#yandex.cloud.video.v1.RTMPPullParams}

Parameters for creating an RTMP pull input type stream line.

#|
||Field | Description ||
|| url | **string**

Required field. The RTMP URL from which to pull the video stream.
Must be a valid RTMP URL starting with "rtmp://".

Value must match the regular expression ` rtmp://.* `. ||
|| backupUrl | **string**

The backup RTMP URL from which to pull the video stream.

Value must match the regular expression ``` (|rtmp://.*) ```. ||
|#

## SRTPullParams {#yandex.cloud.video.v1.SRTPullParams}

Parameters for creating an SRT pull input type stream line.

#|
||Field | Description ||
|| url | **string**

Required field. The SRT URL from which to pull the video stream.
Must be a valid SRT URL starting with "srt://".

Value must match the regular expression ` srt://.* `. ||
|| backupUrl | **string**

The backup SRT URL from which to pull the video stream.

Value must match the regular expression ``` (|srt://.*) ```. ||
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

## Response {#yandex.cloud.operation.Operation}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "description": "string",
  "createdAt": "string",
  "createdBy": "string",
  "modifiedAt": "string",
  "done": "boolean",
  "metadata": "object",
  // Includes only one of the fields `error`, `response`
  "error": {
    "code": "integer",
    "message": "string",
    "details": [
      "object"
    ]
  },
  "response": "object"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](/docs/api-design-guide/concepts/operation).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| createdBy | **string**

ID of the user or service account who initiated the operation. ||
|| modifiedAt | **string** (date-time)

The time when the Operation resource was last modified.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| done | **boolean**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **object**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[Status](#google.rpc.Status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **object**

The normal response of the operation in case of success.
If the original method returns no data on success, such as Delete,
the response is [google.protobuf.Empty](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#google.protobuf.Empty).
If the original method is the standard Create/Update,
the response should be the target resource of the operation.
Any method that returns a long-running operation should document the response type, if any.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|#

## Status {#google.rpc.Status}

The error result of the operation in case of failure or cancellation.

#|
||Field | Description ||
|| code | **integer** (int32)

Error code. An enum value of [google.rpc.Code](https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto). ||
|| message | **string**

An error message. ||
|| details[] | **object**

A list of messages that carry the error details. ||
|#