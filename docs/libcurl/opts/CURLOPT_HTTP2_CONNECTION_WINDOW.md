---
c: Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
SPDX-License-Identifier: curl
Title: CURLOPT_HTTP2_CONNECTION_WINDOW
Section: 3
Source: libcurl
Protocol:
  - HTTP
See-also:
  - CURLOPT_HTTP2_SETTINGS (3)
  - CURLOPT_HTTP_VERSION (3)
Added-in: 8.19.0
---

# NAME

CURLOPT_HTTP2_CONNECTION_WINDOW - receive window of a new HTTP/2 connection

# SYNOPSIS

~~~c
#include <curl/curl.h>

CURLcode curl_easy_setopt(CURL *handle, CURLOPT_HTTP2_CONNECTION_WINDOW, long bytes);
~~~

# DESCRIPTION

Pass a long: the receive window, in bytes, a new HTTP/2 connection opens with.
libcurl raises the connection's window from the protocol's 65535 bytes with a
WINDOW_UPDATE frame on stream 0 right after its connection preface; with a
window of 15728640 the update is 15663105. The value is at most 2147483647.
0 restores libcurl's own.

# DEFAULT

0: libcurl's own, 1048576000 bytes.

# %PROTOCOLS%

# EXAMPLE

~~~c
int main(void)
{
  CURL *curl = curl_easy_init();
  if(curl) {
    curl_easy_setopt(curl, CURLOPT_URL, "https://example.com");
    curl_easy_setopt(curl, CURLOPT_HTTP2_CONNECTION_WINDOW, 15728640L);
    curl_easy_perform(curl);
  }
}
~~~

# %AVAILABILITY%

# RETURN VALUE

curl_easy_setopt(3) returns a CURLcode indicating success or error.

CURLE_BAD_FUNCTION_ARGUMENT means the value is out of range;
CURLE_NOT_BUILT_IN means libcurl has no HTTP/2 support.
