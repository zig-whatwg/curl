---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Title: CURLOPT_STREAM_URGENCY
Section: 3
Source: libcurl
Protocol:
  - HTTP
See-also:
  - CURLOPT_STREAM_WEIGHT (3)
  - CURLOPT_STREAM_DEPENDS (3)
Added-in: 8.19.0
---

# NAME

CURLOPT_STREAM_URGENCY - priority of an HTTP/2 or HTTP/3 transfer

# SYNOPSIS

~~~c
#include <curl/curl.h>

CURLcode curl_easy_setopt(CURL *handle, CURLOPT_STREAM_URGENCY, long urgency);
~~~

# DESCRIPTION

Pass a long: the transfer's urgency, 0 (most urgent) to 7, as RFC 9218 defines
it, ORed with CURLURGENCY_INCREMENTAL when the response is useful as it
arrives. Pass -1 to set none.

The request then carries RFC 9218's `priority` header field, last among its
fields (`u=1, i` for urgency 1, incremental); a default it does not write (u=3,
not incremental), and with both defaults there is no field. A request that
already has a `priority` field in CURLOPT_HTTPHEADER(3) keeps its own.

On HTTP/2 the HEADERS frame that opens the stream also carries the RFC 7540
priority fields, as web browsers based on Chromium send them: the open streams
on the connection that were sent with an urgency form one chain, a new stream
depending exclusively on the newest open stream of the least urgent urgency
at or above its own (or on none), with the weight 256, 220, 183, 147, 110, 74,
37 or 1 for urgencies 0 to 7. These need an nghttp2 that can send them; this
option takes the place of CURLOPT_STREAM_WEIGHT(3) and
CURLOPT_STREAM_DEPENDS(3) for the transfer.

# DEFAULT

-1: no urgency.

# %PROTOCOLS%

# EXAMPLE

~~~c
int main(void)
{
  CURL *curl = curl_easy_init();
  if(curl) {
    curl_easy_setopt(curl, CURLOPT_URL, "https://example.com");
    /* a script: urgency 1, needed whole */
    curl_easy_setopt(curl, CURLOPT_STREAM_URGENCY, 1L);
    curl_easy_perform(curl);
  }
}
~~~

# %AVAILABILITY%

# RETURN VALUE

curl_easy_setopt(3) returns a CURLcode indicating success or error.

CURLE_BAD_FUNCTION_ARGUMENT means an unknown bit or an urgency above 7;
CURLE_NOT_BUILT_IN means libcurl has neither HTTP/2 nor HTTP/3 support.
